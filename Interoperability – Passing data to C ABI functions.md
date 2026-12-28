# Meneruskan Data ke Fungsi C ABI (Passing Data to C ABI Functions)

## General

Contoh-contoh pada halaman ini memanggil langsung fungsi dari *C standard library* sehingga dapat dijalankan tanpa konfigurasi *build* tambahan. Aturan yang sama berlaku untuk fungsi di dalam pustaka C buatan Anda sendiri. Landasan mengenai tipe dan aturan kepemilikan memori dibahas lebih lanjut pada halaman **C-compatible data types**.

Setiap pemanggilan memakai sintaks `external_call["name", ReturnType](arguments)` dengan menyebutkan nama fungsi C dan tipe nilai kembaliannya. Karena Mojo menginferensikan tipe argumen dari nilai yang dikirim, pastikan Anda meneruskan tipe C yang tepat—misalnya `c_int(17)` untuk `int`, bukan angka `17` biasa yang dianggap Mojo sebagai `Int` (64-bit).

### Pola Umum Pengiriman Data ke C
- **Argumen *out* ala C:** Fungsi C sering mengembalikan data tambahan dengan menulis ke *pointer* milik pemanggil (contohnya `frexp()` yang mengembalikan *mantissa* sekaligus menulis eksponen ke *pointer*). Arahkan argumen *out* ke `var` lokal atau argumen `mut`, bukan ke argumen *immutable*.
- **Structs:** *Struct* dapat dikembalikan secara nilai (*by value*) seperti `div()` atau diteruskan lewat *pointer* seperti `clock_gettime()` yang mengisi `timespec`.
- **Opaque Handles:** Pustaka C sering memberikan *handle* seperti `FILE*` dari `fopen()`. *Handle* ini sepenuhnya dimiliki pustaka C, tidak dilacak Mojo, dan wajib ditutup sekali memakai fungsi milik pustaka tersebut (`fclose()`).
- **Memori C (`malloc`/`free`):** Saat API C menuntut memori dari *allocator* C, bungkus hasil `malloc()` dalam `Optional` dengan *origin* tak terlacak, akses melalui `Span`, lalu bebaskan dengan `free()`. Pola *context manager* (blok `with` lewat `__enter__()` dan `__exit__()`) dapat dimanfaatkan untuk memastikan memori otomatis dibebaskan walau terjadi *error*.
- **Buffer & Strings:** Perhatikan apakah fungsi menghitung jumlah elemen atau *byte* (misalnya `getentropy()` menghitung *byte*). Untuk *string* lingkungan seperti `putenv()`/`getenv()`, pahami perbedaan kepemilikan antara Mojo, *environment*, dan alokasi `malloc()` dari `strdup()`. Untuk fungsi yang menulis *string* ke *buffer* seperti `gethostname()`, isi *array* dengan nol dan kirim panjang `len(name) - 1` agar *byte* nol penutup selalu terjaga.
- **Callbacks:** Fungsi pembanding untuk `bsearch()` wajib memakai `abi(.c)`, mengembalikan `-1`, `0`, atau `1` (hindari pengurangan langsung guna mencegah *overflow*), dan bekerja pada *array* terurut.
- **Errors:** C melaporkan kegagalan lewat nilai kembalian, *null pointer*, atau `errno` (bukan *exception*). Periksa nilai kembalian terlebih dahulu, lalu baca `get_errno()` dari `std.ffi` sebelum memanggil fungsi lain.

---

## Attributes

Berikut adalah tabel ringkasan pola tipe data, fungsi C terkait, dan aturan kepemilikan memorinya:

| Pola Data | Contoh Fungsi C | Pemilik Memori | Aturan Utama |
| :--- | :--- | :--- | :--- |
| **Argumen *out*** | `frexp()` | Mojo (`var` / `mut`) | Jangan arahkan ke argumen *immutable* (*undefined behavior* saat C menulis). |
| **Struct (*by value* / *pointer*)** | `div()`, `clock_gettime()` | Mojo | `div()` memakai *trait* `RegisterPassable`; *pointer* *struct* bekerja seperti argumen *out*. |
| **Opaque Handle** | `fopen()`, `fgets()`, `fclose()` | Pustaka C | Bungkus dalam `Optional[MutOpaquePointer[MutUnsafeUntrackedOrigin]]`; tutup sekali dengan `fclose()`. |
| **Memori Alokasi C** | `malloc()`, `free()` | C (*untracked*) | Cek *null* via `Optional`, bungkus ke `Span`, bebaskan sekali dengan `free()` atau blok `with`. |
| **Buffer & String** | `getentropy()`, `putenv()`, `getenv()`, `gethostname()` | Mojo / C / `malloc()` | `putenv()` butuh salinan `strdup()` (jangan di-`free()`); `getenv()` harus segera disalin ke `String` Mojo. |
| **Callback** | `bsearch()` | Mojo | Wajib memakai `abi(.c)`; kembalikan `-1`, `0`, atau `1` (bukan hasil pengurangan). |
| **Error Handling** | `fopen()`, `clock_gettime()` | *Thread-local* (`errno`) | Cek nilai kembalian dulu, lalu baca `get_errno()` segera sebelum pemanggilan lain. |

