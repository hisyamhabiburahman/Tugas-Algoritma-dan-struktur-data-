# Meneruskan data ke fungsi C ABI (Passing data to C ABI functions)

Contoh-contoh ini memanggil fungsi dari *C standard library*, sehingga dapat dijalankan tanpa langkah *build* tambahan. Fungsi di *library* Anda sendiri mengikuti aturan yang sama. **C-compatible data types** menjelaskan tipe-tipe serta aturan kepemilikan yang menjadi dasar contoh-contoh ini.

Setiap contoh memanggil `external_call["name", ReturnType](arguments)`. Parameternya menyebutkan nama fungsi C dan tipe kembaliannya. Mojo menginferensikan tipe argumen dari nilai yang Anda teruskan, jadi teruskan nilai dengan tipe C yang diharapkan fungsi—misalnya `c_int(17)` untuk `int`, bukan `17` polos yang diperlakukan Mojo sebagai `Int`, bukan `c_int`. Komentar di atas tiap pemanggilan menunjukkan prototipe C yang sesuai.

## Argumen out ala C (C-style out arguments)

Argumen *out* "ala C" adalah hasil yang ditulis melalui sebuah argumen. Pola lama ini—yang bahkan lebih tua dari C itu sendiri—memungkinkan prosedur atau fungsi mengembalikan hasil, sering kali dalam bentuk *flag* keberhasilan dan datanya. Di C, argumen tersebut adalah *pointer* ke variabel milik pemanggil.

`frexp()` milik C memecah angka menjadi *mantissa* (yang dikembalikan) dan eksponen (yang ditulis melalui *pointer*):

```mojo
from std.ffi import external_call, c_double, c_int

def main():
    # double frexp(double x, int *exp);
    var exponent: c_int = 0
    var mantissa = external_call["frexp", c_double](
        c_double(12.0), Pointer(to=exponent)
    )
    print(mantissa, exponent)  # 0.75 4
```

Arahkan argumen *out* ala C ke `var` lokal atau argumen `mut`. *Pointer* ke argumen fungsi yang *immutable* memberikan memori ke C yang diperlakukan Mojo sebagai *read-only*. Pemanggilan tetap terkompilasi, dan penulisan melalui *pointer* tersebut adalah *undefined behavior*.

## Structs

`div()` milik C mengembalikan *struct* secara nilai (*by value*):

```mojo
from std.ffi import external_call, c_int

@fieldwise_init
struct DivT(RegisterPassable):
    var quot: c_int
    var rem: c_int

def main():
    var r = external_call["div", DivT](c_int(17), c_int(5))
    print(r.quot, r.rem)  # 3 2
```

*Struct* yang diteruskan lewat *pointer* bekerja seperti argumen *out* ala C lainnya. `clock_gettime()` mengisi `timespec` yang dimiliki kode Anda:

```mojo
from std.ffi import external_call, c_int, c_long

comptime CLOCK_REALTIME = c_int(0)

@fieldwise_init
struct Timespec:
    var tv_sec: Int64  # time_t
    var tv_nsec: c_long

def main():
    var now = Timespec(tv_sec=0, tv_nsec=0)
    # int clock_gettime(clockid_t clock, struct timespec *tp);
    _ = external_call["clock_gettime", c_int](CLOCK_REALTIME, Pointer(to=now))
    print(now.tv_sec, now.tv_nsec)
```

## Opaque handles

`fopen()` mengembalikan *handle* `FILE*`. Contoh ini membaca satu baris lalu menutup file:

```mojo
from std.ffi import external_call, c_char, c_int, CStringSpan
from std.memory import MutOpaquePointer

comptime FILE = Optional[MutOpaquePointer[MutUnsafeUntrackedOrigin]]

def main() raises:
    # FILE *fopen(const char *path, const char *mode);
    var file = external_call["fopen", FILE](
        "/etc/hosts".as_c_string_span(), "r".as_c_string_span()
    )
    guard file else:
        return
    var line = Array[c_char, 256](fill=0)
    # char *fgets(char *buf, int size, FILE *stream);
    _ = external_call[
        "fgets", Optional[Pointer[c_char, MutUnsafeUntrackedOrigin]]
    ](line.unsafe_ptr(), c_int(len(line)), file)
    var text = CStringSpan(unsafe_from_ptr=line.unsafe_ptr())
    print(String(from_utf8=text.as_bytes()), end="")
    # int fclose(FILE *stream);
    _ = external_call["fclose", c_int](file)
```

