# Memanggil fungsi C ABI dari Mojo (Calling C ABI functions from Mojo)

Mojo memanggil fungsi yang di-*export* melalui *C Application Binary Interface* (ABI). Fungsi-fungsi ini bisa berasal dari *C standard library*, *math library* (`libm`), *crate* Rust dengan antarmuka C ABI, atau SDK vendor. Contoh pertama tidak memerlukan pengaturan apa pun. Contoh berikutnya menunjukkan cara me-*link* *library* Anda sendiri atau memuatnya saat program berjalan.

Untuk interoperabilitas Python, gunakan paket `std.python` milik Mojo. Lihat **Calling Python from Mojo**.

## Memanggil fungsi yang sudah tersedia di Mojo

Saat *run time*, setiap program Mojo memiliki akses ke *C standard library* (`libc`) dan *math library* (`libm`). Panggil fungsinya dengan `external_call[]()`. Berikan nama simbol C, tipe kembalian, dan argumen memakai tipe dari `std.ffi`:

```mojo
from std.ffi import external_call, c_int

def main():
    # abs adalah bagian dari C standard library (libc):
    # int abs(int n);
    # [name, return type](arguments)
    var n = external_call["abs", c_int](c_int(-65))
    print(t"Absolute value is 65: {n == 65}")  # True
```

`external_call[]()` menyelesaikan nama fungsi dari *library* yang tersedia bagi proses. Fungsi ini tidak memuat *library*. Aturan-aturan ini menjelaskan pemanggilan saat *run time*. Untuk pemanggilan saat *compile time*, lihat **Memanggil library saat compile time**.

## Bagaimana library dan fungsi menjadi tersedia

Saat Anda menjalankan program, sistem operasi membuat proses lalu memuat kodenya beserta *shared library* yang di-*link*. Sebuah proses Mojo mencakup kodenya sendiri, *Mojo runtime libraries*, `libc`, `libm`, dan *library* lain yang di-*link* ke program. *Library* lain yang dimuat otomatis bervariasi tergantung platform dan versi Mojo.

*Library* me-*export* simbol, yaitu nama fungsi dan variabel global. Mojo membutuhkan baik *library* maupun simbol fungsinya tersedia sebelum melakukan pemanggilan.

Anda memiliki dua pilihan:

- **Membuat *library* tersedia.** Gunakan yang sudah ada di dalam proses, *link* saat melakukan *build*, atau muat saat *run time*.
- **Menemukan fungsi.** Panggil simbol yang diketahui dengan `external_call[]()`, atau cari berdasarkan nama dengan `OwnedDLHandle.get_function[]()`.

*Library* yang di-*link* sudah tersedia saat program dimulai. *Library* yang dimuat secara dinamis bergabung ke proses ketika program membukanya. *Library* yang dimuat saat *run time* tidak perlu di-*link* saat *build*.

**Gambar 1.** *Library* yang di-*link* bergabung ke proses saat peluncuran. *Library* yang dimuat bergabung saat kode Anda membukanya.

## API pencarian fungsi

- `external_call[]()` memanggil fungsi berdasarkan nama simbol dan tipe kembalian yang ditentukan. API ini memakai *library* yang sudah tersedia bagi proses.
- `OwnedDLHandle` memuat *library* saat *run time* jika diberi nama atau *path* *library*. Jika dipanggil tanpa *path*, ia membuka *handle* ke *library* yang sudah ada di dalam proses.
- `get_function[]()` mencari fungsi melalui *handle* dan mengembalikan *callable*. Pastikan *handle* tetap hidup dan tidak berubah selama Anda memakai fungsi darinya. Meng-*assign* nilai baru ke *handle* akan menutup *library*-nya, bahkan saat *callable* darinya sedang dipakai.

## Membangun library untuk contoh

Contoh-contoh berikutnya memanggil `custom_abs()` dari *library* C satu fungsi. Buat `custom.c` di direktori tempat Anda akan mem-*build* dan menjalankan program Mojo:

`custom.c`

```c
// int custom_abs(int x);
int custom_abs(int x) {
    return x < 0 ? -x : x;  // Seperti abs(), ini overflow untuk INT_MIN
}
```

*Build* menjadi *shared library* di direktori yang sama:

```bash
# macOS (membutuhkan Xcode Command Line Tools)
cc -dynamiclib custom.c -o libcustom.dylib \
  -install_name @rpath/libcustom.dylib

# Linux (membutuhkan kompiler C, seperti gcc)
cc -shared -fPIC custom.c -o libcustom.so
```

