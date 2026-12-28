# Interoperabilitas Bahasa (Language Interoperability)

## General

Interoperabilitas memungkinkan Anda memanfaatkan Mojo tanpa harus meninggalkan basis kode yang sudah ada. Mojo dirancang untuk bekerja berdampingan dengan berbagai bahasa pemrograman lain—memanggil fungsi serta bertukar data sambil tetap memakai pustaka (*library*) dan perangkat (*tools*) yang sudah familiar. Pendekatan ini membuat transisi ke Mojo dapat dilakukan secara bertahap sesuai kebutuhan.

Terdapat tiga tujuan utama dari interoperabilitas:
- **Meningkatkan performa:** Memindahkan bagian kode yang paling kritis terhadap kecepatan (*"hot loops"*) ke Mojo tanpa menulis ulang seluruh aplikasi. Infrastruktur lama tetap dipertahankan sembari menikmati optimasi Mojo.
- **Memperluas adopsi:** Mengadopsi Mojo secara bertahap bagian demi bagian alih-alih melakukan penulisan ulang total.
- **Memperluas ekosistem *library*:** Memanggil pustaka yang sudah ditulis dalam bahasa non-Mojo langsung dari Mojo tanpa perlu mengimplementasikannya ulang.

*C Application Binary Interface* (C ABI) menjadi fondasi interoperabilitas lintas bahasa dan platform ini, termasuk interoperabilitas Python di Mojo yang dibangun di atas C API milik CPython.

### Mengenal C ABI
Ketika kode yang dikompilasi secara terpisah saling memanggil fungsi, keduanya harus menyepakati aturan yang sama—dikenal sebagai *application binary interface* (ABI)—yang meliputi register penyimpan argumen, lokasi nilai kembalian, tata letak tipe data di memori, hingga bagaimana nama fungsi muncul di *binary* akhir.

Bahasa pemrograman umumnya memiliki ABI internal tersendiri. Sebagai contoh, C++ memakai *name mangling* (dengan skema berbeda antara GCC, Clang, dan MSVC), sementara ABI *default* Rust tidak dijamin stabil antarversi kompiler. Hal tersebut membuat ABI spesifik bahasa tidak cocok dijadikan antarmuka universal lintas bahasa.

### Mengapa Memilih C ABI Spesifik Platform?
- **Didukung sistem operasi:** Pustaka sistem mengekspos antarmuka C sehingga dukungan C ABI sangat luas di berbagai platform.
- **Stabil:** Mengubah C ABI platform dapat merusak program dan *library* yang sudah terkompilasi, sehingga jarang sekali diubah.
- **Dukungan lintas bahasa:** C++ dan Rust memiliki `extern "C"`, CPython mengekspos C API, sedangkan Mojo menyediakan efek `abi(.c)` beserta dekorator `@export`.

Perlu dicatat bahwa tidak ada satu C ABI tunggal yang berlaku universal; setiap platform mempunyai konvensinya sendiri (misalnya System V AMD64 ABI pada Linux x86-64 dan varian AAPCS64 pada platform ARM 64-bit). Agar perbedaan ukuran tipe seperti `long` di C tidak perlu ditangani manual, modul `std.ffi` di Mojo menyediakan alias seperti `c_long` yang otomatis menyesuaikan platform target.

---

## Attributes

Berikut adalah elemen-elemen utama dan aturan pendukung yang membuat interoperabilitas Mojo melalui C ABI berjalan:

| Komponen / Atribut | Peran / Deskripsi | Catatan |
| :--- | :--- | :--- |
| **`@export("nama")`** | Mengekspos fungsi Mojo ke luar menggunakan nama simbol C yang ditentukan (contoh: `"add"`). | Memungkinkan kode eksternal memanggil fungsi tanpa *wrapper*. |
| **`abi(.c)`** | Mengatur fungsi Mojo agar memakai konvensi pemanggilan C pada platform target. | Wajib digunakan saat berinteroperasi lewat C ABI. |
| **`std.ffi` (mis. `c_long`)** | Menyediakan alias tipe yang otomatis menyesuaikan ukuran tipe C di platform target. | Menghindari ketidaksesuaian ukuran tipe antar-OS/arsitektur. |
| **Representasi Data C ABI** | Hanya mencakup angka, *pointer*, *pointer* fungsi, dan *struct* ber-*layout* kompatibel C. | Detail lengkap tersedia di halaman **C-compatible data types**. |

---

## Examples

Berikut adalah contoh lengkap membangun *shared library* di Mojo dan memanggilnya langsung dari program C tanpa lapisan *wrapper*:

### 1. Kode Library Mojo (`mylib.mojo`)
```mojo
from std.ffi import c_long  # 64-bit di macOS dan Linux

@export("add")
def add(x: c_long, y: c_long) abi(.c) -> c_long:
    return x + y
```

### 2. Kode Pemanggil di C (`main.c`)
```c
#include <stdio.h>
extern long add(long a, long b);
int main(void) {
    printf("sum = %ld\n", add(5, 103)); /* 108 */
    return 0;
}
```

### 3. Build dan Jalankan di Linux
```bash
mojo build mylib.mojo --emit shared-lib -o libmylib.so
cc main.c -o main -L. -lmylib -Wl,-rpath,'$ORIGIN'
./main
# Output: sum = 108
```

### 4. Build dan Jalankan di macOS
```bash
mojo build mylib.mojo --emit shared-lib -o libmylib.dylib
install_name_tool -id @rpath/libmylib.dylib libmylib.dylib
cc main.c -o main -L. -lmylib -Wl,-rpath,@loader_path
./main
# Output: sum = 108
```

---

## Security and Privacy

- **Tanggung Jawab Kepemilikan dan Lifetime:** Karena C ABI tidak mendefinisikan aturan kepemilikan memori (*ownership*), masa hidup (*lifetime*), maupun penanganan *error*, kedua sisi bahasa wajib menyepakati secara tegas siapa yang membebaskan memori, berapa lama *pointer* tetap valid, serta bagaimana kegagalan dilaporkan agar tidak memicu *undefined behavior* atau kebocoran memori.

---

## Technical Summary

- Pemanggilan lintas bahasa bekerja karena kompiler yang menargetkan platform yang sama mengikuti aturan ABI yang selaras.
- Kode C pemanggil tidak memerlukan informasi bahwa *library* tersebut ditulis di Mojo; bagi pemanggil, fungsi tersebut tampak dan berperilaku identik seperti fungsi C standar lainnya.

---

## Specifications

- **Konvensi Platform:** System V AMD64 ABI untuk Linux x86-64 dan varian standar AAPCS64 (termasuk konvensi spesifik Apple) untuk platform ARM 64-bit.
- **Tipe Data yang Didukung:** Terbatas pada angka, *pointer*, *pointer* fungsi, dan *struct* dengan *layout* yang kompatibel dengan C.
- **Output Kompilasi:** Menggunakan opsi `--emit shared-lib` pada perintah `mojo build` untuk menghasilkan *shared library* (`.so` di Linux atau `.dylib` di macOS).

---

## Compatibility

- **Bahasa Pemrograman:** Kompatibel dengan bahasa apa pun yang mendukung C ABI, termasuk C, C++ (`extern "C"`), Rust (`extern "C"`), serta Python (melalui `ctypes` atau C API CPython).
- **Platform:** Mendukung Linux dan macOS (dengan penyesuaian *linker flag* `-rpath` menggunakan `'$ORIGIN'` di Linux dan `@loader_path` / `install_name_tool` di macOS).

---

## References

https://mojolang.org/docs/manual/interop/interoperability/
