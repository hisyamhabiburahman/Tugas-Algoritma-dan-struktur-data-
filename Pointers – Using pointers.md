# Menggunakan Pointer (Using Pointers)

## General

*Struct* `Pointer` merupakan tipe *pointer* utama di Mojo untuk mereferensikan lokasi memori secara tidak langsung. Penggunaannya mencakup tiga skenario utama: sebagai referensi aman ke nilai yang sudah dimiliki (misalnya iterator yang menyimpan *pointer* ke koleksi asalnya), sebagai akses ke blok memori dinamis untuk membangun struktur data ala *array*, serta sebagai alamat memori mentah (*raw memory*) untuk antarmuka tingkat rendah maupun bahasa lain.

Penggunaan *pointer* yang menunjuk ke nilai Mojo yang sudah ada (`Pointer(to=value)`) dan proses *dereferencing* (`ptr[]`) bersifat aman karena mempertahankan tautan kepemilikan (*origin*). Sebaliknya, operasi memori dinamis bersifat *unsafe*—ditandai awalan `unsafe_` atau argumen kata kunci `unsafe_`—sehingga Anda bertanggung jawab penuh atas alokasi/dealokasi, pelacakan status inisialisasi, serta pemanggilan *deinitializer*. Untuk perbandingan antartipe *pointer*, lihat **Intro to pointers**.

### Siklus Hidup (*Lifecycle*) Pointer
Sebuah variabel `Pointer` dapat berada dalam salah satu dari empat status berikut:
1. **Belum diinisialisasi (*Uninitialized*):** Variabel baru dideklarasikan tanpa alamat memori.
2. **Teralokasi namun belum diinisialisasi:** Diperoleh dari `alloc()` dan `Allocation.unsafe_ptr()`. Me-*dereference* memori ini akan memicu *undefined behavior*.
3. **Menunjuk ke memori yang sudah diinisialisasi:** Dapat dicapai melalui `unsafe_write()` (dengan *move* atau `copy=`) maupun `Pointer(to=value)`. Pada tahap ini, `ptr[]` aman dipakai untuk membaca atau memutasi *pointee*.
4. ***Dangling*:** Terjadi setelah memori dibebaskan dengan `dealloc()`. Alamat masih tersimpan, tetapi memori sudah bukan milik *pointer* tersebut sehingga akses apa pun merupakan *undefined behavior*.

### Mengalokasikan, Menginisialisasi, Menghapus, dan Membebaskan Memori
- **Alokasi & Dealokasi:** Modul `std.memory.alloc` menyediakan `alloc()` (menerima `Layout` berisi tipe, jumlah elemen, dan *alignment* opsional) yang mengembalikan *handle* `Allocation`. Karena `Allocation` harus dihancurkan secara eksplisit, Anda wajib memanggil `dealloc(allocation^)` sebelum keluar dari *scope*.
- **Inisialisasi:** Gunakan `unsafe_write()` untuk menulis nilai ke memori yang belum diinisialisasi (memakai *transfer sigil* `^` untuk memindahkan kepemilikan atau `copy=` untuk menyalin). Jangan memakai `ptr[] = ...` pada memori belum terinisialisasi karena akan memanggil metode siklus hidup pada data acak.
- **Menghancurkan/Memindahkan Nilai:** `unsafe_take_pointee()` memindahkan *pointee* keluar dan meninggalkan memori kosong. `unsafe_deinit_pointee()` menjalankan *deinitializer* *pointee* tanpa membebaskan memorinya. `unsafe_write_move_from(self, src)` memindahkan nilai dari `src` ke `self` dengan asumsi memori tujuan belum diinisialisasi.
- **Menyimpan Banyak Nilai:** Gunakan `unsafe_offset(n)` untuk menggeser *pointer* sejumlah elemen (positif atau negatif). Metode ini mengembalikan *pointer* baru tanpa mengubah *pointer* asalnya.

### Pointer dan *Origin*
Parameter `origin` pada `Pointer` melacak asal serta masa hidup memori yang ditunjuk. Untuk `Pointer(to=s)`, *origin* diinferensikan otomatis dari `s`. Namun, *pointer* hasil `unsafe_leak()` memiliki `MutUnsafeUntrackedOrigin` yang tidak dilacak oleh *lifetime checker*, sehingga pengembang wajib mengurus pembebasannya secara manual.

---

## Attributes

Tabel berikut merangkum metode dan komponen utama pada siklus hidup `Pointer` di Mojo:

| Metode / Komponen | Sifat | Fungsi Utama | Catatan Penting |
| :--- | :--- | :--- | :--- |
| **`Pointer(to=val)`** | Aman | Membuat *pointer* ke nilai yang sudah ada. | Membawa *origin* dari `val`; tidak memerlukan alokasi memori. |
| **`ptr[]`** | Aman (jika terinisialisasi) | Operator *dereference* untuk membaca/mengubah *pointee*. | *Undefined behavior* jika dipakai pada memori belum terinisialisasi atau *dangling*. |
| **`alloc()`** | Aman (*handle*) | Mengalokasikan blok memori berdasarkan `Layout`. | Mengembalikan `Allocation`; gagal alokasi langsung menghentikan program. |
| **`dealloc(allocation^)`** | Aman (konsumtif) | Membebaskan blok memori milik `Allocation`/`ThinAllocation`. | **Tidak** memanggil *deinitializer* nilai di dalamnya. |
| **`unsafe_write()`** | *Unsafe* | Menginisialisasi memori belum terinisialisasi (via *move* / `copy=`). | Gunakan `^` untuk memindah kepemilikan atau `copy=` untuk menyalin. |
| **`unsafe_take_pointee()`** | *Unsafe* | Memindahkan *pointee* keluar dari lokasi memori. | Meninggalkan lokasi memori dalam status belum terinisialisasi. |
| **`unsafe_deinit_pointee()`** | *Unsafe* | Memanggil *deinitializer* pada *pointee*. | Wajib dipanggil sebelum `dealloc()` untuk tipe pemilik *resource*. |
| **`unsafe_write_move_from()`** | *Unsafe* | Memindahkan nilai dari *pointer* `src` ke `self`. | Mengasumsikan tujuan kosong; `src` menjadi belum terinisialisasi. |
| **`unsafe_offset(n)`** | *Unsafe* | Mengembalikan *pointer* baru yang digeser `n` elemen. | Mendukung nilai positif maupun negatif; tidak memutasi *pointer* asal. |