Di macOS, `-install_name @rpath/libcustom.dylib` memungkinkan program yang di-*link* menemukan *library* melalui *run-time search path* yang dikonfigurasi.

## Memanggil library yang di-link saat build time

Panggil fungsi yang di-*link* dengan `external_call[]()`, sama seperti saat memanggil `abs()`:

`main.mojo`

```mojo
from std.ffi import external_call, c_int

def main():
    # int custom_abs(int x);
    var n = external_call["custom_abs", c_int](c_int(-65))
    print(t"custom_abs returned 65: {n == 65}")  # True
```

*Link* *library* kustom tersebut dengan `mojo build`. Teruskan setiap opsi *linker* menggunakan *flag* `-Xlinker` miliknya sendiri:

```bash
# Link libcustom.dylib dari direktori saat ini (macOS)
mojo build main.mojo -o main \
  -Xlinker -L. -Xlinker -lcustom \
  -Xlinker -rpath -Xlinker @loader_path

# Link libcustom.so dari direktori saat ini (Linux)
mojo build main.mojo -o main \
  -Xlinker -L. -Xlinker -lcustom \
  -Xlinker -rpath -Xlinker '$ORIGIN'
```

Di sini, `-L.` mencari di direktori saat ini ketika melakukan *linking*, `-lcustom` memilih *library* kustom, dan `-rpath` mencatat lokasi pencariannya saat program dimulai. `@loader_path` di macOS dan `$ORIGIN` di Linux merujuk pada direktori yang berisi *executable*. `mojo run` juga menerima opsi `-Xlinker` sebelum nama file sumber.

*Library* harus tersedia saat program dimulai. *Library* yang hilang menggagalkan *build* atau peluncuran. Di bawah `mojo run`, *library* yang hilang memunculkan peringatan, lalu pemanggilan melalui `external_call[]()` gagal sebelum program dimulai. Simbol yang hilang pada `external_call[]()` biasanya menghentikan *build* atau `mojo run`. Lihat **Menangani fungsi yang hilang** untuk pengecualiannya.

## Memuat library saat program berjalan

Gunakan `OwnedDLHandle(path)` untuk memuat *library*, lalu `get_function[]()` untuk mengambil *callable*. Tidak seperti *library* yang di-*link*, file yang hilang akan memicu *error* yang bisa ditangkap kode Anda, begitu juga simbol yang hilang di `get_function[]()`.

### Memilih path library

Nama file *library* berbeda antarplatform. Gunakan `platform_map()` untuk memilih nama file yang sesuai pada *compile time*. Jika target tidak memiliki entri yang cocok, penggunaan nilai tersebut gagal dikompilasi.

*Path* yang mengandung garis miring, seperti `./libcustom.so`, membuka file tersebut. *Path* relatif dimulai dari *working directory*, bukan direktori *executable*. Dengan nama polos, seperti `libm.so.6`, *system loader* mencari di *library path* miliknya, termasuk *environment path* yang dikonfigurasi. Perilaku pencarian berbeda antara Linux dan macOS.

Di Linux, gunakan nama berversi seperti `libm.so.6` saat memuat *library* sistem berdasarkan nama. Nama tanpa versi seperti `libm.so` berasal dari paket pengembangan untuk *linker*, dan bisa berupa *linker script* yang tidak dapat dibuka oleh *loader*.

### Memuat dan memanggil library kustom

```mojo
from std.ffi import OwnedDLHandle, c_int
from std.sys.info import platform_map

# Gunakan path penuh atau relatif (terhadap working directory) untuk
# setiap file library
comptime LIBCUSTOM = platform_map[
    "libcustom", linux="./libcustom.so", macos="./libcustom.dylib"
]()

def main():
    try:
        var lib = OwnedDLHandle(LIBCUSTOM)  # mengembalikan handle library
        var custom_abs = lib.get_function[c_int]("custom_abs")
        var n = custom_abs(c_int(-65))
        print(t"custom_abs returned 65: {n == 65}")  # True
    except:
        print("Failed to load library or missing function")
        return
```

Anda dapat menguji apakah suatu simbol ada dengan `check_symbol()` sebelum mengambilnya:

```mojo
if handle.check_symbol("custom_abs"):
    var func = handle.get_function[c_int]("custom_abs")
    # gunakan fungsi tersebut
```