*Handle* tersebut milik *library* C. Tutup sekali dengan fungsi milik *library* itu sendiri, dan jangan gunakan setelahnya. Mojo tidak melacaknya, sehingga Mojo tidak bisa menutupnya untuk Anda.

*Standard library* juga memanggil `fclose()`, dan mendeklarasikan *handle*-nya dengan cara yang sama seperti `FILE` di sini. Deklarasikan setiap fungsi C dengan satu cara di dalam satu program. Saat memanggil fungsi C yang juga dipakai *standard library*, samakan tipe Mojo-nya dengan *standard library*. Beberapa deklarasi yang saling bertentangan gagal di-*build* dengan *error* `conflicting-signature`. Penyamaran ini tidak berlaku untuk `free()`, seperti dijelaskan pada **Memori C**.

## Memori C

Beberapa API C membutuhkan memori dari *allocator* C, misalnya ketika *library* membebaskan memori itu sendiri di kemudian hari. `malloc()` mengembalikan *null* saat gagal, jadi deklarasikan hasilnya sebagai `Optional`. Memorinya milik C, sehingga *origin*-nya *untracked*:

```mojo
from std.ffi import external_call, c_size_t

def main():
    comptime SIZE = 64
    # void *malloc(size_t size);
    var block = external_call[
        "malloc", Optional[Pointer[UInt8, MutUnsafeUntrackedOrigin]]
    ](c_size_t(SIZE))
    guard case .some(ptr) = block else:
        return
    var bytes = Span(unsafe_ptr=ptr, length=SIZE)
    bytes[0] = 42
    print(bytes[0])  # 42
    # void free(void *ptr);
    external_call["free", NoneType](ptr)
```

Mojo tidak membebaskan memori ini. Bebaskan sekali dengan `free()`, kecuali jika Anda menyerahkannya ke *library* C yang membebaskannya. Bungkus *pointer* dalam `Span` dengan ukuran yang diminta, lalu baca dan tulis melalui *span* tersebut.

*Standard library* mendeklarasikan `free()` secara berbeda. Program yang memanggil `free()` lewat `external_call` gagal di-*build* jika juga memakai `input()` atau `subprocess.run()`.

Blok `with` dapat membebaskan memori untuk Anda. *Struct* mengalokasikan di inisialisasinya, dan `__exit__()` memanggil `free()` saat blok berakhir, bahkan ketika blok memicu *error*:

```mojo
from std.ffi import external_call, c_size_t

struct CBuffer:
    var ptr: Pointer[UInt8, MutUnsafeUntrackedOrigin]
    var size: Int

    def __init__(out self, size: Int) raises:
        var block = external_call[
            "malloc", Optional[Pointer[UInt8, MutUnsafeUntrackedOrigin]]
        ](c_size_t(size))
        guard case .some(ptr) = block else:
            raise Error("malloc failed")
        self.ptr = ptr
        self.size = size

    def __enter__(self) -> Span[UInt8, MutUnsafeUntrackedOrigin]:
        return Span(unsafe_ptr=self.ptr, length=self.size)

    def __exit__(self):
        external_call["free", NoneType](self.ptr)

def main() raises:
    with CBuffer(1024) as buf:
        buf[0] = 42
        print(buf[0])  # 42
```

Pola yang sama bisa menutup *handle* `FILE*` dengan `fclose()`. Jangan menyimpan salinan `buf` setelah blok berakhir: salinannya memang masih berupa `Span` yang valid, tetapi memori di baliknya sudah hilang.

## Buffer

Periksa apakah fungsi menghitung elemen atau *byte*. `getentropy()` mengisi *buffer* dengan *byte* acak, dan argumen panjangnya menghitung *byte*:

```mojo
from std.ffi import external_call, c_int, c_size_t

def main():
    var key = Array[UInt8, 16](fill=0)
    # int getentropy(void *buf, size_t len);
    var status = external_call["getentropy", c_int](
        key.unsafe_ptr(), c_size_t(len(key))
    )
    print(status, key[0], key[15])  # 0, lalu dua byte acak
```

