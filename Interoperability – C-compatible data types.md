# Tipe data yang kompatibel dengan C (C-compatible data types)

Ketika Mojo berbagi data dengan bahasa lain melalui C ABI, Mojo hanya dapat meneruskan himpunan kecil tipe yang dipahami oleh C itu sendiri:

- Bilangan bulat (*integers*) dan bilangan *floating-point*
- *Pointer*, termasuk *pointer* ke *struct* yang kompatibel dengan C
- *Array*, diteruskan sebagai *pointer* ditambah panjangnya
- *String*, diteruskan sebagai *pointer* `char*` berakhiran nol (*null-terminated*)
- *Thin function pointer*, seperti *callback* perbandingan

Item-item berikut tidak dapat melintasi C ABI secara langsung:

- *Class*, objek, dan *generics*
- *Closure* yang menangkap *state*
- *Exception* dan tipe *error* spesifik bahasa
- Tipe *string* dan koleksi spesifik bahasa

*Error* melintas sebagai nilai kembalian atau *null pointer*, bukan sebagai *exception*. Karena itu, *wrapper* di sekitar *library* eksternal biasanya kecil: ia mengekspos beberapa fungsi yang hanya memakai tipe C, sementara *library* menyimpan tipe-tipenya yang lebih kaya di sisinya sendiri.

Halaman ini menjelaskan bagaimana setiap tipe direpresentasikan dan siapa yang memilikinya, sehingga kodenya hanya menampilkan deklarasi. Contoh lengkap yang dapat dijalankan ada di dua halaman pendamping: **Passing data to C ABI functions** (Mojo memanggil kode eksternal) dan **Passing data to exported Mojo functions** (kode eksternal memanggil Mojo). Setiap bagian di bawah diakhiri tautan ke contohnya.

## Kepemilikan dan lifetime

Dua pertanyaan menentukan apakah kode memakai memori bersama secara aman: **kepemilikan** (*ownership*) menjawab siapa yang membebaskan memori, dan **lifetime** menjawab berapa lama *pointer* ke memori tersebut tetap valid. Keduanya terpisah—*pointer* pinjaman (*borrowed pointer*) bisa menjadi tidak valid jauh sebelum pemiliknya membebaskan apa pun.

### Siapa yang memiliki memori bersama

Memori bersama memiliki pemilik: sisi yang mengalokasikannya. Pemilik membebaskan memori tersebut memakai *deallocator*-nya sendiri. Sebelum meneruskan atau menerima *pointer*, jawab tiga pertanyaan ini:

- Siapa yang mengalokasikan memori ini?
- Siapa yang membebaskannya, dan dengan fungsi apa?
- Berapa lama sisi lain membutuhkannya?

Angka, *boolean*, dan *struct* kecil yang diteruskan berdasarkan nilai (*by value*) melintas sebagai salinan. Tiap sisi memiliki salinannya sendiri, dan tidak ada yang perlu dibebaskan. *Pointer*, *string*, *buffer*, dan *handle* melintas sebagai alamat memori bersama: satu sisi memiliki memori itu, dan sisi lain meminjamnya.

Memori yang dialokasikan oleh kode eksternal tidak memiliki pemilik di Mojo. Deklarasikan *pointer* ke memori tersebut dengan *origin* yang tidak dilacak (*untracked origin*), seperti `MutUnsafeUntrackedOrigin`. Ketika *library* menyatakan pemanggil yang membebaskan, panggil *deallocator* yang didokumentasikan *library* tersebut, dan pastikan tidak ada yang memakai memori itu setelahnya.

### Berapa lama borrowed pointer tetap valid

Mojo melacak memori yang dimilikinya dengan *origin*. *Origin* mencatat ke nilai Mojo mana sebuah *pointer* menunjuk, sehingga Mojo menjaga nilai tersebut tetap hidup selama *pointer* digunakan. Saat Anda meneruskan `Pointer(to=value)` atau *span* ke kode eksternal, *origin* menjaga `value` tetap hidup selama pemanggilan.

*Origin* tidak dapat melihat apa yang dilakukan kode eksternal setelah pemanggilan kembali. Mojo menghancurkan nilai setelah penggunaan terakhirnya, bukan di akhir *scope*, sehingga `value` bisa menghilang segera setelah pemanggilan kembali. Jika kode eksternal menyimpan *pointer* tersebut, pertahankan datanya tetap hidup sendiri sampai kode eksternal selesai memakainya.

