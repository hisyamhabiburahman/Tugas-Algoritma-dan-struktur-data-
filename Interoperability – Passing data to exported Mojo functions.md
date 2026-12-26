# Mengirim data ke fungsi Mojo yang diekspor

Library Mojo mengekspor fungsi dengan `@export` dan `abi(.c)`, dan kode asing (*foreign code*) memanggilnya seperti fungsi C biasa. Contoh-contoh ini menampilkan sisi Mojo secara lengkap, dengan pemanggil (*caller*) singkat dalam C, C++, atau Rust. *C-compatible data types* menjelaskan tipe serta aturan kepemilikan (*ownership*) yang digunakan. Untuk membangun library dan menautkan pemanggil, lihat *Example: Call Mojo from C*.

## Handle buram (*Opaque handles*)

Kode asing menyimpan sebuah *handle* dan mengembalikannya lagi. Ekspor satu fungsi yang membuat nilai dan satu fungsi yang menghancurkannya. Pada contoh ini, `Stats` adalah struct Mojo biasa yang menyimpan jumlah berjalan (*running count*) dan rata-rata (*mean*):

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

`alloc()` mengembalikan `Allocation`. Mojo mewajibkan Anda membuang/menangani `Allocation` secara eksplisit agar memorinya tidak bocor secara tidak sengaja. `unsafe_leak()` menanganinya dengan menyerahkan memori tersebut ke pemanggil asing. `stats_free()` mengambil kembali kepemilikan dengan membangun ulang `Allocation`, dan `dealloc()` membebaskan memorinya.

Ekspor lain, seperti `stats_add()` yang mencatat nilai, mengubah *handle* kembali menjadi pointer `Stats` dengan `unsafe_bitcast[Stats]()`. Tidak ada mekanisme yang memeriksa apakah *handle* tersebut benar-benar menunjuk ke `Stats`.

Pemanggil C++ mendeklarasikan `Stats` tanpa mendefinisikannya, sehingga tidak bisa melihat isinya. Ia membiarkan `unique_ptr` memanggil `stats_free()` saat *handle* keluar dari cakupan (*scope*):

```cpp
extern "C" {
struct Stats;
Stats *stats_new(void);
double stats_add(Stats *stats, double value);
void stats_free(Stats *stats);
}

std::unique_ptr<Stats, decltype(&stats_free)> stats(stats_new(), stats_free);
```

Kode asing membebaskan *handle* menggunakan fungsi yang Anda ekspor, jangan pernah memakai `free()` atau `delete()` miliknya sendiri—keduanya tidak tahu bagaimana Mojo mengalokasikan memori tersebut.

## Struct

Sisi Mojo mendeklarasikan *field* dalam urutan C dan mengekspor fungsi yang menerima struct tersebut:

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

Rust memberikan tata letak C pada struct dengan `#[repr(C)]`:

```rust
#[repr(C)]
struct Point { x: f64, y: f64 }

unsafe extern "C" {
    fn distance(a: Point, b: Point) -> f64;
}
```

Kedua definisi struct tersebut membentuk kontrak. Tidak ada yang membandingkannya secara otomatis. Jika sebuah *field* berubah di satu sisi tetapi tidak di sisi lain, Anda akan mendapat nilai yang salah, bukan *error*.

## Array

Sisi Mojo memandang elemen-elemennya sebagai `Span` selama panggilan berlangsung:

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

Pemanggil C++ mengirimkan `data()` dan `size()` dari `std::vector`:

```cpp
extern "C" double rms(const float *samples, size_t count);

std::vector<float> samples = {3.0f, -4.0f, 3.0f, -4.0f};
// data() pada vector kosong bisa bernilai null, sedangkan rms() membutuhkan pointer non-null.
double level = samples.empty() ? 0.0 : rms(samples.data(), samples.size());
```

Pemanggil memiliki sampel-sampel tersebut. Baca saat panggilan berlangsung, dan jangan simpan pointer maupun span setelah `rms()` kembali. Setelah panggilan selesai, pemanggil boleh memperbesar vector atau menghancurkannya.

## String

Fungsi yang diekspor dan menerima `const char*` menerima tampilan (*view*) yang dimiliki oleh pemanggil. Baca selama panggilan berlangsung, lalu salin apa pun yang perlu Anda simpan.

Fungsi yang diekspor dan mengembalikan string baru mengalokasikannya dengan `alloc()`, menyalin byte beserta terminator nol, lalu mengembalikan pointer dari `unsafe_leak()`. Kode asing tidak dapat melepas memori tersebut dengan `free()` miliknya sendiri, jadi ekspor fungsi *free* yang sesuai untuk dipanggil sekali per string. `dealloc()` membutuhkan panjang alokasi, dan fungsi *free* tersebut mendapatkannya kembali dengan menghitung hingga terminator nol.

## Callback

Library Mojo yang menerima *callback* mengikuti konvensi C: ia menerima konteks `void*` bersama *callback* dan mengembalikan konteks tersebut tanpa perubahan. Fungsi yang diekspor ini menjalankan komputasi per langkah dan melaporkan progresnya setelah tiap langkah:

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

Pemanggil C mengirimkan *callback* beserta pointer ke *state*-nya sendiri:

```c
static void report(double fraction, void *context) {
    int *calls = context;
    ++*calls;
    printf("%.0f%%\n", fraction * 100);
}

int calls = 0;
double area = integrate_sin(4, report, &calls);
```

Pemanggil memiliki konteks tersebut. Mojo tidak pernah membacanya, dan mengembalikannya hanya selama panggilan ke `integrate_sin()`. Tidak ada yang memeriksa apakah tanda tangan (*signature*) *callback* di C cocok dengan `Progress` di Mojo. Ketidakcocokan akan menghasilkan *undefined behavior*, bukan *error*.

## Error

Fungsi yang diekspor dengan `abi(.c)` tidak bisa melakukan `raise`. Tangani *error* di dalam fungsi, dan laporkan dengan cara C: kembalikan kode status, kembalikan pointer null, atau kirimkan detailnya melalui argumen keluaran (*out argument*) bergaya C.