Berikut contoh dengan *early return*:

```mojo
from std.ffi import OwnedDLHandle, c_int
from std.sys.info import platform_map

comptime LIBCUSTOM = platform_map[
    "libcustom", linux="./libcustom.so", macos="./libcustom.dylib"
]()

def main():
    try:
        var handle = OwnedDLHandle(LIBCUSTOM)  # mengembalikan handle library
        if not handle.check_symbol("custom_abs"): return  # early return

        var custom_abs = handle.get_function[c_int]("custom_abs")
        var n = custom_abs(c_int(-65))
        print(t"custom_abs returned 65: {n == 65}")  # True

    except:
        print("Failed to load library or missing function")
        return
```

## Mencari fungsi di library yang sudah di-link

Terkadang sebuah *library* harus ada saat *startup*, tetapi program memilih fungsi mana yang dipanggil saat berjalan. Konstruksikan `OwnedDLHandle()` tanpa *path* untuk membuka *handle* ke *library* yang sudah ada di proses. Lalu gunakan `get_function[]()` untuk menyelesaikan nama fungsi saat *run time*.

*Build* dengan *flag linker* yang sama seperti sebelumnya. Di Linux, tambahkan `-Xlinker --no-as-needed` sebelum `-Xlinker -lcustom` jika tidak ada kode yang mereferensikan *library* tersebut secara langsung; jika tidak, *linker* dapat mengabaikannya.

```mojo
from std.ffi import OwnedDLHandle, c_int

def main():
    try:
        # Tanpa path: handle ke library yang sudah ada di proses
        var process = OwnedDLHandle()  # Buka handle ke library proses
        var custom_abs = process.get_function[c_int]("custom_abs")  # Ambil berdasarkan nama
        var n = custom_abs(c_int(-65))  # Panggil
        print(t"custom_abs returned 65: {n == 65}")  # True
    except:
        print("Failed to find symbol 'custom_abs'")
        return
```

Fungsi yang hilang akan memicu *error*, meskipun *library*-nya di-*link* saat *build time*. Ini berguna untuk fungsi opsional atau nama yang dipilih saat *run time*. *Library*-nya sendiri tetap harus tersedia saat peluncuran.

## Memanggil fungsi C variadic

Fungsi *variadic* menerima jumlah argumen yang bervariasi, seperti `printf()` atau `snprintf()`. Dengan `external_call[]()`, atur `num_fixed_args` ke jumlah argumen yang dideklarasikan sebelum argumen *variadic*:

```mojo
from std.ffi import external_call, c_char, c_int, c_size_t, CStringSpan

def main() raises:
    # int snprintf(char *buf, size_t size, const char *fmt, ...);
    # Tiga argumen tetap, jadi num_fixed_args=3.
    var buf = Array[c_char, 64](fill=0)
    var written = external_call["snprintf", c_int, num_fixed_args=3](
        buf.unsafe_ptr(),
        c_size_t(len(buf)),
        "score: %d/%d".as_c_string_span(), # argumen tetap ketiga
        c_int(7),                          # argumen variadic pertama
        c_int(10),                         # argumen variadic kedua
    )
    var text = CStringSpan(unsafe_from_ptr=buf.unsafe_ptr())
    print(written, String(from_utf8=text.as_bytes()))
    # 11 score: 7/10
```

> **Perlu diketahui**
>
> Tanpa `num_fixed_args`, Mojo memperlakukan semua argumen sebagai argumen tetap. Beberapa ABI, termasuk ABI arm64 Apple, meneruskan argumen *variadic* dengan cara berbeda. Pemanggilan yang berjalan di Linux bisa mengembalikan hasil yang salah di macOS.
>
> Fungsi yang diambil melalui `OwnedDLHandle` tidak mendukung `num_fixed_args`. Gunakan `external_call[]()` untuk fungsi C *variadic*.

## Memanggil library saat compile time

Kode *compile-time* dapat memanggil fungsi di *shared library* yang sudah di-*build* sebelumnya dengan `external_call[]()`, sehingga komputasi *compile-time* yang mahal berjalan sebagai kode terkompilasi alih-alih di interpreter *compile-time*. Fitur ini bersifat eksperimental.

*Build* *library* seperti biasa, dengan versi pada nama filenya:

```c
#include <stdint.h>

int64_t fib(int64_t n) {
    int64_t a = 0, b = 1;
    for (int64_t i = 0; i < n; i++) {
        int64_t next = a + b;
        a = b;
        b = next;
    }
    return a;
}
```

