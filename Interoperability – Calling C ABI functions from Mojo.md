# Memanggil Fungsi C ABI dari Mojo (Calling C ABI Functions from Mojo)

## General

Mojo dapat memanggil fungsi yang diekspos melalui *C Application Binary Interface* (ABI), baik dari *C standard library* (`libc`), *math library* (`libm`), *crate* Rust dengan antarmuka C ABI, maupun SDK dari vendor. Pada pemanggilan fungsi bawaan seperti `libc` dan `libm`, tidak diperlukan konfigurasi tambahan. Untuk pustaka eksternal milik sendiri, Anda dapat memilih untuk me-*link*-nya saat proses *build* atau memuatnya secara dinamis ketika program berjalan. Untuk berinteraksi dengan Python, gunakan paket `std.python`.

### Ketersediaan Library dan Pencarian Simbol
Saat program dijalankan, sistem operasi membentuk sebuah proses dan memuat kode beserta *shared library* terkait (meliputi *Mojo runtime libraries*, `libc`, `libm`, dan pustaka lain yang di-*link*). Pustaka tersebut mengekspos simbol berupa nama fungsi dan variabel global. Agar pemanggilan berhasil, Mojo membutuhkan pustaka sekaligus simbol fungsinya tersedia terlebih dahulu melalui dua pendekatan:
- **Menyediakan *library*:** Memakai pustaka yang sudah ada dalam proses, melakukan *linking* saat *build*, atau memuatnya secara dinamis saat *run time*.
- **Menemukan fungsi:** Memanggil simbol yang sudah diketahui lewat `external_call[]()`, atau mencari simbol berdasarkan nama lewat `OwnedDLHandle.get_function[]()`.

### API Pencarian Fungsi
- `external_call[]()`: Memanggil fungsi berdasarkan nama simbol dan tipe kembalian dari pustaka yang sudah tersedia di proses (tidak memuat *library* baru).
- `OwnedDLHandle`: Memuat *library* saat *run time* jika diberi nama atau *path*. Apabila dipanggil tanpa *path*, ia membuka *handle* ke pustaka yang sudah ada di dalam proses.
- `get_function[]()`: Mencari fungsi lewat *handle* dan mengembalikan *callable*. Pastikan *handle* tetap hidup dan tidak di-*assign* ulang selama *callable* masih digunakan agar *library* tidak tertutup.

### Memilih Path Library dan Menangani Simbol Hilang
Untuk memuat *library* saat *run time*, gunakan `platform_map()` guna menentukan nama file yang sesuai tiap platform (misalnya `.so` di Linux dan `.dylib` di macOS). *Path* yang memuat garis miring (seperti `./libcustom.so`) bersifat relatif terhadap *working directory*, bukan direktori *executable*. Di Linux, selalu gunakan nama berversi (seperti `libm.so.6`) agar tidak tertukar dengan *linker script* tanpa versi. Sebelum mengambil simbol opsional, Anda dapat memverifikasinya memakai `check_symbol()`.

---

## Attributes

Tabel berikut merangkum perbandingan pendekatan pemanggilan fungsi C ABI di Mojo:

| Aspek | Global Libraries | Build-Time Libraries | File-Based Libraries | Runtime Symbol Lookup | Compile-Time Calls |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pemanggilan** | `external_call[]()` | `external_call[]()` | `OwnedDLHandle(path)`, `get_function[]()` | `OwnedDLHandle()`, `get_function[]()` | `external_call[]()` dalam `comptime` |
| **Pengaturan** | Tidak ada | Opsi `-Xlinker` | *Path* / nama *library* di kode | Opsi `-Xlinker` | Opsi `--interpreter-libs` |
| **Library hilang** | Tidak berlaku | *Build* gagal / gagal jalan | *Error* dapat ditangkap | `mojo build` gagal / *error* saat pencarian | *Build* gagal |
| **Fungsi hilang** | Umumnya *build* / `mojo run` gagal | Umumnya *build* / `mojo run` gagal | *Error* dapat ditangkap | *Error* dapat ditangkap | *Build* gagal |
| **Nama fungsi** | Tetap saat *build* | Tetap saat *build* | Dinamis saat *run time* | Dinamis saat *run time* | Tetap saat *build* |
| **Pilihan library** | Tetap oleh platform | Tetap saat *build* | Dinamis (platform/konfigurasi) | Tetap saat *build* | Tetap saat *build* |
| **Fungsi variadic** | Didukung | Didukung | Tidak didukung | Tidak didukung | Maks. 6 argumen integer/pointer |

**Poin Pelengkap:**
- **Membangun Library Contoh:** Untuk macOS gunakan `cc -dynamiclib custom.c -o libcustom.dylib -install_name @rpath/libcustom.dylib`, dan untuk Linux gunakan `cc -shared -fPIC custom.c -o libcustom.so`.
- **Opsi Linker (`-Xlinker`):** Teruskan setiap *flag* linker secara terpisah (seperti `-L.`, `-lcustom`, dan `-rpath` dengan `@loader_path` di macOS atau `'$ORIGIN'` di Linux). Di Linux, tambahkan `-Xlinker --no-as-needed` sebelum `-Xlinker -lcustom` bila tidak ada kode yang mereferensikan *library* secara langsung.

---

## Examples

Berikut adalah 5 contoh potongan kode penerapan pemanggilan fungsi C ABI dari Mojo:

### 1. Memanggil Fungsi Bawaan `libc` (`abs`)
```mojo
from std.ffi import external_call, c_int

def main():
    # abs adalah bagian dari C standard library (libc):
    # int abs(int n);
    var n = external_call["abs", c_int](c_int(-65))
    print(t"Absolute value is 65: {n == 65}")  # True
```

### 2. Memuat dan Memanggil Library Dinamis dengan `check_symbol()`
```mojo
from std.ffi import OwnedDLHandle, c_int
from std.sys.info import platform_map

comptime LIBCUSTOM = platform_map[
    "libcustom", linux="./libcustom.so", macos="./libcustom.dylib"
]()

def main():
    try:
        var handle = OwnedDLHandle(LIBCUSTOM)
        if not handle.check_symbol("custom_abs"): return

        var custom_abs = handle.get_function[c_int]("custom_abs")
        var n = custom_abs(c_int(-65))
        print(t"custom_abs returned 65: {n == 65}")  # True
    except:
        print("Failed to load library or missing function")
        return
```

### 3. Mencari Simbol pada Library yang Sudah Di-link di Proses
```mojo
from std.ffi import OwnedDLHandle, c_int

def main():
    try:
        # Tanpa path: membuka handle ke library yang sudah ada di proses
        var process = OwnedDLHandle()
        var custom_abs = process.get_function[c_int]("custom_abs")
        var n = custom_abs(c_int(-65))
        print(t"custom_abs returned 65: {n == 65}")  # True
    except:
        print("Failed to find symbol 'custom_abs'")
        return
```

### 4. Memanggil Fungsi C Variadic (`snprintf`)
```mojo
from std.ffi import external_call, c_char, c_int, c_size_t, CStringSpan

def main() raises:
    # Tiga argumen tetap, sehingga num_fixed_args=3
    var buf = Array[c_char, 64](fill=0)
    var written = external_call["snprintf", c_int, num_fixed_args=3](
        buf.unsafe_ptr(),
        c_size_t(len(buf)),
        "score: %d/%d".as_c_string_span(),
        c_int(7),
        c_int(10),
    )
    var text = CStringSpan(unsafe_from_ptr=buf.unsafe_ptr())
    print(written, String(from_utf8=text.as_bytes()))
    # 11 score: 7/10
```

### 5. Memanggil Library Saat Compile Time (`comptime`)
```mojo
from std.ffi import external_call

def main():
    # Build dengan: mojo build --interpreter-libs ./libsequences_v1.so fib.mojo
    comptime fib_50 = external_call["fib", Int64](Int64(50))
    print(fib_50)  # 12586269025
```

---

## Security and Privacy

- **Risiko Ketidaksesuaian Signature:** Tidak ada pendekatan pencarian simbol yang memvalidasi *signature* fungsi secara otomatis. Salah memilih nama fungsi yang kebetulan valid atau salah menentukan tipe argumen/kembalian berpotensi memicu perilaku tak terduga.
- **Keselamatan Argumen Variadic:** Tanpa menyertakan `num_fixed_args`, Mojo menganggap seluruh argumen bersifat tetap. Di beberapa ABI seperti Apple ARM64, hal ini bisa menghasilkan nilai yang salah karena perbedaan mekanisme pengiriman argumen *variadic*.
- **Manajemen Handle Library:** Meng-*assign* nilai baru ke variabel `OwnedDLHandle` akan menutup *library* secara langsung meski *callable* dari *handle* tersebut masih dipakai, sehingga harus dijaga agar tetap hidup.

---

## Technical Summary

- Pemanggilan saat *compile time* bersifat eksperimental dan memungkinkan komputasi berat dijalankan sebagai kode terkompilasi lewat `--interpreter-libs`, sehingga hasilnya menjadi konstanta dan *binary* akhir tidak lagi bergantung pada *library* tersebut.
- Pada `mojo build --emit shared-lib` di Linux, *library* tetap dapat dibangun walau memuat simbol hilang; *error* baru muncul ketika di-*link* atau dimuat dengan *immediate binding* (*default* `OwnedDLHandle`), atau saat dipanggil jika menggunakan *lazy binding*.
- Fungsi yang tidak pernah dipanggil oleh program dapat mereferensikan simbol hilang tanpa menggagalkan proses *build*.

---

## Specifications

- **Batasan Compile-Time Calls:** Fungsi yang dipanggil via `--interpreter-libs` maksimal menerima 6 argumen (berupa *pointer* atau bilangan bulat 64-bit) dan mengembalikan bilangan bulat 64-bit atau tanpa nilai kembalian.
- **Isolasi Compile-Time:** Pemanggilan saat *compile time* hanya dapat mengakses *library* yang dimuat melalui `--interpreter-libs`, termasuk untuk fungsi *C standard library*.
- **Caching Build:** Hasil kompilasi *compile-time* di-*cache* berdasarkan nama file dan isi *library*; naikkan nomor versi pada nama file saat dependensi berubah.

---

## Compatibility

- **Platform (macOS & Linux):** Mendukung *shared library* `.dylib` di macOS (`@loader_path`, `@rpath`, membutuhkan Xcode Command Line Tools) dan `.so` di Linux (`$ORIGIN`, membutuhkan kompiler C seperti `gcc`).
- **Ekosistem Non-C:** Kompatibel dengan *library* dari bahasa lain yang mengekspos antarmuka C ABI, seperti *crate* Rust dan SDK vendor.
- **Keterbatasan Variadic:** `OwnedDLHandle` tidak mendukung `num_fixed_args`; gunakan `external_call[]()` untuk fungsi C *variadic*.

---

## References

https://mojolang.org/docs/manual/interop/libraries/