---

## Examples

Berikut adalah 5 contoh kode lengkap penerapan pengiriman data ke fungsi C ABI dari Mojo:

### 1. Argumen *out* ala C (`frexp`)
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

### 2. Mengembalikan Struct *by value* (`div`)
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

### 3. Mengelola Memori C secara Aman dengan Blok `with` (`CBuffer`)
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

### 4. Menggunakan Callback Perbandingan (`bsearch`)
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

### 5. Membungkus Error C dan `errno` menjadi Exception Mojo (`clock_nanos`)
```mojo
from std.ffi import external_call, c_int, c_long, get_errno

comptime CLOCK_REALTIME = c_int(0)

@fieldwise_init
struct Timespec:
    var tv_sec: Int64  # time_t
    var tv_nsec: c_long

def clock_nanos(clock: c_int) raises -> Int64:
    var now = Timespec(tv_sec=0, tv_nsec=0)
    if external_call["clock_gettime", c_int](clock, Pointer(to=now)) != 0:
        raise Error("clock_gettime failed: ", get_errno())
    return now.tv_sec * 1_000_000_000 + Int64(now.tv_nsec)

def main() raises:
    print(clock_nanos(CLOCK_REALTIME))
```

---

## Security and Privacy

- **Validasi Deklarasi Manual:** Baik `external_call()` maupun `get_function()` tidak memeriksa kecocokan deklarasi terhadap *header* C aslinya. Pastikan jumlah argumen, tipe, serta *cast* *pointer* benar-benar sesuai untuk mencegah *undefined behavior*.
- **Keamanan Pointer & Buffer:** Jangan menyimpan salinan `Span` dari `CBuffer` setelah blok `with` selesai karena memorinya telah dibebaskan. Untuk fungsi seperti `gethostname()`, sisakan 1 *byte* untuk terminator nul agar terhindar dari *buffer over-read* saat string terpotong.
- **Pencegahan Overflow & Array Tak Terurut:** Pada fungsi perbandingan `bsearch()`, mengembalikan `wanted - entry` dapat memicu *integer overflow*. Pastikan pula *array* telah diurutkan sebelumnya.
- **Keamanan Argumen `out`:** Mengarahkan argumen *out* ke variabel *immutable* tetap terkompilasi namun menyebabkan *undefined behavior* ketika C menulis ke memori tersebut.

---

## Technical Summary

- **Konflik Deklarasi Simbol (`conflicting-signature`):** Deklarasikan setiap fungsi C dengan satu tanda tangan konsisten dalam satu program; samakan tipe Mojo dengan *standard library* jika fungsi tersebut juga dipanggil *standard library* (misalnya `fclose()`).
- **Pembacaan `errno`:** `errno` bersifat *thread-local* dan hanya bernilai bermakna tepat setelah fungsi melaporkan kegagalan; pemanggilan fungsi yang sukses tidak selalu mereset nilainya.
- **Pengembalian Pointer ke Buffer Sendiri:** Untuk fungsi seperti `getcwd()`, gunakan *origin* milik *buffer* (`Optional[Pointer[c_char, origin_of(buf)]]`) agar Mojo menjaga *buffer* tetap hidup selama hasil masih dipakai.

---

## Specifications

- **Konflik `free()`:** *Standard library* mendeklarasikan `free()` secara berbeda, sehingga program yang memanggil `free()` melalui `external_call` akan gagal di-*build* apabila juga memakai `input()` atau `subprocess.run()`.
- **Origin Tak Terlacak:** Memori eksternal (`malloc()`, `fopen()`, `strdup()`, `getenv()`) wajib memakai *untracked origin* seperti `MutUnsafeUntrackedOrigin` atau `ImmUnsafeUntrackedOrigin`.

---

## Compatibility

- **C Standard Library (`libc`):** Seluruh contoh menggunakan fungsi standar C (`frexp`, `div`, `clock_gettime`, `fopen`, `fgets`, `fclose`, `malloc`, `free`, `getentropy`, `strdup`, `putenv`, `getenv`, `gethostname`, `bsearch`) yang langsung tersedia tanpa langkah *build* tambahan.
- **Catatan Lintas Platform:** Perilaku pemotongan nama panjang pada `gethostname()` bervariasi antarplatform (terpotong atau gagal), sehingga pengisian nol serta pengurangan panjang `len(name) - 1` menjaga kompatibilitas.

---

## References

https://mojolang.org/docs/manual/interop/passing-data-to-c/
