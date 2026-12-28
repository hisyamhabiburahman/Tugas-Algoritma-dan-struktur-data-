# Keamanan Interop (Interop Safety)

## General

Meskipun Mojo mampu memvalidasi tipe data, mutabilitas, serta masa hidup (*lifetime*) di dalam kodenya sendiri, Mojo tidak dapat memantau perilaku di dalam fungsi yang ditulis dengan bahasa lain. Pada antarmuka fungsi asing (*foreign function interface* / FFI), Mojo sepenuhnya mempercayai deklarasi antarmuka yang Anda buat. Akibatnya, deklarasi yang keliru tetap bisa lulus kompilasi namun memicu hasil yang salah atau *crash* saat dijalankan.

Kondisi ini menempatkan Anda sebagai pemeriksa tipe utama dengan menjadikan *header* serta dokumentasi API *library* sebagai kontrak resmi. Ada tiga prinsip utama yang wajib dijaga:
- **Selaraskan tipe *library*:** Gunakan alias `std.ffi` agar cocok dengan ABI C di platform target, karena ketidakcocokan tipe dapat menimbulkan nilai keliru tanpa *error* kompilasi.
- **Bebaskan memori dengan *allocator* asalnya:** Panggil *deallocator* milik *library* yang mengalokasikan memori (seperti `free()`), serta pastikan memori Mojo tetap hidup selama masih dipakai kode asing meski pemanggilan fungsi telah selesai.
- **Jangan mengandalkan *exception*:** Kesalahan deklarasi FFI berpotensi menimbulkan *undefined behavior*, termasuk hasil yang tampak seolah benar. Pengujian yang lulus tidak otomatis menjamin keamanan sebuah deklarasi.

### Interoperabilitas Khusus Python
Berbeda dengan panggilan ABI C mentah, objek Python membawa metadata tipe saat *runtime*. Dengan begitu, interoperabilitas Python menyediakan lapisan pemeriksaan tambahan—misalnya *checked downcast* akan melempar *error* saat tipe tidak cocok, dan *exception* Python diteruskan ke Mojo sebagai `Error` yang bisa ditangkap. Meski demikian, konversi nilai dan penggunaan *pointer* ke data yang dikelola Python tetap menuntut kehati-hatian.

### Pemeriksaan yang Dilakukan Mojo
Mojo tetap menjaga operasi dan *lifetime* yang berada dalam jangkauannya. Fitur yang melewati sebagian jaminan keselamatan selalu ditandai awalan `unsafe_`—seperti `unsafe_ptr()`, `unsafe_bitcast()`, `unsafe_offset()`, dan `String(unsafe_from_utf8_ptr=)`—di mana Anda mengambil alih tanggung jawab keamanannya.

Melalui mekanisme *origin*, Mojo mengikat masa hidup *pointer* ke pemiliknya (contohnya `line.as_c_string_span()` terikat ke `line`) dan menjaga *library* tetap terbuka selama *callable* dari `OwnedDLHandle.get_function()` masih dipakai. Namun, *origin* tidak bisa melarang Anda menetapkan ulang variabel `lib` (yang akan menutup *library* lama) maupun mengawasi *pointer* yang disimpan kode asing untuk digunakan nanti.

---

## Attributes

Tabel berikut merangkum pembagian kesalahan FFI yang **dapat ditangkap kompilator/runtime** versus yang **wajib dicegah sendiri oleh pengembang**:

| Kategori Pemeriksaan | Status | API Terkait | Penjelasan |
| :--- | :--- | :--- | :--- |
| **Tanda tangan ABI C bertentangan** | Ditangkap saat *build* | `external_call()` | Mendeklarasikan simbol yang sama (mis. `strchr`) dua kali dengan ABI C yang tidak kompatibel akan gagal di-*build*. Tidak berlaku bagi `get_function()` karena melakukan *cast* saat *runtime*. |
| **Argumen `String` mentah** | Ditangkap saat *build* | `external_call()` | Mengirim `String` Mojo ditolak; gunakan `as_c_string_span()`. `StaticString`/irisan *string* serta `OwnedDLHandle` tidak memeriksa ini. |
| **Tipe kembalian `RegisterPassable`** | Ditangkap saat *build* | `external_call()` | `return_type` wajib memenuhi *trait* `RegisterPassable`. |
| **`raises` pada `abi(.c)`** | Ditangkap saat *build* | `@export` | Fungsi `abi(.c)` dilarang memakai `raises`; kembalikan kegagalan sebagai nilai. `@export` tanpa `abi(.c)` hanya memberi peringatan. |
| **Library/simbol hilang** | Ditangkap saat *runtime* | `OwnedDLHandle`, `get_function[]()` | Melempar *error* yang dapat ditangkap (berbeda dengan `OwnedDLHandle.call[]()` dan `borrow()` yang langsung *abort*). |
| **Kegagalan modul/tipe Python** | Ditangkap saat *runtime* | `Python.import_module()`, `PythonObject(alloc=...)` | Melempar `Error` jika modul tidak ditemukan atau tipe belum didaftarkan dengan `add_type()`. |
| **Lebar & tipe argumen/kembalian** | Tidak tertangkap | `external_call()`, `OwnedDLHandle` | Tipe kembalian yang lebih sempit akan memotong bit (*truncated*), dan salah tipe argumen pada `get_function()` memicu *undefined behavior*. |
| **Variadic tanpa `num_fixed_args`** | Tidak tertangkap | `external_call()` | Tanpa `num_fixed_args`, ABI *variadic* (seperti `open()`/`snprintf()`) salah di Apple arm64. Gunakan `external_call()` karena `OwnedDLHandle` tidak mendukungnya. |
| **Pencampuran *allocator*** | Tidak tertangkap | `unsafe_free()`, `free()` | Membebaskan memori `malloc()` dengan `unsafe_free()` atau memori Mojo dengan `free()` dapat merusak *heap* atau *crash*. |
| **Buffer tanpa terminator nul** | Tidak tertangkap | `Pointer[c_char]`, `CStringSpan` | *Buffer* tanpa nol penutup membuat C membaca melewati batas memori. |
| **Callback & Export tidak valid** | Tidak tertangkap | `@export`, `abi(.c)` | *Callback* harus *thin lambda* ber-`abi(.c)`. Fungsi `@export` harus memakai tipe C, nama pengenal C valid, dan memanggil `initialize_runtime()` jika memakai *worker thread*. |