Sebuah *pointer* juga bisa menjadi *stale* saat pemiliknya masih hidup. `List` dapat memindahkan penyimpanannya ketika membesar, jadi ambil `unsafe_ptr()`-nya tepat sebelum pemanggilan, setelah seluruh `append()`. *String* yang disimpan C—seperti nilai dari `getenv()`—dapat berubah saat *environment* berubah. *Callback* yang disimpan kode eksternal untuk nanti mengikuti aturan yang sama: semua yang dibacanya, termasuk konteksnya, harus tetap hidup hingga pemanggilan terakhirnya.

## Alias tipe C

Standar C hanya menetapkan ukuran minimum untuk tipe *integer*-nya. C ABI tiap platform menentukan ukuran aktualnya, sehingga tipe C yang sama bisa berukuran berbeda di platform berbeda.

Alias tipe di `std.ffi` menyesuaikan C ABI dari platform yang Anda *build*. Gunakan alias tersebut setiap kali mendeklarasikan fungsi eksternal agar ukurannya mengikuti otomatis.

| Tipe C | Alias `std.ffi` | Tipe Mojo ekuivalen | Catatan |
|---|---|---|---|
| `char` | `c_char` | Bergantung platform | *Unsigned* di Linux ARM64, *signed* di tempat lain; sering dipakai sebagai `char*` |
| `signed char` | Tidak ada | `Int8` | |
| `unsigned char` | `c_uchar` | `UInt8` | |
| `short` | `c_short` | `Int16` | |
| `unsigned short` | `c_ushort` | `UInt16` | |
| `int` | `c_int` | `Int32` | Bukan `Int` Mojo (yang 64-bit) |
| `unsigned int` | `c_uint` | `UInt32` | |
| `long` | `c_long` | Bergantung platform | 64-bit di macOS dan Linux |
| `unsigned long` | `c_ulong` | Bergantung platform | Menyesuaikan lebar `c_long` |
| `long long` | `c_long_long` | `Int64` | |
| `unsigned long long` | `c_ulong_long` | `UInt64` | |
| `int8_t` … `int64_t` | Tidak ada | `Int8` … `Int64` | |
| `uint8_t` … `uint64_t` | Tidak ada | `UInt8` … `UInt64` | |
| `size_t` | `c_size_t` | `UInt` | Ukuran dan jumlah |
| `ssize_t` | `c_ssize_t` | `Int` | Ukuran bertanda |
| `pid_t` | `c_pid_t` | `Int32` | ID proses; alias untuk `c_int` |
| `intptr_t`, `ptrdiff_t` | Tidak ada | `Int` | Seukuran *pointer*; `UInt` untuk `uintptr_t` |
| `bool` | Tidak ada | `Bool` | Satu *byte* |
| `float` | `c_float` | `Float32` | |
| `double` | `c_double` | `Float64` | |
| `long double` | Tidak ada | Tidak ada | 8 *byte* di macOS ARM64, 16 *byte* di Linux |
| `void*` | Tidak ada | `OpaquePointer` | Lihat catatan setelah tabel |

Untuk `void*`, gunakan `OpaquePointer`—alias bagi `Pointer[NoneType]` yang didefinisikan di `std.memory`.

Deklarasikan setiap nilai konstanta yang Anda butuhkan sebagai konstanta `comptime` dengan tipe C yang sesuai (seperti `CLOCK_REALTIME` pada contoh `clock_gettime()`). Teruskan nilai *enum* sebagai `c_int` kecuali *header* menyatakan lain.

Salin nilainya dari *header* platform target. Konstanta bisa memiliki nilai berbeda di tiap platform: `CLOCK_MONOTONIC` bernilai `6` di macOS dan `1` di Linux. `platform_map()` memilih nilai untuk platform yang Anda *build*:

```mojo
from std.ffi import c_int
from std.sys.info import platform_map

comptime CLOCK_MONOTONIC = c_int(
    platform_map["CLOCK_MONOTONIC", linux=1, macos=6]()
)
```

Jika `platform_map()` tidak punya nilai untuk platform target, *build* gagal.

## Pointer

`Pointer[T]` menunjuk ke nilai bertipe `T`. `Pointer(to=value)` membuat *pointer* ke nilai Mojo. Kode eksternal dapat membaca dan menulis melaluinya; jika kode eksternal menulis, `value` harus *mutable*.

`Pointer` tidak bisa bernilai *null*. Bila fungsi C dapat mengembalikan *null*, deklarasikan hasilnya sebagai `Optional` dan periksa sebelum dipakai. Jika Anda mendeklarasikan `Pointer` biasa lalu C mengembalikan *null*, menggunakannya adalah *undefined behavior*.