*Buffer* tersebut milik Mojo. C menulis ke dalamnya selama pemanggilan dan tidak menyimpan apa pun setelahnya.

## Strings

Program sering mengonfigurasi *library* C melalui *environment* sebelum *library* dimulai. Satu tugas itu memperlihatkan tiga pemilik berbeda: Mojo, *environment*, dan memori dari `malloc()`:

```mojo
from std.ffi import external_call, c_char, c_int, CStringSpan

def main() raises:
    var setting = String("OMP_NUM_THREADS=4")
    # char *strdup(const char *s);
    var copy = external_call[
        "strdup", Optional[Pointer[c_char, MutUnsafeUntrackedOrigin]]
    ](setting.as_c_string_span())
    if not copy:
        return
    # int putenv(char *string);
    _ = external_call["putenv", c_int](copy)
    # char *getenv(const char *name);
    var value = external_call[
        "getenv", Optional[Pointer[c_char, ImmUnsafeUntrackedOrigin]]
    ]("OMP_NUM_THREADS".as_c_string_span())
    if value:
        var text = CStringSpan(unsafe_from_ptr=value.value())
        print(String(from_utf8=text.as_bytes()))  # 4
```

`putenv()` menyimpan *pointer* yang Anda teruskan. *Span* dari `setting` akan menunjuk ke memori yang sudah dibebaskan begitu Mojo menghancurkan `setting`, sehingga contoh ini memberi C salinannya sendiri. `strdup()` membuat salinan itu di memori dari `malloc()`. *Environment* menyimpan salinan tersebut selama umur proses, jadi jangan bebaskan.

`getenv()` mengembalikan *pointer* ke dalam *environment*, yang dimiliki C dan dapat berubah nanti. Salin nilainya ke `String` Mojo segera, dan jangan pernah membebaskannya.

Terkadang fungsi C mengembalikan memori `malloc()` yang tidak disimpannya, seperti salinan `strdup()` yang hanya Anda baca. Bebaskan memori itu dengan `free()` setelah selesai.

Fungsi C lain menulis *string* ke *buffer* yang Anda miliki. `gethostname()` menyalin nama mesin ke `Array` Mojo:

```mojo
from std.ffi import external_call, c_char, c_int, c_size_t, CStringSpan

def main() raises:
    var name = Array[c_char, 256](fill=0)
    # int gethostname(char *name, size_t len);
    var status = external_call["gethostname", c_int](
        name.unsafe_ptr(), c_size_t(len(name) - 1)
    )
    if status == 0:
        var text = CStringSpan(unsafe_from_ptr=name.unsafe_ptr())
        print(String(from_utf8=text.as_bytes()))
```

Nama yang tidak muat bisa terpotong atau membuat pemanggilan gagal, tergantung platform. Salinan yang terpotong bisa kehilangan *byte* nol penutup. Contoh ini mengisi *array* dengan nol dan meneruskan satu *byte* lebih sedikit dari ukurannya, sehingga *byte* terakhir selalu nol.

Beberapa fungsi juga mengembalikan *pointer* ke dalam *buffer* Anda, seperti `getcwd()`. Deklarasikan hasil tersebut dengan *origin* milik *buffer* Anda, misalnya `Optional[Pointer[c_char, origin_of(buf)]]`, agar Mojo menjaga *buffer* tetap hidup saat Anda memakai hasilnya.

## Callbacks

`bsearch()` milik C memanggil fungsi perbandingan saat mencari di *array* terurut. Contoh ini memeriksa nomor *port* terhadap tabel *port* yang umum dikenal:

```mojo
from std.ffi import external_call, c_int, c_size_t
from std.memory import ImmOpaquePointer
from std.sys import size_of

def compare_ports(
    key: ImmOpaquePointer[ImmUnsafeUntrackedOrigin],
    item: ImmOpaquePointer[ImmUnsafeUntrackedOrigin],
) abi(.c) -> c_int:
    var wanted = key.unsafe_bitcast[UInt16]()[]
    var entry = item.unsafe_bitcast[UInt16]()[]
    return c_int(-1) if wanted < entry else c_int(wanted > entry)

def main():
    var well_known: List[UInt16] = [22, 25, 53, 80, 123, 143, 443, 993]
    var port = UInt16(443)
    # void *bsearch(const void *key, const void *base, size_t count,
    #               size_t size, int (*compare)(const void *, const void *));
    var found = external_call[
        "bsearch", Optional[Pointer[UInt16, ImmUnsafeUntrackedOrigin]]
    ](
        Pointer(to=port),
        well_known.unsafe_ptr(),
        c_size_t(len(well_known)),
        c_size_t(size_of[UInt16]()),
        compare_ports,
    )
    print(port, "is well known" if found else "isn't well known")
```

