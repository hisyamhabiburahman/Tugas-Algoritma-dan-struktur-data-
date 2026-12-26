# Keamanan Interop (*Interop safety*)

Mojo memeriksa tipe, mutabilitas (*mutability*), dan masa hidup (*lifetimes*), tetapi tidak dapat memeriksa apa yang terjadi di dalam fungsi yang ditulis dalam bahasa lain. Pada antarmuka fungsi asing (*foreign function interface* / FFI), Mojo mempercayai antarmuka yang Anda deklarasikan. Deklarasi yang salah tetap bisa terkompilasi dengan sukses namun menghasilkan hasil yang keliru atau *crash*.

Hal itu menjadikan Anda sebagai pemeriksa tipe. Anggap *header* dan dokumentasi API *library* tersebut sebagai kontrak. Tiga aturan berikut paling penting:

- **Cocokkan tipe *library*.** Gunakan alias `std.ffi` agar sesuai dengan ABI C pada platform target. Tipe yang tidak tepat dapat menghasilkan hasil yang salah tanpa *error* kompilator.
- **Bebaskan memori di tempat ia dialokasikan.** Gunakan *deallocator* milik *library* yang mengalokasikannya, seperti `free()`. Pertahankan memori Mojo tetap hidup selama masih dibutuhkan oleh kode asing, bahkan setelah panggilan kembali (*returns*).
- **Jangan berharap ada *exception*.** Deklarasi FFI yang keliru dapat menyebabkan *undefined behavior*, termasuk hasil yang tampak benar. Lulusnya pengujian tidak membuktikan bahwa suatu deklarasi aman.

## Interoperabilitas khusus Python

Objek Python membawa informasi tipe saat *runtime*, sehingga interoperabilitas Python menyediakan pemeriksaan yang tidak dimiliki panggilan ABI C mentah. Konversi antara nilai Python dan Mojo, serta *pointer* ke data yang dikelola Python, tetap memerlukan kehati-hatian.

## Apa yang diperiksa Mojo untuk Anda

Mojo tetap memeriksa operasi dan masa hidup yang dapat ia lihat. Operasi yang melewati sebagian pemeriksaan tersebut menggunakan awalan `unsafe_`. Contohnya:

- `unsafe_ptr()` untuk menyerahkan *raw pointer* ke kode asing.
- `unsafe_bitcast()` untuk menginterpretasikan ulang satu nilai/pointer.
- `unsafe_offset()` untuk mengindeks melewati elemen pertama.
- `String(unsafe_from_utf8_ptr=)` untuk mempercayai *byte* yang diberikan kode asing.

Pada setiap operasi `unsafe_`, Anda mengambil tanggung jawab atas jaminan yang tidak bisa diverifikasi oleh kompilator.

Mojo melacak masa hidup *pointer* melalui *origin*. Misalnya, `line.as_c_string_span()` mengikat masa hidup *pointer* ke `line`. Namun Mojo tidak dapat melacak *pointer* yang disimpan oleh kode asing untuk digunakan nanti.

*Callable* yang dikembalikan oleh `OwnedDLHandle.get_function()` meminjam *handle library*, sehingga menjaga *library* tetap terbuka selama *callable* tersebut digunakan.

Sebuah *origin* menghentikan Anda dari memindahkan pemiliknya (*owner*) selama ada *pointer* atau *callable* yang bergantung padanya. Hal ini juga menghentikan Anda dari mengubah *string* saat *span* darinya sedang digunakan. Namun hal ini tidak menghentikan Anda dari menetapkan ulang `lib`: menetapkan *handle* baru akan menutup *library* lama, dan *callable* darinya kemudian merujuk ke *library* yang sudah tertutup. Jangan tetapkan ulang *owner* saat Anda masih menggunakan sesuatu yang meminjam darinya.

Untuk objek Python, *checked downcast* akan melempar *error* (*raise*) jika terjadi ketidakcocokan tipe, dan *exception* Python sampai ke Mojo sebagai nilai `Error` yang dapat ditangkap.

Baik `external_call()` maupun `OwnedDLHandle` tidak memvalidasi tanda tangan (*signature*) fungsi C. Bagian-bagian di bawah ini membedakan *error* yang ditangkap Mojo dari kesalahan yang harus Anda cegah. Setiap entri menyebutkan API terkait bila diperlukan.

### Ditangkap saat *build*

Mojo menolak beberapa penggunaan FFI yang tidak valid sebelum program dijalankan. Pemeriksaan ini berguna, tetapi tidak memverifikasi fungsi terhadap deklarasi C-nya.

