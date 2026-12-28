# Mengirim Data ke Fungsi Mojo yang Diekspor

## General

Pustaka (*library*) Mojo dapat mengekspos fungsinya ke bahasa pemrograman lain melalui kombinasi dekorator `@export` dan efek `abi(.c)`. Dari sisi kode asing (*foreign code*), fungsi-fungsi tersebut dapat dipanggil selayaknya fungsi C biasa. Penjelasan mendalam mengenai pemetaan tipe dan kepemilikan memori dapat dilihat di halaman **C-compatible data types**, sedangkan panduan membangun *library* dan proses *linking* tersedia di **Example: Call Mojo from C**.

### Pola Utama Penerimaan dan Pengembalian Data
- **Handle Buram (*Opaque Handles*):** Ketika kode asing perlu menyimpan objek Mojo lalu mengirimkannya kembali, ekspor sepasang fungsi pembuat dan penghancur (contohnya `stats_new` dan `stats_free`). Memori dialokasikan dengan `alloc()`, dilepaskan pengawasannya ke pemanggil asing via `unsafe_leak()`, lalu diklaim kembali dan dibebaskan menggunakan `dealloc()`. Kode asing wajib membebaskan *handle* memakai fungsi yang diekspor Mojo—bukan `free()` atau `delete()`.
- **Struct:** Sisi Mojo mendeklarasikan *field* sesuai urutan C. Definisi *struct* di kedua bahasa menjadi kontrak yang tidak diperiksa secara otomatis; perubahan di satu sisi tanpa menyelaraskan sisi lain akan menghasilkan nilai keliru tanpa *error*.
- **Array:** Elemen *array* dari pemanggil dapat dibaca di sisi Mojo sebagai `Span` selama durasi pemanggilan. Karena *array* tetap milik pemanggil, jangan menyimpan *pointer* atau *span* tersebut setelah fungsi selesai.
- **String:** Parameter `const char*` hanya berupa tampilan (*view*) milik pemanggil yang harus disalin jika ingin disimpan. Jika fungsi Mojo mengembalikan *string* baru (dialokasikan dengan `alloc()` dan terminator nol via `unsafe_leak()`), ekspor pula fungsi *free* pendamping untuk menghitung panjang hingga terminator nol lalu memanggil `dealloc()`.
- **Callback:** Mengikuti konvensi C, fungsi Mojo menerima *callback* beserta pointer konteks `void*` dan mengembalikan konteks tersebut apa adanya selama eksekusi berlangsung.
- **Error:** Fungsi `abi(.c)` tidak diizinkan memakai `raise`. Semua *error* harus ditangani di dalam fungsi dan dilaporkan menggunakan gaya C (kode status, *null pointer*, atau argumen *out*).

---

## Attributes

Tabel berikut merangkum pola data, kepemilikan memori, serta mekanisme utama saat kode asing memanggil fungsi Mojo yang diekspor:

| Pola Data | Mekanisme Mojo | Pemilik Memori | Aturan Utama |
| :--- | :--- | :--- | :--- |
| **Opaque Handle** | `alloc()`, `unsafe_leak()`, `dealloc()`, `unsafe_bitcast[T]()` | Mojo (dikelola via *handle*) | Wajib dibebaskan dengan fungsi *free* ekspor Mojo, jangan `free()`/`delete()` asing. |
| **Struct** | Deklarasi *field* berurutan C (di Rust: `#[repr(C)]`) | Salinan (*by value*) | Kedua definisi *struct* adalah kontrak manual tanpa validasi otomatis. |
| **Array** | `Span(unsafe_ptr=..., length=...)` | Pemanggil asing | Baca hanya selama panggilan berlangsung; pastikan *pointer* non-null untuk koleksi kosong. |
| **String** | `alloc()` + terminator nol + `unsafe_leak()` | Pemanggil (input) / Mojo (output) | Salin input bila perlu disimpan; ekspor fungsi *free* khusus untuk output *string*. |
| **Callback** | `def(...) thin abi(.c)` + konteks `void*` | Pemanggil asing | Mojo tidak membaca konteks; tanda tangan *callback* harus cocok persis. |
| **Error** | Kode status / *null pointer* / argumen *out* | — | Fungsi `abi(.c)` tidak bisa menggunakan `raise`. |

---

## Examples

Berikut adalah 4 contoh kode lengkap dari dokumentasi ini beserta cara pemanggilannya dari C++, Rust, dan C:

### 1. Opaque Handle (`Stats` di Mojo dan `unique_ptr` di C++)
**Sisi Mojo:**
```mojo
from std.memory import MutOpaquePointer
from std.memory.alloc import alloc, dealloc, Allocation, Layout

@fieldwise_init
struct Stats:
    var count: Int
    var mean: Float64

comptime Handle = MutOpaquePointer[MutUnsafeUntrackedOrigin]

@export("stats_new")
def stats_new() abi(.c) -> Handle:
    var stats = alloc(Layout[Stats].single()).unsafe_leak()
    stats.write(Stats(count=0, mean=0.0))
    return stats.unsafe_bitcast[NoneType]()

@export("stats_free")
def stats_free(handle: Handle) abi(.c):
    dealloc(Allocation(
        unsafe_owned_ptr=handle.unsafe_bitcast[Stats](),
        layout=Layout[Stats].single(),
    ))
```
**Sisi C++:**
```cpp
extern "C" {
struct Stats;
Stats *stats_new(void);
double stats_add(Stats *stats, double value);
void stats_free(Stats *stats);
}

std::unique_ptr<Stats, decltype(&stats_free)> stats(stats_new(), stats_free);
```

