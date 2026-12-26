# Refleksi (Reflection)

Refleksi (*reflection*) membantu Anda menulis kode yang memeriksa strukturnya sendiri pada waktu kompilasi (*compile time*) dan melaporkan informasi tentang tipe. Hal ini memungkinkan Anda membangun fitur seperti validasi struktural, perbandingan otomatis, serialisasi, asersi yang lebih aman, dan pesan kesalahan yang lebih kaya tanpa melakukan *hardcode* detail untuk implementasi tipe tertentu.

> **Peringatan**
>
> Refleksi di Mojo baru diperkenalkan dan saat ini belum lengkap. Beberapa kapabilitas refleksi masih terbatas, tidak stabil, atau belum sepenuhnya diekspos melalui antarmuka bahasa. Halaman ini menjelaskan arah fitur tersebut serta bagian-bagian yang tersedia saat ini.
>
> Semua contoh mencerminkan kondisi bahasa pada saat halaman ini diterbitkan. Contoh-contoh tersebut dapat berubah seiring kematangan dukungan refleksi.

## Mengapa refleksi?

Refleksi adalah salah satu fitur *compile-time* Mojo yang kuat. Fitur ini memungkinkan Anda memeriksa tipe, mengakses *field*, dan menghasilkan kode yang beradaptasi dengan bentuk suatu *struct*.

Sebagai contoh, definisikan sebuah *struct*, jadikan ia memenuhi (*conform*) *trait* `Equatable`, dan operator `==` akan otomatis bekerja:

```mojo
@fieldwise_init
struct Sensor(Equatable, Hashable, Writable):
    var id: Int
    var label: String
    var reading: Float64
```

Kode ini tidak menggunakan *operator overload* atau *boilerplate*. Mojo memeriksa *struct* tersebut pada *compile time*, mengecek bahwa setiap *field* mendukung kesetaraan, dan menghasilkan kode perbandingannya. Itulah yang dilakukan refleksi.

Refleksi tidak memiliki biaya *runtime*. Kompiler mengerjakan semuanya di awal dan menghasilkan kode yang seefisien kode yang ditulis manual.

Pada contoh ini, `Sensor` juga memenuhi `Hashable` dan `Writable`. Dengan memenuhinya, instans dapat digunakan sebagai kunci `Dict` atau elemen `Set`, serta dicetak dengan rapi tanpa kode tambahan.

## Memeriksa sebuah tipe

Gunakan alias `reflect[T]` untuk memeriksa tipe pada *compile time*. Bawaan di Mojo, alias ini merujuk ke `Reflected[T]`, sebuah tipe *handle* dengan metode statis untuk mengkueri tipe.

Kode berikut menggunakan `reflect[T]` untuk memeriksa struktur suatu tipe:

```mojo
def show_type[T: AnyType]():
    comptime type_name = reflect[T].name()
    comptime field_count = reflect[T].field_count()
    comptime field_names = reflect[T].field_names()
    comptime field_types = reflect[T].field_types()
    print("struct", type_name)
    comptime for idx in range(field_count):
        comptime field_name = field_names[idx]
        comptime field_type = reflect[field_types[idx]].name()
        var intro = "├──" if idx < (field_count - 1) else "└──"
        print(intro, " var ", field_name, ": ", field_type, sep="")
```

Buat beberapa tipe untuk mengujinya:

```mojo
@fieldwise_init
struct MyStruct:
    var x: String
    var y: Optional[Int]

comptime DefaultItemCount = 10

struct ParameterizedStruct[
    T: Movable & Deinitable, item_count: Int = DefaultItemCount
]:
    var list: List[Self.T]
    def __init__(out self):
        self.list = List[Self.T](...)

def main():
    show_type[MyStruct](); print()
    show_type[Optional[Float64]](); print()
    show_type[Dict[Int, String]](); print()
    show_type[ParameterizedStruct[String, item_count=5]]()
```

Saat dijalankan, kode ini mencetak nama setiap *struct* beserta *field* dan tipenya. *Loop* `comptime for` atas *field* diselesaikan pada *compile time*. Saat *runtime*, hanya pemanggilan `print()` hasilnya yang dieksekusi:

```text
struct tests.MyStruct
├── var x: String
└── var y: std.collections.optional.Optional[SIMD[DType.int, 1]]

struct std.collections.optional.Optional[SIMD[DType.float64, 1]]
└── var _value: std.utils.variant.Variant[, {}]

struct std.collections.dict.Dict[SIMD[DType.int, 1], String, \
  std.hash._ahash.AHasher[[0, 0, 0, 0] : SIMD[DType.uint64, 4]]]
├── var _table: std.collections._swisstable.SwissTable[\
  SIMD[DType.int, 1], String, std.hash._ahash.AHasher[\
  [0, 0, 0, 0] : SIMD[DType.uint64, 4]]]
└── var _order: List[SIMD[DType.int32, 1]]

struct tests.ParameterizedStruct[String, 5 : SIMD[DType.int, 1]]
└── var list: List[String]
```

