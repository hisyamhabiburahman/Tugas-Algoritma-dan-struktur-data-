# Menggunakan pointer (Using pointers)

*Struct* `Pointer` adalah tipe *pointer* utama di Mojo untuk mereferensikan lokasi di memori secara tidak langsung. Anda dapat menggunakan *pointer* dengan banyak cara:

- Sebagai referensi tidak langsung yang aman ke nilai yang sudah dimiliki (*owned value*). (Misalnya, iterator untuk sebuah koleksi dapat menyimpan *pointer* kembali ke koleksi aslinya.)
- Sebagai *pointer* ke blok memori yang dialokasikan secara dinamis, untuk membangun struktur data ala *array*.
- Sebagai lokasi memori mentah (*raw memory location*) untuk diteruskan ke *interface* tingkat rendah atau bahasa pemrograman lain.

Sebagian dari penggunaan ini aman, tetapi yang lain—terutama yang melibatkan memori yang dialokasikan secara dinamis—bersifat *unsafe*: kode Anda, bukan kompiler, yang bertanggung jawab menggunakan memori tersebut dengan benar.

Untuk perbandingan tipe-tipe *pointer* di *standard library*, lihat **Intro to pointers**.

## Dasar-dasar pointer

`Pointer` adalah tipe yang menyimpan alamat ke memori. Anda dapat menyimpan dan mengambil nilai di memori tersebut. Tipe `Pointer` berparameter—dapat menunjuk ke tipe nilai apa pun, dan tipe nilainya ditentukan sebagai parameter. Nilai yang ditunjuk oleh *pointer* terkadang disebut *pointee*.

```mojo
var count: Int = 0
# Menunjuk ke nilai yang sudah ada
var ptr = Pointer(to=count)  # tipe ptr adalah Pointer[Int, ...]
# Memutasi nilai
ptr[] = 100
```

**Gambar 1. Pointer dan pointee** *(Sebuah variabel lokal `ptr` menunjuk ke `Pointer[Int]` yang menyimpan alamat memori.)*

Mengakses memori—untuk mengambil atau memperbarui nilai—disebut *dereferencing* *pointer*. Anda dapat me-*dereference* *pointer* dengan mengikuti nama variabel memakai sepasang tanda kurung siku kosong:

```mojo
# Perbarui nilai yang sudah diinisialisasi
ptr[] += 10
# Akses nilai yang sudah diinisialisasi
print(ptr[])
# 110
```

Dua operasi ini—membuat *pointer* ke nilai yang sudah ada dan me-*dereference* *pointer* tersebut—bersifat aman: *pointer* mempertahankan tautan kepemilikan ke nilai aslinya, sehingga Mojo dapat melacak memorinya.

Operasi lain, terutama yang melibatkan memori yang dialokasikan secara dinamis, umumnya bersifat *unsafe*, artinya kode Anda bertanggung jawab untuk:

- mengalokasikan dan men-*deallocate* memori
- mengetahui apakah lokasi memori tertentu sudah diinisialisasi atau belum
- memanggil *deinitializer* secara manual ketika *pointee* tidak lagi digunakan

Operasi *unsafe* diawali dengan `unsafe_` atau memakai argumen kata kunci yang diawali `unsafe_`.

## Siklus hidup pointer (Lifecycle of a pointer)

Pada waktu tertentu, nilai *pointer* bisa berada di salah satu dari beberapa status: belum diinisialisasi, *dangling*, atau menunjuk ke lokasi memori valid yang sudah atau belum diinisialisasi:

- **Belum diinisialisasi (*Uninitialized*).** Sama seperti variabel lainnya, variabel bertipe `Pointer` dapat dideklarasikan tetapi belum diinisialisasi.

  ```mojo
  var ptr: Pointer[Int, MutUnsafeUntrackedOrigin]
  ```

- **Menunjuk ke memori yang dialokasikan tetapi belum diinisialisasi.** Fungsi `alloc()` mengalokasikan blok memori dengan ruang untuk jumlah elemen yang ditentukan dari tipe *pointee*, dan `Allocation.unsafe_ptr()` mengembalikan *pointer* ke memori tersebut.

  ```mojo
  from std.memory import alloc, Layout

  var allocation = alloc(Layout[Int].single())
  var ptr = allocation.unsafe_ptr()
  ```

  Mencoba me-*dereference* *pointer* ke memori yang belum diinisialisasi menyebabkan *undefined behavior*.