Banyak fungsi C mengembalikan hasil dengan menulis ke argumen *out* ala C yang Anda teruskan.

Contoh: **Mojo calls C**.

> **Perlu diketahui**
>
> *Pointer* melintasi batas bahasa dengan aman hanya jika kedua sisi mengikuti aturan:
> - Baca dan tulis hanya dalam batas memori yang diberikan.
> - Gunakan *pointer* hanya selama pemanggilan, kecuali fungsi C mendokumentasikan bahwa ia menyimpannya dan Anda menjaga memorinya tetap hidup.
> - Bebaskan memori hanya dengan *allocator* yang membuatnya.
> - Teruskan atau kembalikan *null* hanya di tempat yang deklarasi Mojo-nya memakai `Optional`.

## Opaque handles

Banyak *library* C memberi Anda *handle*: *pointer* ke *struct* yang hanya dipahami *library* tersebut. `FILE*` di C adalah salah satunya—Anda mendapatkannya dari `fopen()`, meneruskannya ke fungsi lain, lalu mengembalikannya ke `fclose()`, tanpa pernah membaca *field*-nya.

Deklarasikan *handle* sebagai `OpaquePointer` dengan `MutUnsafeUntrackedOrigin`, karena *library* memiliki memori di baliknya. Bungkus dengan `Optional` jika fungsi pembuatnya bisa mengembalikan *null*:

```mojo
from std.memory import MutOpaquePointer

comptime FILE = Optional[MutOpaquePointer[MutUnsafeUntrackedOrigin]]
```

*Library* Mojo juga dapat membagikan *handle*. Kode eksternal menyimpan *handle* dan mengembalikannya, tetapi tidak pernah melihat ke dalamnya.

Contoh: **Mojo calls C** dan **C calls Mojo**.

## Structs

Untuk merepresentasikan *struct* C di Mojo, deklarasikan *struct* dengan *field* yang sama dalam urutan yang sama. Tiap *field* harus memiliki ukuran dan *alignment* yang sama dengan padanannya di C, dan *struct* bersarang harus mengikuti aturan yang sama. Bila *field*-nya cocok, Mojo menyisipkan *alignment padding* yang sama seperti C sehingga *layout*-nya selaras:

```mojo
from std.ffi import c_int

@fieldwise_init
struct DivT(RegisterPassable):  # div_t milik C
    var quot: c_int
    var rem: c_int
```

`DivT` memenuhi `RegisterPassable` karena `external_call()` mensyaratkan *trait* tersebut untuk tipe kembaliannya, begitu pula `OwnedDLHandle.get_function()`. Pembatasan ini milik *helper* tersebut, bukan C ABI: fungsi `abi(.c)` yang di-*export* dapat mengembalikan *struct* yang bukan `RegisterPassable`. *Struct* yang hanya diteruskan ke C (baik *by value* maupun lewat *pointer*) tidak membutuhkan *trait* khusus.

Fungsi C menerima *struct* *by value* atau lewat *pointer* sesuai deklarasinya. *Struct* yang diteruskan lewat *pointer* bekerja seperti argumen *out* ala C lainnya.

*Struct* dengan `String`, `List`, atau *field* non-C lain milik Mojo tidak kompatibel dengan C. *Struct* bersarang dan *field* *array* berukuran tetap kompatibel: deklarasikan *field* *array* C seperti `char name[16]` sebagai `Array[c_char, 16]`. `Array` bukan `RegisterPassable`, sehingga `external_call()` dan `get_function()` tidak bisa memanggil fungsi C yang mengembalikan *struct* dengan *field* *array*, tetapi fungsi yang di-*export* bisa.

Periksa *alignment* tiap *field*, bukan hanya ukurannya. `SIMD[DType.float32, 4]` menyimpan 16 *byte* yang sama seperti `float v[4]` di C, tetapi Mojo meratakannya ke 16 *byte* sementara C meratakan *array* ke 4. Menaruh *field* `UInt8` di depannya membuat ukuran *struct* menjadi 32 *byte* di Mojo tetapi 20 *byte* di C. Deklarasikan *field* *array* C sebagai `Array`, yang memakai *alignment* C.