```bash
cc -shared -fPIC -o libsequences_v1.so sequences.c     # Linux
cc -shared -fPIC -o libsequences_v1.dylib sequences.c  # macOS
```

Panggil fungsi di dalam ekspresi `comptime`:

```mojo
from std.ffi import external_call

def main():
    comptime fib_50 = external_call["fib", Int64](Int64(50))
    print(fib_50)  # 12586269025
```

Muat *library* dengan opsi `--interpreter-libs`. Ulangi opsi tersebut untuk memuat beberapa *library*:

```bash
mojo build --interpreter-libs ./libsequences_v1.so fib.mojo
```

Hasilnya menjadi konstanta di dalam program, sehingga program hasil *build* tidak membutuhkan *library* tersebut. Aturan berikut berlaku:

- Fungsi *library* hanya boleh menerima paling banyak enam argumen, masing-masing berupa *pointer* atau bilangan bulat 64-bit, dan mengembalikan bilangan bulat 64-bit atau tidak mengembalikan apa pun.
- Pemanggilan *compile-time* hanya menjangkau *library* yang Anda muat dengan `--interpreter-libs`, bahkan untuk fungsi *C standard library*.
- *Library* atau fungsi yang hilang menggagalkan *build*.
- Hasil kompilasi di-*cache* berdasarkan nama file dan isi masing-masing *library*. Cantumkan versi pada nama *library*, dan naikkan versinya saat dependensi *library* berubah.

## Memilih pendekatan

Opsi-opsi ini berbeda dalam hal kapan *library* menjadi tersedia dan kapan Mojo menyelesaikan nama fungsinya:

| | Global libraries | Build-time libraries | File-based libraries | Runtime symbol lookup | Compile-time calls |
|---|---|---|---|---|---|
| **Pemanggilan** | `external_call[]()` | `external_call[]()` | `OwnedDLHandle(path)`, `get_function[]()` | `OwnedDLHandle()`, `get_function[]()` | `external_call[]()` dalam ekspresi `comptime` |
| **Pengaturan** | Tidak ada | Opsi `-Xlinker` | *Path* atau nama *library* di kode | Opsi `-Xlinker` | Opsi `--interpreter-libs` |
| **Library hilang** | Tidak berlaku | *Build* gagal, atau program tidak mau jalan | *Error* yang dapat ditangkap kode | `mojo build` gagal, atau program tidak mau jalan; di `mojo run`, pencarian memicu *error* | *Build* gagal |
| **Fungsi hilang** | Biasanya *build* atau `mojo run` gagal | Biasanya *build* atau `mojo run` gagal | *Error* yang dapat ditangkap kode | *Error* yang dapat ditangkap kode | *Build* gagal |
| **Nama fungsi** | Tetap saat *build* | Tetap saat *build* | Dapat dipilih saat program berjalan | Dapat dipilih saat program berjalan | Tetap saat *build* |
| **Pilihan library** | Tetap oleh platform | Tetap saat *build* | Dapat bergantung pada platform, pengaturan, atau yang terpasang | Tetap saat *build* | Tetap saat *build* |
| **Fungsi variadic** | Didukung | Didukung | Tidak didukung | Tidak didukung | Paling banyak enam argumen integer atau pointer |

## Menangani fungsi yang hilang

Simbol yang hilang di `get_function[]()` memicu *error*. Gunakan `check_symbol()` bila keberadaannya opsional. Simbol yang hilang pada `external_call[]()` menghentikan `mojo build` atau `mojo run`, dengan dua pengecualian:

- Mojo hanya memeriksa fungsi yang dipanggil program Anda. Fungsi yang tidak dipanggil siapa pun bisa memakai simbol yang hilang, dan program tetap bisa di-*build* serta dijalankan.
- Di Linux, `mojo build --emit shared-lib` tetap mem-*build* *library* yang memakai simbol yang hilang. Melakukan *link* ke *library* tersebut akan gagal. Memuatnya dengan *immediate binding* (*default* `OwnedDLHandle`) juga gagal. Dengan *lazy binding*, *library* berhasil dimuat, tetapi program berhenti saat memanggil fungsi tersebut.

Tidak ada pendekatan yang melindungi dari pemakaian nama fungsi lain yang kebetulan valid. Menemukan fungsi tidak memeriksa *signature*-nya. Lihat **Check your declarations**.
