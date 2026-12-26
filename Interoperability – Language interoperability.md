# Interoperabilitas bahasa (Language interoperability)

Gunakan Mojo tanpa meninggalkan kode Anda saat ini dengan interoperabilitas. Mojo bekerja berdampingan dengan banyak bahasa. Panggil fungsi dan bagikan data sambil tetap memakai *library* serta *tools* yang sudah Anda kenal. Ini memungkinkan Anda memindahkan kode ke Mojo dengan ritme yang sesuai.

Interoperabilitas memiliki tiga tujuan umum:

- **Performa lebih tinggi.** Migrasikan kode yang kritis terhadap performa (*"hot loops"*) ke Mojo tanpa menulis ulang seluruh aplikasi. Anda bisa mempertahankan infrastruktur yang ada sambil memanfaatkan optimasi Mojo.
- **Adopsi lebih luas.** Dengan Mojo, Anda tidak perlu menulis ulang semuanya. Adopsi Mojo secara bertahap dan migrasikan aplikasi bagian demi bagian.
- **Perluasan *library*.** Mojo dapat memanggil bahasa lain. Gunakan *library* yang ditulis dalam bahasa non-Mojo dari Mojo tanpa mengimplementasikan ulang fungsinya.

*C Application Binary Interface* (C ABI) mendukung *interop* lintas banyak bahasa dan platform. Dengan itu, Anda memanggil fungsi dan berbagi data lintas batas bahasa. Interoperabilitas Python di Mojo juga memakainya, karena dibangun di atas C API milik CPython.

**Gambar 1.** Tiga cara menggunakan Mojo bersama bahasa lain *(aplikasi C/C++/Rust/Python memanggil fungsi Mojo yang di-*export* lewat C ABI; kode lama dan modul Mojo baru saling memanggil saat migrasi bertahap; program Mojo memanggil *library* eksternal lewat C ABI).*

## Apa itu C ABI?

Ketika kode yang dikompilasi secara terpisah memanggil sebuah fungsi, kedua sisi harus menyepakati serangkaian aturan:

- Register mana yang menyimpan argumen
- Ke mana nilai kembalian dikirim
- Bagaimana tipe data ditata di memori
- Bagaimana nama fungsi muncul di *binary* akhir

Aturan-aturan ini merupakan bagian dari *application binary interface* (ABI). Kode yang dikompilasi dari bahasa berbeda hanya bisa saling memanggil jika kedua sisi mengikuti konvensi ABI yang kompatibel.

Bahasa pemrograman biasanya memakai protokolnya sendiri. Misalnya, kompiler C++ menggunakan *name mangling* untuk menyandikan informasi fungsi ke dalam *symbol names*. GCC, Clang, dan MSVC memakai skema yang tidak selalu kompatibel satu sama lain. ABI *default* Rust juga tidak dijamin stabil antarversi kompiler. Semua ini tidak bisa menjadi antarmuka universal lintas bahasa.

### Platform

Memakai C ABI spesifik *platform*—alih-alih ABI spesifik bahasa—menjadi pilihan umum karena beberapa alasan:

- **Didukung sistem operasi.** *Library* sistem mengekspos antarmuka C, membuat C ABI didukung secara luas di berbagai platform.
- **Stabil.** Mengubah C ABI sebuah platform dapat merusak program dan *library* terkompilasi yang sudah ada, sehingga platform jarang mengubahnya.
- **Hampir semua bahasa mendukungnya.** C++ dan Rust menyediakan `extern "C"`, interpreter standar Python mengekspos C API, dan Mojo menyediakan efek `abi(.c)` serta dekorator `@export`.

Tidak ada satu C ABI universal tunggal. Tiap platform mendefinisikan konvensinya sendiri. Misalnya, x86-64 Linux umumnya mengikuti System V AMD64 ABI, sementara platform ARM 64-bit mengikuti varian standar AAPCS64, termasuk konvensi spesifik platform Apple. Interoperabilitas bekerja karena kompiler yang menargetkan platform sama mengikuti aturan yang kompatibel. Kompiler menangani sebagian besar perbedaan platform, tetapi beberapa tetap memengaruhi kode Anda. Misalnya, ukuran tipe `long` di C bergantung pada target platform. Modul `std.ffi` di Mojo menyediakan alias seperti `c_long` yang menyesuaikan tipe C pada platform target, sehingga Anda tidak perlu menangani perbedaan tersebut secara manual.

### Representasi data

C ABI mendukung sejumlah kecil representasi data: angka, *pointer*, *pointer* fungsi, dan *struct* dengan *layout* yang kompatibel dengan C. C ABI tidak mendefinisikan kepemilikan, *lifetime*, atau penanganan *error*, sehingga kedua sisi harus menyepakati siapa yang membebaskan memori, berapa lama *pointer* tetap valid, dan bagaimana kegagalan dilaporkan. Untuk daftar lengkap alias tipe `std.ffi`, lihat **C-compatible data types**.

## Contoh: Memanggil Mojo dari C

Contoh ini membangun *library* Mojo dan memanggil salah satu fungsinya dari C, tanpa lapisan *wrapper* atau *binding*. Ini mendemonstrasikan kasus penggunaan umum: menulis kode kritis performa di Mojo dan memanggilnya dari aplikasi yang sudah ada dalam C, C++, Rust, atau Python.

Tiga bagian membuat ini bekerja:

- `@export("add")` me-*export* fungsi dengan nama simbol C `add`.
- `abi(.c)` memakai konvensi pemanggilan C pada platform.
- `c_long` menyesuaikan tipe `long` milik C pada target platform.

Fungsinya menjumlahkan dua angka, menjaga fokus pada pemanggilan Mojo dari bahasa lain:

`mylib.mojo`

```mojo
from std.ffi import c_long  # 64-bit di macOS dan Linux

@export("add")
def add(x: c_long, y: c_long) abi(.c) -> c_long:
    return x + y
```

Program C dapat memanggil fungsi `add()` Mojo yang di-*export*:

`main.c`

```c
#include <stdio.h>
extern long add(long a, long b);
int main(void) {
    printf("sum = %ld\n", add(5, 103)); /* 108 */
    return 0;
}
```

*Build* dan jalankan di Linux:

```bash
mojo build mylib.mojo --emit shared-lib -o libmylib.so
cc main.c -o main -L. -lmylib -Wl,-rpath,'$ORIGIN'
./main
```

Di macOS:

```bash
mojo build mylib.mojo --emit shared-lib -o libmylib.dylib
install_name_tool -id @rpath/libmylib.dylib libmylib.dylib
cc main.c -o main -L. -lmylib -Wl,-rpath,@loader_path
./main
```

Keduanya mencetak:

```text
sum = 108
```

C memanggil fungsi Mojo sama seperti fungsi C lainnya. Kode pemanggil tidak perlu tahu bahwa fungsi tersebut ditulis di Mojo. Bahasa lain yang mendukung C ABI—termasuk C++, Rust, dan Python lewat `ctypes`—dapat memanggil *library* yang sama.