Outputnya menggunakan nama yang diselesaikan oleh kompiler, dan tampilan persisnya dapat berubah seiring perkembangan kompiler.

Nama muncul dengan parameternya yang sudah diterapkan. Sebagian tercetak polos dan sebagian lainnya membawa *path* modul: `Int`, `Float64`, `Bool`, `String`, dan `List` tampil tanpa *path*, sedangkan `Dict`, `Optional`, dan `Set` menampilkan *path*-nya. *Struct* Anda sendiri membawa nama modul yang mendeklarasikannya. Alias diselesaikan ke tipe yang dirujuknya, sehingga `Int` dan `Float64` muncul sebagai tipe SIMD satu elemen di bawahnya. Nilai parameter dicetak beserta tipenya.

Jika Anda hanya membutuhkan nama tipe dasar, gunakan `base_name()`:

```mojo
print(reflect[List[Int]].base_name())       # List
print(reflect[Dict[String, Int]].base_name()) # Dict
```

Ketika Anda membutuhkan satu *field*, akses berdasarkan nama alih-alih melakukan iterasi:

```mojo
comptime host_handle = reflect[Config].field["host"]
var default_host: host_handle.T = "localhost"
print(default_host)  # localhost
```

Pencarian berbasis nama membutuhkan tipe konkret. Jika `T` berparameter, gunakan iterasi berbasis indeks sebagai gantinya.

## Mendeteksi perubahan tingkat *field* antara dua nilai

Bandingkan dua nilai dan daftarkan *field* mana yang berbeda. Gunakan ini untuk asersi pengujian, *audit log*, pelacakan perubahan, atau *debugging*.

```mojo
def diff_fields[T: AnyType](...) -> List[String]:
    comptime names = reflect[T].field_names()
    comptime types = reflect[T].field_types()
    var diffs = List[String]()
    comptime for idx in range(reflect[T].field_count()):
        comptime if conforms_to(types[idx], Equatable):
            ref a_val = reflect[T].field_ref[idx](...)
            ref b_val = reflect[T].field_ref[idx](...)
            if a_val != b_val:
                diffs.append(String(comptime (names[idx])))
    return diffs^
```

Sebagai contoh, pertimbangkan tipe konfigurasi berikut:

```mojo
@fieldwise_init
struct Config(Equatable):
    var host: String
    var port: Int
    var verbose: Bool
    var timeout: Float64
```

`diff_fields()` membandingkan dua nilai `Config` dan mengembalikan nama-nama *field* yang berbeda:

```mojo
def main():
    var old = Config("localhost", 8080, False, 30.0)
    var new = Config("localhost", 9090, True, 30.0)
    var changes = diff_fields(old, new)
    for name in changes:
        print("changed:", name)
# changed: port
# changed: verbose
```

## Tulis sekali, gunakan kembali di mana saja dengan *traits*

Refleksi sangat kuat ketika digunakan dalam *trait* dengan metode bawaan (*provided methods*). Metode tersebut berjalan untuk *struct* mana pun yang memenuhi persyaratan *trait*.

`MakeCopyable` menduplikasi setiap *field* yang dapat disalin (*copyable*) dari satu instans ke instans lain:

```mojo
trait MakeCopyable:
    def copy_to(self, mut other: Self):
        comptime field_count = reflect[Self].field_count()
        comptime field_types = reflect[Self].field_types()
        comptime Usable = Copyable & Deinitable
        comptime for idx in range(field_count):
            comptime field_type = field_types[idx]
            comptime if conforms_to(field_type, Usable):
                reflect[Self].field_ref[idx](...) = reflect[Self].field_ref[
                    idx
                ](...).copy()
```

*Struct* yang memenuhi *trait* menerima `copy_to()` tanpa menulis implementasi. Sebagai metode *trait*, `copy_to()` memiliki akses langsung ke `Self`. Anda tidak memerlukan parameter tipe.

```mojo
@fieldwise_init
struct MultiType(MakeCopyable, Writable):
    var w: String
    var x: Int
    var y: Bool
    var z: Float64
    def write_to[W: Writer](...):
        writer.write(String(t"[{self.w}, {self.x}, {self.y}, {self.z}]"))

def main():
    var original = MultiType("Hello", 1, True, 2.5)
    var target = MultiType("", 0, False, 0.0)
    original.copy_to(target)
    print(target)  # [Hello, 1, True, 2.5]
```

Anda mendefinisikan perilakunya sekali. Setiap *struct* yang memenuhi *trait* mendapatkannya sebagai metode bawaan.

## Tata letak, lokasi kode sumber, dan utilitas tipe

Alat-alat ini mengekspos detail tingkat lebih rendah seperti tata letak memori (*layout*), *lifetime*, dan informasi kode sumber.

### Tata letak *field* dan *byte offset*

Saat Anda membutuhkan tata letak *field* untuk serialisasi *zero-copy*, interoperabilitas C, atau perataan (*alignment*), gunakan `field_offset()`:

```mojo
struct Packet:
    var flags: UInt8
    var id: UInt32
    var payload: UInt64

def show_layout[T: AnyType]():
    var names = materialize[reflect[T].field_names()]()
    comptime for i in range(reflect[T].field_count()):
        comptime off = reflect[T].field_offset[index=i]()
        print(names[i], "at byte", off)

def main():
    show_layout[Packet]()
# flags at byte 0
# id at byte 4 (alignment padding: 3 bytes)
# payload at byte 8
```

`field_offset` menerima `name=` atau `index=` dan memperhitungkan *alignment padding*. Celah antara `flags` (1 byte) dan `id` (byte 4) menunjukkan kompiler menyisipkan 3 byte *padding* agar `id` sejajar pada batas 4 byte.

### Tipe dan *origin*

Dua fungsi menyediakan akses *compile-time* ke informasi tipe dan *lifetime* dari ekspresi:

- `type_of(x)` mengembalikan tipe dari sebuah ekspresi untuk digunakan pada posisi parameter:

  ```mojo
  def make_default[T: Defaultable]() -> T:
      return T()

  def main():
      var x = 42
      var y = make_default[type_of(x)]()
      print(y)  # 0
  ```

- `origin_of(x)` menangkap *origin* (*lifetime* dan mutabilitas) dari sebuah referensi.

  Di Mojo, setiap referensi memiliki *origin* yang melacak nilai mana yang dibacanya dan apakah ia dapat memutasi nilai tersebut. `origin_of(x)` menangkap informasi ini pada *compile time* sehingga Anda dapat meneruskannya melalui tanda tangan fungsi.

  Fungsi ini muncul pada tanda tangan tempat referensi yang dikembalikan harus terikat pada *lifetime* input:

  ```mojo
  from std.os import abort

  def first_ref[
      T: Movable
  ](...) -> ref[list[0]] T:
      if not list:
          abort("empty list")
      return list[0]

  def main():
      var l: List[Int] = [1, 2, 3]
      ref x = first_ref(l)
      print(x)   # 1
      x += 10    # memodifikasi list asli melalui referensi
      print(l)   # [11, 2, 3]
      l = []
      first_ref(l)  # abort dengan "empty list"
  ```

  Referensi yang dikembalikan berbagi *origin* dengan `list`, sehingga kompiler mengetahui bahwa referensi tersebut valid selama `list` masih ada. Keduanya tersedia tanpa impor.

### Lokasi kode sumber

`call_location()` mengembalikan lokasi kode sumber milik pemanggil, bukan lokasi pemanggilan `call_location()` itu sendiri. Saat membangun asersi atau validator, pesan kesalahan lebih berguna jika menunjuk ke lokasi pemanggilan (*call site*):

```mojo
from std.reflection import call_location

@inline(.always)
def require(
    cond: Bool, msg: String = "requirement failed"
) raises:
    if not cond:
        raise Error(call_location().prefix(msg))

def main() raises:
    var x = 5
    require(x > 10, "x must be > 10")
# Error: At /path/to/file.mojo:10:5: x must be > 10
```

Tandai fungsi pembungkusnya dengan `@inline(.always)` (atau `@inline(.nodebug)`). Dekorator itulah yang menjamin lokasi yang dilaporkan oleh fungsi; tanpanya, hasilnya bergantung pada apakah kompiler meng-*inline* pemanggilan tersebut atau tidak. `call_location()` juga menerima parameter opsional `inline_count`. Nilai *default*-nya (`1`) melaporkan lokasi pemanggilan langsung. Nilai yang lebih tinggi melewati level tambahan, dan kompiler harus meng-*inline* setiap level dalam rantai tersebut.

`source_location()` mengembalikan lokasi tempat `source_location()` dipanggil. Ini kurang berguna untuk *debugging* karena melaporkan lokasi pemanggilan, bukan pemanggilnya:

```mojo
from std.reflection import source_location

def log(msg: String):
    var loc = source_location()
    print(
        "[", loc.file_name(), ":", loc.line(), "] ",
        msg, sep=""
    )

def main():
    log("starting up")
# [/path/to/file.mojo:4:15] starting up
```

### Nama fungsi

Ambil nama kode sumber atau simbol *linker* sebuah fungsi pada *compile time*. Gunakan ini untuk *logging*, *tracing*, atau *dispatch*:

```mojo
from std.reflection import get_function_name, get_linkage_name

def process_data():
    pass

def main():
    print(get_function_name[process_data]())   # process_data
    print(get_linkage_name[process_data]())    # mangled symbol
```

`get_function_name[func]()` mengembalikan nama sebagaimana tertulis di kode sumber. `get_linkage_name[func]()` mengembalikan nama simbol hasil *mangling*.

Keduanya menerima fungsi sebagai nilai parameter.

## Pelajari lebih lanjut

Kunjungi dokumentasi paket *reflection* untuk detail API. Pelajari lebih lanjut tentang *traits*.
