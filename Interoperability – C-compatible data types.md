# Tipe Data yang Kompatibel dengan C (C-compatible Data Types)

## General

Saat Mojo bertukar data dengan bahasa pemrograman lain melalui C ABI, hanya sekumpulan kecil tipe data yang dikenali oleh C yang dapat melintas secara langsung:
- Bilangan bulat (*integers*) dan bilangan *floating-point*.
- *Pointer*, termasuk *pointer* yang menunjuk ke *struct* yang kompatibel dengan C.
- *Array*, yang dikirim dalam bentuk *pointer* disertai nilai panjangnya.
- *String*, yang direpresentasikan sebagai *pointer* `char*` berakhiran *byte* nol (*null-terminated*).
- *Thin function pointer*, misalnya fungsi *callback* untuk perbandingan.

Sebaliknya, beberapa tipe tingkat tinggi tidak dapat melewati batas C ABI secara langsung, yaitu *class*, objek, *generics*, *closure* yang menangkap *state*, *exception* atau tipe *error* bawaan bahasa, serta *string* dan koleksi spesifik bahasa. Oleh karena itu, pesan *error* dikirim melalui nilai kembalian atau *null pointer* alih-alih *exception*. Karena batasan ini, *wrapper* di sekitar pustaka eksternal umumnya berukuran kecil: ia hanya membuka fungsi bertipe C sambil menyimpan tipe kaya di sisi internalnya masing-masing.

### Kepemilikan (Ownership) dan Masa Hidup (Lifetime)
Keamanan berbagi memori lintas bahasa bergantung pada dua hal terpisah: **kepemilikan** (siapa pihak yang bertugas membebaskan memori) dan **lifetime** (berapa lama *pointer* ke memori tersebut tetap sah). Sebelum bertukar *pointer*, pastikan siapa yang mengalokasikan memori, siapa yang membebaskannya beserta *deallocator*-nya, serta berapa lama sisi lain membutuhkannya.

Tipe nilai kecil seperti angka, *boolean*, dan *struct* kecil dikirim sebagai salinan (*by value*) sehingga tidak memerlukan pembebasan memori bersama. Sebaliknya, *pointer*, *string*, *buffer*, dan *handle* dikirim sebagai alamat memori pinjaman (*borrowed pointer*). Memori yang dialokasikan oleh kode eksternal tidak dimiliki oleh Mojo, sehingga *pointer*-nya harus memakai *origin* tak terlacak seperti `MutUnsafeUntrackedOrigin`.

Di sisi Mojo, *origin* memastikan nilai tetap hidup selama pemanggilan fungsi eksternal berlangsung. Namun, *origin* tidak bisa mengawasi apa yang dilakukan kode eksternal setelah pemanggilan selesai. Mojo dapat menghancurkan suatu nilai segera setelah penggunaan terakhirnya, sehingga apabila kode eksternal menyimpan *pointer* tersebut, Anda harus menjaga datanya tetap hidup secara manual. Waspadai pula *pointer* usang (*stale*)—misalnya saat `List` memindahkan penyimpanannya ketika membesar (ambil `unsafe_ptr()` tepat sebelum pemanggilan setelah seluruh `append()`) atau ketika *string* lingkungan dari `getenv()` berubah.

---

## Attributes

Tabel berikut merangkum pemetaan tipe C, alias di `std.ffi`, dan ekuivalennya di Mojo agar ukuran data selalu mengikuti C ABI platform target secara otomatis:

| Tipe C | Alias `std.ffi` | Tipe Mojo Ekuivalen | Catatan |
| :--- | :--- | :--- | :--- |
| `char` | `c_char` | Bergantung platform | *Unsigned* di Linux ARM64, *signed* di platform lain; umum dipakai sebagai `char*` |
| `signed char` | Tidak ada | `Int8` | — |
| `unsigned char` | `c_uchar` | `UInt8` | — |
| `short` | `c_short` | `Int16` | — |
| `unsigned short` | `c_ushort` | `UInt16` | — |
| `int` | `c_int` | `Int32` | Berbeda dengan `Int` Mojo (64-bit) |
| `unsigned int` | `c_uint` | `UInt32` | — |
| `long` | `c_long` | Bergantung platform | 64-bit di macOS dan Linux |
| `unsigned long` | `c_ulong` | Bergantung platform | Menyesuaikan lebar `c_long` |
| `long long` | `c_long_long` | `Int64` | — |
| `unsigned long long` | `c_ulong_long` | `UInt64` | — |
| `int8_t` … `int64_t` | Tidak ada | `Int8` … `Int64` | — |
| `uint8_t` … `uint64_t` | Tidak ada | `UInt8` … `UInt64` | — |
| `size_t` | `c_size_t` | `UInt` | Untuk ukuran dan jumlah |
| `ssize_t` | `c_ssize_t` | `Int` | Untuk ukuran bertanda |
| `pid_t` | `c_pid_t` | `Int32` | ID proses; alias dari `c_int` |
| `intptr_t`, `ptrdiff_t` | Tidak ada | `Int` | Seukuran *pointer*; gunakan `UInt` untuk `uintptr_t` |
| `bool` | Tidak ada | `Bool` | Ukuran satu *byte* |
| `float` | `c_float` | `Float32` | — |
| `double` | `c_double` | `Float64` | — |
| `long double` | Tidak ada | Tidak ada | 8 *byte* di macOS ARM64, 16 *byte* di Linux |
| `void*` | Tidak ada | `OpaquePointer` | Alias dari `Pointer[NoneType]` di `std.memory` |