- **Menunjuk ke memori yang sudah diinisialisasi.** Anda dapat menginisialisasi *pointer* yang teralokasi dan belum diinisialisasi dengan memindahkan (*move*) atau menyalin (*copy*) nilai ke memori tersebut, atau mengonstruksi *pointer* ke nilai yang sudah ada lewat argumen kata kunci `to`.

  ```mojo
  ptr.unsafe_write(value^)
  # atau
  ptr.unsafe_write(copy=value)
  # atau
  var ptr = Pointer(to=value)
  ```

  Setelah nilainya diinisialisasi, Anda dapat membaca atau memutasinya dengan sintaks *dereference*:

  ```mojo
  var oldValue = ptr[]
  ptr[] = newValue
  ```

- ***Dangling*.** Ketika Anda membebaskan memori yang dialokasikan oleh *pointer*, Anda tersisa dengan *dangling pointer*. Alamatnya masih menunjuk ke lokasi sebelumnya, tetapi memori tersebut tidak lagi dialokasikan untuk *pointer* ini. Mencoba me-*dereference* *pointer* atau memanggil metode yang mengakses lokasi memori tersebut menyebabkan *undefined behavior*.

  ```mojo
  dealloc(allocation^)
  ```

**Gambar 2. Siklus hidup Pointer** *(Diagram status dengan empat status: deklarasi awal, memori teralokasi belum terinisialisasi, memori terinisialisasi, dan dangling setelah dealloc.)*

## Mengalokasikan memori

Gunakan modul `std.memory.alloc` untuk mengalokasikan dan men-*deallocate* memori. Untuk mengalokasikan memori, Anda perlu menyediakan *layout* yang menentukan:

- tipe nilai yang akan disimpan (misalnya `Int`)
- jumlah nilai yang dialokasikan ruangnya
- *alignment* memori opsional untuk alokasi tersebut

Fungsi `alloc()` mengembalikan `Allocation`, sebuah *handle* yang dihancurkan secara eksplisit dan menyimpan *unsafe pointer* ke memori teralokasi beserta *layout* yang dipakai. Gunakan `dealloc()` untuk membebaskan alokasi dan memorinya:

```mojo
from std.memory import alloc, dealloc, Layout

var allocation = alloc(Layout[Int](...))
# Gunakan alokasi
var ptr = allocation.unsafe_ptr()
for i in range(4):
    ptr.unsafe_offset(i).unsafe_write(i)
# Lepaskan alokasi
dealloc(allocation^)
```

Anda juga dapat menulis alokasi di atas sebagai `alloc[Int](...)`.

Karena `Allocation` adalah tipe yang dihancurkan secara eksplisit, Anda harus men-*deallocate*-nya sebelum keluar dari *scope*. Kegagalan alokasi menghentikan program; Anda tidak bisa menangkap kegagalan ini dengan blok `try/except`. Fungsi `alloc()` selalu mengembalikan alokasi dengan *pointer* valid non-null ke ruang yang dialokasikan, dan ruang tersebut belum diinisialisasi.

## Menginisialisasi pointee

Untuk menginisialisasi memori teralokasi, `Pointer` menyediakan metode `unsafe_write()`, yang menulis nilai ke lokasi memori *pointer*:

```mojo
str_ptr.unsafe_write(my_string^)
```

Untuk mentransfer kepemilikan nilai, gunakan *transfer sigil* (`^`) kecuali nilainya *unowned* (seperti baru dikonstruksi atau baru disalin):

```mojo
str_ptr.unsafe_write("Owned string")
```

Untuk menyalin nilai ke lokasi memori *pointer* alih-alih memindahkannya, teruskan sebagai argumen kata kunci `copy`:

```mojo
ptr.unsafe_write(copy=my_value)
```

Sebagai alternatif, Anda bisa mendapatkan *pointer* ke nilai yang sudah ada dengan memanggil inisialisasi `Pointer` memakai argumen kata kunci `to`:

```mojo
var counter: Int = 5
var ptr = Pointer(to=counter)
```

Perhatikan bahwa saat memanggil `Pointer(to=value)`, Anda tidak perlu mengalokasikan memori karena Anda menunjuk ke nilai yang sudah ada.

## Me-dereference pointer

Gunakan operator *dereference* `[]` untuk mengakses nilai yang tersimpan pada *pointer* (*pointee*):

```mojo
# Baca dari pointee
print(ptr[])
# Mutasi pointee
ptr[] = 0
# 5
```

Jika Anda mengalokasikan ruang untuk banyak nilai, geser *pointer* dengan `unsafe_offset()`, lalu *dereference* untuk mengakses nilainya:

```mojo
ptr.unsafe_offset(3)[] = 0
```

Anda tidak dapat memakai operator *dereference* secara aman pada memori yang belum diinisialisasi, bahkan untuk menginisialisasi *pointee*, karena *assignment* ke *pointer* yang di-*dereference* memanggil metode siklus hidup pada *pointee* yang ada (seperti *deinitializer*, *move initializer*, atau *copy initializer*):