- **Tanda tangan ABI C yang saling bertentangan untuk satu simbol (`external_call()`):** Mendeklarasikan `strchr` dua kali dalam modul yang sama dengan tanda tangan ABI C yang diturunkan (*lowered*) secara tidak kompatibel tidak akan bisa di-*build*. Tipe Mojo berbeda yang turun ke tanda tangan yang sama tidak memicu pemeriksaan ini. *Error* dilaporkan di dalam `std.ffi`, dengan catatan pada salah satu panggilan. Ini mudah terjadi ketika *wrapper* dan panggilan *inline* tidak sepakat. `get_function()` justru melakukan *cast* pada *pointer* saat *runtime*, sehingga tidak memiliki deklarasi tingkat modul yang bisa bertabrakan.
- **Argumen *string* (`external_call()`):** Mengirimkan `String` Mojo ditolak saat kompilasi, dan *error* menyebutkan `as_c_string_span()` (karakter berakhiran nol) sebagai solusinya. Dari berbagai tipe argumen, `String` adalah satu-satunya yang diperiksa API ini. `StaticString` atau irisan *string* lain tetap terkompilasi, jadi panggil `as_c_string_span()` pada *string* Mojo mana pun yang Anda kirim ke C. `OwnedDLHandle` tidak mengulangi pemeriksaan ini.
- **Tipe kembalian harus `RegisterPassable`:** `return_type` terikat ke `RegisterPassable`, sehingga kompilator menolak tipe kembalian yang tidak memenuhi syarat tersebut.
- **`raises` pada fungsi `abi(.c)` (`@export`):** Fungsi `abi(.c)` tidak bisa ditandai `raises`, dan kompilator menolaknya. Pemanggil asing tidak memiliki cara untuk menerima *error* Mojo, jadi kembalikan kegagalan sebagai nilai. `@export` tanpa `abi(.c)` hanya mendapat peringatan, dan fungsi yang melempar *error* tetap bisa di-*build*, jadi selalu tulis `abi(.c)` pada *export*.

### Pemeriksaan ketersediaan

Memuat *library* yang hilang dengan `OwnedDLHandle`, atau mencari simbol yang hilang dengan `get_function[]()`, akan melempar *error* yang dapat Anda tangkap. Ini memungkinkan Anda memeriksa fitur opsional dan menyediakan *fallback*. `OwnedDLHandle.call[]()` justru melakukan *abort* jika simbol tidak ada, begitu pula pencarian melalui *handle* yang dikembalikan `borrow()`.

Sebagai contoh, memuat *library* yang tidak tersedia akan melempar *error*:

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

Gunakan `check_symbol()` untuk menguji apakah suatu *library* mengekspor fungsi atau variabel global, terutama untuk fitur opsional atau khusus platform. `libm` di Linux mengekspor `exp10` sedangkan `libm` di macOS tidak, sehingga contoh ini mencetak `100.0` di Linux dan mengambil *fallback* di macOS:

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

### Kegagalan Python

Operasi Python juga melempar *error* yang dapat ditangkap. `Python.import_module()` melempar `Error` Mojo ketika modul tidak tersedia. `PythonObject(alloc=...)` melempar *error* jika tipe belum didaftarkan dengan `add_type()`.

## Kegagalan yang tidak dapat ditangkap kompilator

Kompilator tidak dapat membandingkan deklarasi FFI Anda dengan antarmuka aktual dari *library* asing. Kesalahan berikut mungkin tetap terkompilasi tetapi menghasilkan nilai yang keliru, merusak memori, atau menyebabkan *crash*. Sebagian hanya muncul di platform lain.

### Tanda tangan fungsi dan konvensi pemanggilan