Mojo tidak memiliki *bitfield* atau *packed layout*. Untuk *struct* C yang memakai salah satunya, baca *byte*-nya sebagai data mentah atau panggil fungsi C yang membaca *field* tersebut untuk Anda. Jika *struct* C mendeklarasikan *alignment* lebih besar dari kebutuhan *field*-nya (seperti `_Alignas(16)`), tambahkan *alignment* yang sama pada *struct* Mojo memakai dekorator `@align`.

Contoh: **Mojo calls C** dan **C calls Mojo**.

## Unions

`UnsafeUnion` dari `std.ffi` sesuai dengan *union* C. Ukurannya adalah ukuran anggota terbesarnya yang dibulatkan ke atas menuju *alignment* anggota paling ketat. Teruskan *union* *by value* atau lewat *pointer* sesuai deklarasi C. Tiap tipe anggota harus berbeda, jadi *union* C dengan dua anggota `int` menjadi satu anggota `c_int`.

## Arrays

Fungsi C menerima *array* sebagai *pointer* ke elemen pertamanya dan hitungan terpisah. Teruskan `Array`, `List`, atau `Span` sebagai `unsafe_ptr()`-nya beserta hitungan yang diharapkan fungsi (periksa apakah fungsinya menghitung elemen atau *byte*).

Kode eksternal meneruskan *array* ke Mojo dengan cara yang sama. Fungsi Mojo yang di-*export* dapat melihat elemen-elemen tersebut sebagai `Span` selama durasi pemanggilan.

Contoh: **Mojo calls C** dan **C calls Mojo**.

## Strings

*String* C adalah *pointer* `char*` ke *byte* yang diakhiri *byte* nol. *String* Mojo menyimpan *byte* UTF-8 dan panjangnya. Siapa yang memiliki *string* C menentukan apa yang Anda lakukan dengannya.

`as_c_string_span()` menyiapkan *string* Mojo untuk C dan mengembalikan `CStringSpan`, yaitu tampilan *byte* *string* yang berakhiran *byte* nol. *String*-nya harus *mutable* karena Mojo mungkin perlu menambahkan *byte* nol penutup (yang dapat memindahkan *buffer* *string*). *String literal* sudah berakhiran *byte* nol. *Span* menjaga *string* tetap hidup selama pemanggilan, dan tidak lebih lama.

Ambil *span* setelah perubahan terakhir pada *string*, dan gunakan satu *span* pada satu waktu. Mengubah *string* dapat memindahkan *buffer*-nya, dan pemanggilan kedua `as_c_string_span()` mengakhiri *span* pertama—jadi ambil *span* baru tepat sebelum tiap pemanggilan.

Untuk menyalin *string* C ke `String` Mojo, bungkus *pointer* dengan `CStringSpan(unsafe_from_ptr=)` (yang berhenti di nol penutup), lalu konversi *byte* *span* memakai `String(from_utf8=span.as_bytes())` (yang memeriksa validitas UTF-8). `String(unsafe_from_utf8_ptr=)` melakukan salinan yang sama dalam satu langkah tanpa memeriksa *byte*-nya. Untuk mempertahankan tampilan alih-alih menyalin, deklarasikan tipe kembalian C sebagai `CStringSpan` dengan *origin* pemilik data (seperti `ImmStaticOrigin` untuk data statis atau `ImmOrigin(origin_of(lib))` untuk data di dalam *library* yang dimuat). Bila fungsi bisa mengembalikan *null* (seperti `getenv()`), deklarasikan `Optional[CStringSpan[...]]` dan periksa sebelum dipakai.

*String* C tidak membawa panjangnya. Ukur dengan `strlen()` milik C; `byte_length()` milik *string* Mojo hanya mengukur *string* Mojo dan tidak memberi tahu apa pun tentang *buffer* yang dikembalikan C. Setelah panjangnya diketahui, bungkus *byte* ke `Span[Byte]` dan pilih tingkat kepercayaan Anda:

- `String(from_utf8=bytes)` memeriksa *byte* dan memicu *error* jika bukan UTF-8 valid.
- `String(from_utf8_lossy=bytes)` mengganti sekuens tidak valid dengan karakter pengganti `U+FFFD`.
- `String(unsafe_from_utf8=bytes)` memercayai *byte* tanpa memeriksanya.

Gunakan `from_utf8` untuk teks dari luar program, seperti isi file, variabel *environment*, atau data jaringan.

Contoh: **Mojo calls C** dan **C calls Mojo**.

## Function pointers

*Callback* ... *(bagian akhir di halaman ini terpotong pada hasil ekstraksi; lihat dokumentasi lengkap untuk detail lanjutan mengenai function pointers).*