---

## Examples

Berikut adalah 5 contoh kode penerapan `Pointer` di Mojo:

### 1. Membuat dan Me-*dereference* `Pointer` Aman
```mojo
var count: Int = 0
var ptr = Pointer(to=count)  # tipe: Pointer[Int, ...]
ptr[] = 100
ptr[] += 10
print(ptr[])  # 110
```

### 2. Mengalokasikan dan Membebaskan Blok Memori (`alloc` / `dealloc`)
```mojo
from std.memory import alloc, dealloc, Layout

var allocation = alloc(Layout[Int](...))
var ptr = allocation.unsafe_ptr()
for i in range(4):
    ptr.unsafe_offset(i).unsafe_write(i)
dealloc(allocation^)
```

### 3. Menginisialisasi `String` dengan `unsafe_write()` Sebelum *Dereference*
```mojo
from std.memory import alloc

var allocation = alloc[String](...)
var str_ptr = allocation.unsafe_ptr()
# str_ptr[] = "Testing"  # Undefined behavior!
str_ptr.unsafe_write("Testing")
str_ptr[] += " pointers"  # Aman setelah diinisialisasi
```

### 4. Menyimpan dan Mengakses Banyak Nilai dengan `unsafe_offset()`
```mojo
from std.memory import Layout, alloc

var allocation = alloc(Layout[Float64](...))
var float_ptr = allocation.unsafe_ptr()
for offset in range(6):
    float_ptr.unsafe_offset(offset).unsafe_write(0.0)

float_ptr.unsafe_offset(2)[] = 3.0
for offset in range(6):
    print(float_ptr.unsafe_offset(offset)[], end=", ")
# 0.0, 0.0, 3.0, 0.0, 0.0, 0.0,
```

### 5. Menggeser dan Memajukan Pointer Secara Eksplisit
```mojo
var third_ptr = first_ptr.unsafe_offset(2)
# Karena unsafe_offset mengembalikan pointer baru, assign kembali untuk memajukan:
ptr = ptr.unsafe_offset(1)
```

---

## Security and Privacy

- **Pencegahan *Double-Free*:** Karena `dealloc()` mengonsumsi objek `Allocation` atau `ThinAllocation`, Mojo melindungi Anda dari pembebasan memori ganda secara tidak sengaja—kecuali jika Anda menggunakan `unsafe_leak()`.
- **Risiko *Undefined Behavior*:** Me-*dereference* memori yang belum diinisialisasi, mengakses *dangling pointer* setelah `dealloc()`, atau memanggil `unsafe_take_pointee()` / `unsafe_deinit_pointee()` pada memori yang kosong/invalid akan memicu *undefined behavior*.
- **Risiko Kebocoran Memori (*Memory Leak*):** Membuang *pointer* hasil `unsafe_leak()` tanpa membebaskannya, atau memanggil `dealloc()` tanpa menjalankan `unsafe_deinit_pointee()` pada *pointee* yang memiliki *resource* eksternal, akan menimbulkan kebocoran memori.

---

## Technical Summary

- `alloc()` selalu mengembalikan *pointer* non-null yang valid ke ruang memori belum terinisialisasi; kegagalan alokasi langsung menghentikan program dan tidak dapat ditangkap oleh `try/except`.
- Tanda tangan lengkap *struct* `Pointer` adalah:
  `struct Pointer[mut: Bool, //, T: AnyType, origin: Origin[mut=mut], *, address_space: AddressSpace = .generic]`
- Jika *struct* mengekspos *pointer* atau referensi internal ke luar, Anda harus mengatur parameter `origin`-nya secara tepat sebagaimana dilakukan `List`.

---

## Specifications

- **Konvensi Penamaan Unsafe:** Seluruh operasi `Pointer` yang melewati jaminan keselamatan kompilator diawali `unsafe_` atau memerlukan argumen kata kunci berawalan `unsafe_`.
- **Parameter `Layout`:** Menentukan tipe nilai, jumlah elemen yang dialokasikan, serta *alignment* memori opsional.
- **Origin Hasil `unsafe_leak()`:** Selalu bertipe `MutUnsafeUntrackedOrigin` (*mutable*, kosong, dan tidak dilacak oleh *lifetime checker*).

---

## Compatibility

- **Fitur Bahasa & Memori Mojo:** Menggunakan modul `std.memory` dan `std.memory.alloc`, serta terintegrasi dengan sistem *origin* dan *lifetime checker* Mojo.
- **Interoperabilitas Eksternal:** Mendukung penyediaan alamat memori mentah (*raw memory*) untuk antarmuka sistem tingkat rendah dan bahasa pemrograman lain.

---

## References

https://mojolang.org/docs/manual/pointers/using-pointers/