- **Lebar tipe kembalian:** Mendeklarasikan tipe kembalian yang lebih sempit dari yang dikembalikan C hanya menyimpan bit rendahnya. Jika kembalian `char*` milik `strchr` dideklarasikan sebagai `c_int`, alamatnya kembali dalam kondisi terpotong (*truncated*). Itu adalah pemotongan, bukan sekadar *noise*, sehingga nilai yang salah masih bisa terlihat meyakinkan.
- **Tipe argumen:** Mojo menggunakan lebar dan tanda (*signedness*) yang Anda deklarasikan; ia tidak membandingkannya dengan tanda tangan asli fungsi C.
- **Tipe argumen yang tidak dideklarasikan (`OwnedDLHandle`):** `get_function()` hanya menerima tipe kembalian, sehingga tidak ada yang menghubungkan argumen ke tanda tangan asli fungsi C. Memanggil `get_function[c_double]("sqrt")` dengan `c_int` menyebabkan *undefined behavior*, bukan *type error*. Ia bisa mengembalikan nilai yang tidak bermakna alih-alih gagal.
- **Argumen `String` mentah (`OwnedDLHandle`):** `external_call()` menolak `String` saat kompilasi, tetapi *callable* dari `get_function()` menerimanya dan membaca apa pun isi *byte* struct tersebut. Selalu kirimkan `as_c_string_span()`.
- **Fungsi *variadic* tanpa `num_fixed_args`:** Kirimkan `num_fixed_args` untuk setiap fungsi *variadic* C. Tanpanya, setiap argumen akan dianggap sebagai argumen tetap dari fungsi non-*variadic*, yang membuat ABI salah untuk `open()` atau `snprintf()`. ABI arm64 Apple meneruskan argumen *variadic* secara berbeda dari argumen tetap, sehingga kesalahan ini bisa berjalan di x86-64 Linux tetapi rusak di Apple silicon. Fungsi dari `OwnedDLHandle` tidak menerima `num_fixed_args`, jadi panggil fungsi *variadic* dengan `external_call()`.
- **Tipe C yang bervariasi per platform:** `c_long` dan `c_ulong` di-*resolve* per target, bukan ke satu lebar tetap. Setiap platform yang didukung Mojo adalah LP64, jadi menulis `Int64` untuk `long` C kebetulan berhasil, tetapi alias tersebut menyatakan maksud Anda secara jelas. `c_char` memang berbeda: ia *signed* di x86-64 dan macOS, tetapi *unsigned* di Linux arm64, sehingga perbandingan terhadap nilai negatif mengubah makna antar-target.

### *Pointer* dan memori

- ***Pointer* yang dikembalikan ke dalam *library* (`OwnedDLHandle`):** Ketika fungsi C mengembalikan `Pointer` ke dalam *library*-nya sendiri, tipe kembaliannya harus meminjam dari *handle*. Untuk *string* C, deklarasikan sebagai `CStringSpan[lib_origin]` dengan `comptime lib_origin = ImmOrigin(origin_of(lib))`. Mendeklarasikan `ImmStaticOrigin` tetap terkompilasi, lalu membaca memori yang sudah dibebaskan begitu *handle* menutup *library*.
- **Pencampuran *allocator*:** Bebaskan memori dengan *allocator* yang membuatnya. `unsafe_free()` milik Mojo tidak melepaskan memori `malloc()`, dan `free()` tidak melepaskan alokasi Mojo. Kedua kesalahan ini terkompilasi dan dapat menyebabkan *crash* atau merusak *heap*.
- ***Pointer* yang disimpan kode asing setelah panggilan:** *Origin* melindungi *pointer* selama Mojo masih dapat melihatnya. Mojo tidak dapat melihat kode asing menyimpan *pointer* Anda untuk nanti, jadi kembalinya panggilan tidak berarti fungsi yang dipanggil sudah selesai memakai data yang Anda kirim. Periksa dokumentasi *library* apakah suatu fungsi menahan *pointer*.
- ***Buffer* tanpa terminator nul:** `Pointer[c_char]` polos ke *buffer* tanpa terminator membuat fungsi *string* C membaca melewati batas akhir. Membuat `CStringSpan` dari `Span[Byte]` atau `StringSpan` memeriksa terminator dan melempar *error* jika tidak ada. `CStringSpan(unsafe_from_ptr=)` mempercayai *pointer* tersebut.

### *Callback* dan *export*

- ***Callback* tanpa `abi(.c)`:** Fungsi Mojo yang dikirimkan ke kode asing sebagai *callback* membutuhkan `abi(.c)`.
- **Lambda yang menangkap nilai (*capturing lambdas*) sebagai *callback*:** Gunakan *thin lambda*, bukan *closure* yang menangkap nilai.
- **Tanda tangan yang diekspor (`@export`):** Ekspor `abi(.c)` menerima tipe Mojo seperti `String` dan `List`, serta nama simbol yang tidak bisa ditulis dalam C seperti `not-a-c-name`. Pemanggil asing tidak dapat membuat tipe tersebut atau menamai simbol tersebut. Gunakan hanya tipe yang kompatibel dengan C dan pengenal (*identifier*) C yang valid.
- **Inisialisasi *runtime* (`@export`):** Panggil `initialize_runtime()` di awal fungsi yang diekspor jika memakai *worker thread* milik *runtime* Mojo, misalnya kode yang menjalankan pekerjaan paralel atau memanggil `parallelism_level()`. *Host* asing tidak pernah menjalankan kode *startup* Mojo, sehingga *thread* tersebut belum ada sampai Anda menginisialisasi *runtime*, dan kode yang membutuhkannya akan *crash*. Fungsi yang diekspor dan tidak memakai *worker thread* tidak memerlukannya. Jika Anda mengekspor fungsi inisialisasi terpisah, setiap *host*—baik ditulis dalam C, C++, Rust, dan sebagainya—harus memanggilnya lebih dulu, dan *host* yang lupa akan