---

## Examples

Berikut adalah contoh kode pemeriksaan ketersediaan *library* dan simbol opsional yang terdapat pada halaman dokumentasi ini:

### 1. Menangani Library Opsional yang Mungkin Tidak Tersedia (`OwnedDLHandle`)
```mojo
from std.ffi import OwnedDLHandle
from std.sys.info import platform_map

comptime LIBCURL = platform_map[
    "libcurl", linux="libcurl.so.4", macos="libcurl.dylib"
]()

def main():
    try:
        var lib = OwnedDLHandle(LIBCURL)
        # gunakan fitur opsional
    except:
        # fallback
        pass
```

### 2. Menguji Ketersediaan Simbol Khusus Platform dengan `check_symbol()` (`exp10`)
```mojo
from std.ffi import OwnedDLHandle, c_double
from std.sys.info import platform_map

comptime LIBM = platform_map[
    "libm", linux="libm.so.6", macos="libm.dylib"
]()

def main() raises:
    var lib = OwnedDLHandle(LIBM)
    if lib.check_symbol("exp10"):
        var exp10 = lib.get_function[c_double]("exp10")
        print(exp10(c_double(2.0)))  # 100.0 di Linux
    else:
        print("exp10 not found in libm")
```

---

## Security and Privacy

- **Bahaya Memori & Undefined Behavior:** Salah mencocokkan lebar tipe kembalian (seperti menaruh `char*` ke `c_int`), mencampur `unsafe_free()` dengan `free()`, atau memakai *pointer* tanpa terminator nul dapat memicu pemotongan alamat (*truncation*), kerusakan *heap*, *out-of-bounds read*, hingga *crash*.
- **Pengelolaan Umur Pointer dari Library:** Jika fungsi C mengembalikan *pointer* ke dalam *library* miliknya, ikat masa hidupnya ke *handle* dengan `comptime lib_origin = ImmOrigin(origin_of(lib))`. Memakai `ImmStaticOrigin` akan menyebabkan pembacaan memori yang telah dibebaskan begitu *handle* menutup *library*.
- **Keamanan Penetapan Ulang Handle:** Jangan menetapkan ulang variabel `lib` selama *callable* atau *pointer* yang meminjam darinya masih aktif, karena hal itu langsung menutup *library* lama.

---

## Technical Summary

- Baik `external_call()` maupun `OwnedDLHandle` tidak memverifikasi *signature* fungsi C terhadap definisi aslinya.
- Fungsi `abi(.c)` yang diekspor dengan `@export` harus menginisialisasi *runtime* melalui `initialize_runtime()` bila memanfaatkan *worker thread* Mojo (seperti eksekusi paralel atau `parallelism_level()`), karena *host* asing tidak menjalankan *startup* Mojo.
- Membuat `CStringSpan` dari `Span[Byte]` atau `StringSpan` memeriksa keberadaan terminator nul dan melempar *error* jika tidak ditemukan, berbeda dengan `CStringSpan(unsafe_from_ptr=)` yang langsung mempercayai *pointer*.

---

## Specifications

- **Awalan Operasi Tidak Aman:** Seluruh operasi yang melewati sebagian verifikasi kompilator diberi prefiks `unsafe_` (seperti `unsafe_ptr()`, `unsafe_bitcast()`, `unsafe_offset()`).
- **Syarat Export C ABI:** Fungsi `@export` wajib mencantumkan `abi(.c)`, tidak boleh memakai `raises`, hanya memakai tipe kompatibel C, serta memakai *identifier* C yang valid (bukan nama seperti `not-a-c-name`).
- **Larangan Closure Callback:** *Callback* ke kode asing wajib berupa *thin lambda* dengan `abi(.c)`, bukan *capturing lambda*.

---

## Compatibility

- **Perbedaan Antar-Platform (Linux vs macOS / ARM64 vs x86-64):**
  - `c_char` bersifat *signed* di x86-64 dan macOS, namun *unsigned* di Linux arm64.
  - Platform yang didukung Mojo menggunakan model LP64 sehingga `c_long`/`c_ulong` berukuran 64-bit, namun tetap disarankan memakai alias `std.ffi`.
  - ABI Apple arm64 membedakan pengiriman argumen *variadic* dan argumen tetap, sehingga ketiadaan `num_fixed_args` bisa lolos di Linux x86-64 tetapi gagal di Apple silicon.
  - Ketersediaan simbol berbeda antar OS (misalnya `exp10` ada di `libm` Linux, tetapi tidak ada di `libm` macOS).
- **Ekosistem Host Asing:** Fungsi yang diekspor untuk *host* C, C++, Rust, atau lainnya wajib memastikan *runtime* Mojo telah diinisialisasi jika menggunakan *worker thread*.

---

## References

https://mojolang.org/docs/manual/interop/safety/