### 2. Struct (`Point` di Mojo dan `#[repr(C)]` di Rust)
**Sisi Mojo:**
```mojo
from std.math import sqrt

@fieldwise_init
struct Point:
    var x: Float64
    var y: Float64

@export("distance")
def distance(a: Point, b: Point) abi(.c) -> Float64:
    return sqrt((a.x - b.x) ** 2 + (a.y - b.y) ** 2)
```
**Sisi Rust:**
```rust
#[repr(C)]
struct Point { x: f64, y: f64 }

unsafe extern "C" {
    fn distance(a: Point, b: Point) -> f64;
}
```

### 3. Array (`rms` di Mojo dan `std::vector` di C++)
**Sisi Mojo:**
```mojo
from std.ffi import c_size_t
from std.math import sqrt

@export("rms")
def rms(
    samples: Pointer[Float32, ImmUnsafeUntrackedOrigin], count: c_size_t
) abi(.c) -> Float64:
    var total: Float64 = 0
    for sample in Span(unsafe_ptr=samples, length=Int(count)):
        total += Float64(sample) ** 2
    return sqrt(total / Float64(count))
```
**Sisi C++:**
```cpp
extern "C" double rms(const float *samples, size_t count);

std::vector<float> samples = {3.0f, -4.0f, 3.0f, -4.0f};
// data() pada vector kosong bisa bernilai null, sedangkan rms() membutuhkan pointer non-null.
double level = samples.empty() ? 0.0 : rms(samples.data(), samples.size());
```

### 4. Callback dengan Konteks (`integrate_sin` di Mojo dan pemanggil C)
**Sisi Mojo:**
```mojo
from std.ffi import c_double, c_int
from std.math import pi, sin
from std.memory import MutOpaquePointer

comptime Context = MutOpaquePointer[MutUnsafeUntrackedOrigin]
comptime Progress = def(c_double, Context) thin abi(.c)

@export("integrate_sin")
def integrate_sin(
    steps: c_int, progress: Progress, context: Context
) abi(.c) -> c_double:
    var width = pi / Float64(steps)
    var area: Float64 = 0
    for i in range(Int(steps)):
        area += sin((Float64(i) + 0.5) * width) * width
        progress(Float64(i + 1) / Float64(steps), context)
    return area
```
**Sisi C:**
```c
static void report(double fraction, void *context) {
    int *calls = context;
    ++*calls;
    printf("%.0f%%\n", fraction * 100);
}

int calls = 0;
double area = integrate_sin(4, report, &calls);
```

---

## Security and Privacy

- **Validasi Tipe Handle & Callback:** Tidak ada pemeriksaan otomatis apakah `handle` pada `unsafe_bitcast[Stats]()` benar-benar menunjuk ke objek `Stats`, maupun apakah tanda tangan *callback* di C cocok persis dengan `Progress` di Mojo. Ketidakcocokan memicu *undefined behavior*.
- **Bahaya Pencampuran Allocator:** Memanggil `free()` atau `delete()` asing pada memori yang dialokasikan oleh `alloc()` Mojo dapat merusak *heap* karena *deallocator* asing tidak mengenali mekanisme alokasi Mojo.
- **Keamanan Pointer Array & String:** Pemanggil harus menjaga agar `samples.data()` bukan *null* ketika memanggil `rms()`, dan sisi Mojo dilarang menyimpan *pointer*/*span* ke data pemanggil setelah fungsi kembali karena pemanggil dapat mengubah ukuran atau menghancurkan memorinya.

---

## Technical Summary

- `alloc()` mengembalikan objek `Allocation` yang wajib ditangani secara eksplisit di Mojo agar tidak memicu kebocoran memori; `unsafe_leak()` memindahkan tanggung jawab tersebut ke pemanggil asing.
- Saat membebaskan memori *string* hasil `alloc()`, fungsi *free* yang diekspor Mojo memperoleh kembali ukuran alokasi dengan menghitung karakter hingga terminator nol sebelum memanggil `dealloc()`.

---

## Specifications

- **Konvensi Ekspor:** Menggunakan `@export("nama_fungsi")` beserta efek `abi(.c)`.
- **Larangan `raise`:** Fungsi ber-`abi(.c)` tidak boleh melakukan `raise` *error*; pelaporan kesalahan wajib menggunakan pola C.
- **Tata Letak Struct:** Urutan dan tipe *field* harus selaras dengan kontrak C (misalnya `#[repr(C)]` pada Rust).

---

## Compatibility

- **Lintas Bahasa Pemanggil:** Mendukung pemanggilan dari **C**, **C++** (`extern "C"`, `std::unique_ptr`, `std::vector`), serta **Rust** (`#[repr(C)]`, `unsafe extern "C"`).

---

## References

https://mojolang.org/docs/manual/interop/passing-data-to-mojo/