**Catatan Penting Setiap Kategori Tipe:**
- **Pointers:** `Pointer[T]` di Mojo tidak dapat bernilai *null*. Jika fungsi C berpotensi mengembalikan *null*, bungkus dengan `Optional` dan periksa terlebih dahulu.
- **Opaque Handles:** *Handle* seperti `FILE*` dideklarasikan sebagai `OpaquePointer` dengan `MutUnsafeUntrackedOrigin` (serta `Optional` bila dapat bernilai *null*).
- **Structs & Unions:** Deklarasikan *struct* dengan urutan, ukuran, dan *alignment* *field* yang identik dengan C. Gunakan `Array[c_char, N]` untuk *array* berukuran tetap (jangan memakai `SIMD` karena perbedaan aturan *alignment*). *Union* C dipetakan ke `UnsafeUnion` dari `std.ffi` dengan tipe anggota yang unik.
- **Arrays:** Diteruskan sebagai `unsafe_ptr()` beserta hitungan elemen atau *byte*. Di sisi Mojo yang di-*export*, *array* eksternal dapat dibaca sebagai `Span`.
- **Strings:** Gunakan `as_c_string_span()` pada *string* *mutable* untuk menghasilkan `CStringSpan` berakhiran nol. Untuk membaca *string* C ke Mojo, pilih `String(from_utf8=...)` (validasi ketat), `String(from_utf8_lossy=...)` (ganti *byte* tak valid dengan `U+FFFD`), atau `String(unsafe_from_utf8=...)` (tanpa pemeriksaan).

---

## Examples

Berikut adalah 3 contoh deklarasi yang tersedia pada halaman sumber dokumentasi (bagian lanjutan untuk *function pointers* terpotong pada sumber):

### 1. Memilih Nilai Konstanta Lintas Platform dengan `platform_map()`
```mojo
from std.ffi import c_int
from std.sys.info import platform_map

comptime CLOCK_MONOTONIC = c_int(
    platform_map["CLOCK_MONOTONIC", linux=1, macos=6]()
)
```

### 2. Deklarasi Opaque Handle (`FILE*`)
```mojo
from std.memory import MutOpaquePointer

comptime FILE = Optional[MutOpaquePointer[MutUnsafeUntrackedOrigin]]
```

### 3. Merepresentasikan Struct C di Mojo (`div_t`)
```mojo
from std.ffi import c_int

@fieldwise_init
struct DivT(RegisterPassable):  # div_t milik C
    var quot: c_int
    var rem: c_int
```

---

## Security and Privacy

- **Aturan Keamanan Pointer:** Kedua sisi hanya boleh membaca/menulis dalam batas memori yang diberikan, menjaga *pointer* tetap valid selama masa pakai, membebaskan memori memakai *allocator* asalnya, dan hanya meneruskan atau mengembalikan *null* pada deklarasi `Optional`. Menggunakan *pointer* biasa saat C mengembalikan *null* merupakan *undefined behavior*.
- **Validasi UTF-8 untuk Input Eksternal:** Selalu gunakan `String(from_utf8=bytes)` ketika memproses teks dari luar program (seperti isi file, variabel *environment*, atau data jaringan) agar terhindar dari kesalahan *parsing* atau *byte* tidak valid.
- **Manajemen Buffer String:** Panggil `as_c_string_span()` tepat sebelum tiap pemanggilan dan gunakan satu *span* pada satu waktu, karena perubahan *string* atau pemanggilan ulang `as_c_string_span()` dapat memindahkan *buffer* dan membatalkan *span* sebelumnya.

---

## Technical Summary

- Ukuran tipe *integer* C bergantung pada ABI platform; penggunaan alias dari `std.ffi` memastikan lebar *bit* selalu cocok secara otomatis saat *build*.
- *Trait* `RegisterPassable` diwajibkan oleh helper `external_call()` dan `OwnedDLHandle.get_function()` untuk tipe kembalian, bukan oleh C ABI itu sendiri.
- Panjang *string* C harus dihitung memakai `strlen()` milik C, bukan `byte_length()` milik Mojo.

---

## Specifications

- **Alignment & Layout:** Mojo tidak mendukung *bitfield* maupun *packed layout*; untuk *alignment* khusus seperti `_Alignas(16)`, gunakan dekorator `@align`.
- **Konstanta & Enum:** Konstanta platform dideklarasikan sebagai `comptime` bertipe C, sedangkan *enum* umumnya dikirim sebagai `c_int` kecuali ditentukan lain oleh *header*.
- **Kegagalan Build:** `platform_map()` akan menggagalkan proses *build* apabila nilai untuk platform target belum didefinisikan.

---

## Compatibility

- **Lintas Platform (Linux & macOS):** Alias tipe `std.ffi` dan `platform_map()` dirancang untuk menangani perbedaan ukuran tipe (seperti `char`, `long`, `long double`) serta perbedaan nilai konstanta (seperti `CLOCK_MONOTONIC`) antara macOS dan Linux.
- **Interoperabilitas Fungsi C & Mojo:** Mendukung pertukaran data dua arah, baik saat Mojo memanggil pustaka C (*Mojo calls C*) maupun saat kode eksternal memanggil fungsi Mojo yang di-*export* dengan `abi(.c)` (*C calls Mojo*).

---

## References

https://mojolang.org/docs/manual/interop/data-types/