`bsearch()` mengembalikan *null* saat tidak menemukan apa pun, sehingga hasilnya adalah *pointer* `Optional`. Fungsi ini juga mensyaratkan *array* yang terurut; mencari di *array* yang tidak terurut adalah *undefined behavior* dan tidak melaporkan *error*.

`bsearch()` memanggil fungsi perbandingan hanya saat `bsearch()` itu sendiri berjalan. Fungsi C lain menyimpan *callback* lalu memanggilnya nanti, seperti *completion handler* atau fungsi yang didaftarkan dengan `atexit()`. Semua yang dibaca *callback* tersimpan—termasuk konteksnya—harus tetap hidup hingga pemanggilan terakhirnya.

Fungsi perbandingan membandingkan nilainya dan mengembalikan `-1`, `0`, atau `1`. Jangan mengembalikan `wanted - entry` (jalan pintas umum di C), karena pengurangan dapat mengalami *overflow* untuk tipe *integer* lebar dan mengembalikan tanda yang salah, sehingga pencarian meleset tanpa *error*.

Untuk contoh lengkap yang mengurutkan dengan `qsort()`, lihat **Lambdas and FFI interop**.

## Errors

C melaporkan *error* melalui nilai kembalian, *null pointer*, dan argumen *out* ala C—bukan lewat *exception*. Banyak fungsi *library* C juga mengatur `errno`, yaitu kode *error* yang disimpan terpisah untuk tiap *thread*. Baca dengan `get_errno()` dari `std.ffi` tepat setelah pemanggilan gagal, sebelum pemanggilan lain mengubahnya:

```mojo
from std.ffi import external_call, get_errno
from std.memory import MutOpaquePointer

comptime FILE = Optional[MutOpaquePointer[MutUnsafeUntrackedOrigin]]

def main():
    # FILE *fopen(const char *path, const char *mode);
    var file = external_call["fopen", FILE](
        "/no/such/file".as_c_string_span(), "r".as_c_string_span()
    )
    if not file:
        print("fopen failed:", get_errno())  # No such file or directory
```

Periksa nilai kembalian terlebih dahulu. `errno` baru bermakna setelah pemanggilan melaporkan kegagalan; pemanggilan yang berhasil bisa membiarkan nilai lama tetap ada.

Agar sisa kode Mojo Anda menangani kegagalan C sebagai *error*, periksa hasilnya di dalam *wrapper* kecil lalu *raise*:

```mojo
from std.ffi import external_call, c_int, c_long, get_errno

comptime CLOCK_REALTIME = c_int(0)

@fieldwise_init
struct Timespec:
    var tv_sec: Int64  # time_t
    var tv_nsec: c_long

def clock_nanos(clock: c_int) raises -> Int64:
    var now = Timespec(tv_sec=0, tv_nsec=0)
    # int clock_gettime(clockid_t clock, struct timespec *tp);
    if external_call["clock_gettime", c_int](clock, Pointer(to=now)) != 0:
        raise Error("clock_gettime failed: ", get_errno())
    return now.tv_sec * 1_000_000_000 + Int64(now.tv_nsec)

def main() raises:
    print(clock_nanos(CLOCK_REALTIME))
```

*Wrapper* membaca `errno` sebelum melakukan apa pun lagi, sehingga pesannya melaporkan kegagalan yang benar-benar terjadi.

## Periksa deklarasi Anda

Baik `external_call()` maupun `get_function()` tidak memeriksa deklarasi terhadap fungsi C yang dinamainya. Pastikan setiap deklarasi cocok dengan *header* C-nya: jumlah argumen, tipe tiap argumen, dan tipe kembalian. Pastikan juga tiap *pointer* valid dan tiap *cast* menggambarkan data yang sebenarnya. Ketidakcocokan menghasilkan hasil