```mojo
from std.memory import alloc

var allocation = alloc[String](...)
var str_ptr = allocation.unsafe_ptr()
# str_ptr[] = "Testing"  # Undefined behavior!
str_ptr.unsafe_write("Testing")
str_ptr[] += " pointers"  # Berhasil sekarang
```

## Menghancurkan atau menghapus nilai

- Metode `unsafe_take_pointee()` memindahkan *pointee* dari lokasi memori yang ditunjuk `ptr` (pemindahan yang mengonsumsi nilai). Ini memanggil *move initializer* pada nilai tujuan dan meninggalkan lokasi memori dalam keadaan belum diinisialisasi.
- Metode `unsafe_deinit_pointee()` memanggil *deinitializer* pada *pointee*, dan meninggalkan lokasi memori yang ditunjuk `ptr` dalam keadaan belum diinisialisasi.

Keduanya mensyaratkan *pointer* non-null dan lokasi memori berisi nilai valid yang sudah diinisialisasi sesuai tipe *pointee*; jika tidak, terjadi *undefined behavior*.

Memanggil `unsafe_write_move_from(self, src)` memindahkan nilai yang ditunjuk `src` ke lokasi memori yang ditunjuk `self`. Setelah operasi ini, kepemilikan berpindah dari `src` ke `self` dan memori di `src` menjadi belum diinisialisasi: jangan baca atau panggil *deinitializer* padanya. Untuk membuatnya valid lagi, inisialisasi dengan nilai baru memakai salah satu operasi `unsafe_write*()`. Mojo mengasumsikan memori tujuan belum diinisialisasi dan tidak menghancurkan isi lama sebelum menulis dari `src`.

## Membebaskan memori

Memanggil `dealloc()` pada sebuah alokasi membebaskan memori yang dialokasikan, tetapi **tidak** memanggil *deinitializer* pada nilai apa pun yang tersimpan di dalamnya. Anda harus melakukannya secara eksplisit (misalnya lewat `unsafe_deinit_pointee()`).

Membuang *pointer* tanpa membebaskan memori terkait dapat menyebabkan *memory leak*. Karena men-*deallocate* `Allocation` atau `ThinAllocation` mengonsumsi alokasi tersebut, Anda terlindungi dari membebaskan alokasi dua kali—kecuali jika memakai `unsafe_leak()`. Setelah memori dibebaskan, Anda tersisa dengan *dangling pointer*; akses apa pun padanya menyebabkan *undefined behavior*.

## Menyimpan banyak nilai

Seperti disebutkan pada **Mengalokasikan memori**, Anda dapat memakai `Pointer` untuk mengalokasikan memori bagi banyak nilai dalam satu blok *contiguous*. Metode `unsafe_offset()` mengembalikan *pointer* baru yang digeser sejumlah nilai dari *pointer* asal:

```mojo
var third_ptr = first_ptr.unsafe_offset(2)
```

*Offset* juga bisa negatif untuk bergerak mundur di dalam blok. Karena `unsafe_offset()` mengembalikan *pointer* baru alih-alih mengubah yang asli, *assign* hasilnya kembali ke variabel untuk memajukannya:

```mojo
# Majukan pointer satu elemen:
ptr = ptr.unsafe_offset(1)
```

**Gambar 3. Offset pointer** *(Empat lokasi memori berurutan pada alamat `0x..101` hingga `0x..104`.)*

Contoh kode berikut mengalokasikan memori untuk menyimpan 6 nilai `Float64` dan menginisialisasi semuanya ke nol:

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

## Pointer dan origin

*Struct* `Pointer` memiliki parameter `origin` untuk melacak asal memori yang ditunjuknya. Tanda tangan parameter lengkapnya:

```mojo
struct Pointer[
    mut: Bool,
    //,
    T: AnyType,
    origin: Origin[mut=mut],
    *,
    address_space: AddressSpace = .generic,
]
```

Untuk *pointer* yang diinisialisasi dengan argumen kata kunci `to`, *origin* diinferensikan dari *origin* *pointee*-nya:

```mojo
var s = "Testing"
var s_ptr = Pointer(to=s)
```

Saat Anda mengambil kepemilikan alokasi dengan `unsafe_leak()`, *pointer* yang dikembalikan memiliki nilai *origin* `MutUnsafeUntrackedOrigin`—*mutable* dan kosong, tidak menjaga nilai Mojo tetap hidup, dan tidak dilacak oleh *lifetime checker* Mojo sehingga Anda bertanggung jawab membebaskannya.

Jika Anda memakai *pointer* di dalam implementasi *struct* dan tidak mengeksposnya ke luar *struct*, biasanya Anda tidak perlu khawatir soal *origin*. Namun jika *struct* mengekspos *pointer* atau referensi ke memori tersebut, Anda perlu mengatur *origin* dengan tepat (seperti yang dilakukan `List`).
