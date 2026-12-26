# Pengantar pointer (Intro to pointers)

*Pointer* adalah referensi tidak langsung ke satu atau beberapa nilai yang tersimpan di memori. *Pointer* merupakan nilai yang menyimpan alamat ke memori, serta menyediakan API untuk menyimpan dan mengambil nilai dari memori tersebut. Nilai yang ditunjuk oleh *pointer* juga dikenal sebagai *pointee*.

*Standard library* Mojo mencakup beberapa tipe *pointer* yang menyediakan kumpulan fitur berbeda. Semua tipe *pointer* ini berparameter (*parameterized*)—dapat menunjuk ke tipe nilai apa pun, dan tipe nilainya ditentukan sebagai parameter. Sebagai contoh, kode berikut membuat `OwnedPointer` yang menunjuk ke nilai `Int`:

```mojo
from std.memory import OwnedPointer

var ptr: OwnedPointer[Int]
ptr = OwnedPointer(100)
```

Variabel `ptr` memiliki nilai bertipe `OwnedPointer[Int]`. *Pointer* tersebut menunjuk ke nilai bertipe `Int`, seperti yang ditunjukkan pada **Gambar 1**.

**Gambar 1. Pointer dan pointee** *(Sebuah variabel lokal `ptr` menunjuk ke `OwnedPointer[Int]`, yang menunjuk ke nilai `Int`.)*

Mengakses memori—untuk mengambil atau memperbarui nilai—disebut *dereferencing* *pointer*. Anda dapat me-*dereference* *pointer* dengan mengikuti nama variabel menggunakan sepasang tanda kurung siku kosong:

```mojo
# Perbarui nilai yang sudah diinisialisasi
ptr[] += 10
# Akses nilai yang sudah diinisialisasi
print(ptr[])
```

## Terminologi pointer

Sebelum masuk ke tipe-tipe *pointer*, berikut beberapa istilah yang akan Anda temui. Sebagian mungkin sudah familiar bagi Anda:

- ***Safe pointer*:** Dirancang untuk mencegah *error* memori. Selama Anda tidak memakai salah satu API yang secara khusus ditandai *unsafe*, Anda dapat menggunakan *pointer* ini tanpa perlu khawatir soal masalah memori seperti *double-free* atau *use-after-free*.
- ***Nullable pointer*:** Beberapa bahasa memakai nilai sentinel untuk merepresentasikan *pointer* yang tidak menunjuk ke apa pun (*"null pointer"*). Tidak ada tipe *pointer* di *standard library* Mojo yang bersifat *nullable*. Untuk memodelkan *pointer* yang bisa kosong, gunakan tipe `Optional`. Misalnya, `Optional[Pointer]` atau `Optional[OwnedPointer]`.
- ***Owning pointer*:** Memiliki *pointee*-nya sendiri, yang berarti nilai yang ditunjuk dapat di-*deallocate* saat *pointer*-nya sendiri dihancurkan. *Owning pointer* (atau *smart pointer*) bertanggung jawab mengalokasikan dan men-*deallocate* memori untuk menampung *pointee*-nya. *Non-owning pointer* dapat menunjuk ke nilai yang dimiliki di tempat lain, atau menunjuk ke memori yang dialokasikan secara dinamis.
- **Memori yang belum diinisialisasi (*uninitialized memory*):** Merujuk ke lokasi memori yang belum diinisialisasi dengan nilai, sehingga mungkin berisi data acak. Memori yang baru dialokasikan bersifat belum diinisialisasi. API *pointer* yang aman tidak mengizinkan Anda mengakses memori yang belum diinisialisasi. API *unsafe* dapat mengakses blok lokasi memori yang belum diinisialisasi lalu menginisialisasinya satu per satu. Kemampuan mengakses memori yang belum diinisialisasi secara definisi bersifat *unsafe*.
- ***Copyability*:** Banyak tipe *pointer* dapat disalin secara implisit (misalnya dengan meng-*assign* nilai ke variabel):

  ```mojo
  var copied_ptr = ptr
  ```

  *Pointer* itu sendiri adalah data berukuran kecil untuk disalin (umumnya 64 bit), dan menyalin *pointer* tidak menyalin *pointee*-nya—baik *pointer* asli maupun salinannya menunjuk ke lokasi memori dan nilai yang sama.

## Tipe-tipe pointer

*Standard library* Mojo mencakup beberapa tipe *pointer* dengan karakteristik berbeda:

- `Pointer` adalah tipe *pointer* utama di Mojo. Tipe ini menunjuk ke satu atau beberapa lokasi memori yang bersebelahan (*contiguous*), dan dapat merujuk ke memori yang belum diinisialisasi.
- `OwnedPointer` adalah *smart pointer* yang menunjuk ke satu nilai, dan mempertahankan kepemilikan eksklusif atas nilai tersebut.
- `ArcPointer` adalah *smart pointer* berbasis *reference-counted* yang menunjuk ke nilai yang dimiliki, dengan kepemilikan yang berpotensi dibagikan ke instans `ArcPointer` lain.

**Tabel 1. Tipe-tipe pointer**

| | `Pointer` | `OwnedPointer` | `ArcPointer` |
|---|---|---|---|
| **Aman (*Safe*)** | Kondisional<sup>1</sup> | Ya | Ya |
| **Alokasi memori** | Manual lewat `alloc()` | Implisit<sup>2</sup> | Implisit<sup>2</sup> |
| **Memiliki *pointee*** | Tidak<sup>3</sup> | Ya | Ya |
| **Dapat disalin implisit** | Ya | Tidak | Ya |
| ***Nullable*** | Tidak | Tidak | Tidak |
| **Dapat menunjuk memori belum diinisialisasi** | Ya | Tidak | Tidak |
| **Dapat menunjuk banyak nilai (akses ala *array*)** | Ya | Tidak | Tidak |

1. `Pointer` memiliki metode aman maupun *unsafe*. Metode *unsafe* diberi awalan `unsafe_` (atau mensyaratkan argumen kata kunci `unsafe_`).
2. `OwnedPointer` dan `ArcPointer` mengalokasikan memori secara implisit saat Anda menginisialisasi *pointer* dengan sebuah nilai.
3. `Pointer` menyediakan metode *unsafe* untuk menginisialisasi dan menghancurkan instans dari tipe yang disimpan. Pengguna bertanggung jawab mengelola *lifecycle* nilai yang disimpan.

Bagian berikut memberikan detail lebih lanjut untuk tiap tipe *pointer*.

### Pointer

Tipe `Pointer` adalah tipe *pointer* utama di Mojo. Tipe ini dapat mengakses blok lokasi memori yang bersebelahan, yang mungkin belum diinisialisasi. Memori yang dialokasikan di *heap* diakses melalui `Pointer`; tipe *pointer* lainnya membungkus `Pointer` untuk mengakses memori *heap*.

Tipe `Pointer` aman digunakan ketika menunjuk ke nilai yang sudah ada:

```mojo
var ptr = Pointer(to=some_value)
print(ptr[])
```

Saat digunakan dengan cara ini, tipe `Pointer` membawa *origin* dari nilai yang ditunjuknya. Tipe ini dapat dipakai untuk menyimpan referensi di dalam *field* sebuah *struct*.

Tipe `Pointer` juga menyediakan sejumlah metode *unsafe* yang dapat Anda gunakan untuk mengakses memori yang dialokasikan secara dinamis, menginisialisasi serta menghancurkan nilai yang tersimpan, dan lainnya. Fitur-fitur ini berguna untuk tugas pemrograman sistem tingkat rendah, tetapi perlu digunakan dengan hati-hati. Beberapa contoh penggunaan *pointer unsafe*:

- Membangun koleksi ala *array* berperforma tinggi, seperti `List`. Satu `Pointer` dapat mengakses banyak nilai, dan memberi Anda kendali besar atas cara mengalokasikan, memakai, dan men-*deallocate* memori. Kemampuan mengakses memori yang belum diinisialisasi berarti Anda dapat melakukan *preallocate* blok memori, lalu menginisialisasi nilai secara bertahap saat ditambahkan ke koleksi.
- Berinteraksi dengan pustaka eksternal termasuk C++ dan Python. Anda dapat memakai `Pointer` untuk meneruskan *buffer* berisi data ke atau dari pustaka eksternal.

Untuk informasi lebih lanjut, lihat **Using pointers**.

### OwnedPointer

Tipe `OwnedPointer` adalah *smart pointer* yang dirancang untuk kasus di mana terdapat kepemilikan tunggal atas data yang mendasarinya. Sebuah `OwnedPointer` menunjuk ke satu item, yang diteruskan saat Anda menginisialisasi `OwnedPointer`. `OwnedPointer` mengalokasikan memori dan memindahkan (*move*) atau menyalin (*copy*) nilai tersebut ke memori yang dipesan.

```mojo
from std.memory import OwnedPointer

var o_ptr = OwnedPointer(some_big_struct^)
```

*Owned pointer* dapat menampung hampir semua tipe item, tetapi saat mengonstruksi `OwnedPointer`, item yang disimpan harus berupa `Movable` atau `Copyable`.

Karena `OwnedPointer` dirancang untuk menegakkan kepemilikan tunggal, *pointer* itu sendiri dapat dipindahkan (*moved*), tetapi tidak dapat disalin (*copied*). `OwnedPointer` memang menyediakan inisialisasi yang membuat `OwnedPointer` baru dengan menyalin nilai yang tersimpan dari `OwnedPointer` yang sudah ada. Ini menghasilkan dua *owned pointer*, masing-masing dengan alokasi terpisah dan salinan nilai tersimpannya sendiri.

### ArcPointer

`ArcPointer` adalah *smart pointer* berbasis *reference-counted*, ideal untuk *resource* bersama di mana pemilik terakhir dari suatu nilai mungkin tidak jelas. Seperti `OwnedPointer`, ia menunjuk ke satu nilai, dan mengalokasikan memori saat Anda menginisialisasi `ArcPointer` dengan sebuah nilai:

```mojo
from std.memory import ArcPointer

var attributesDict: Dict[String, String] = {}
var attributes = ArcPointer(attributesDict^)
```

Berbeda dari `OwnedPointer`, `ArcPointer` dapat disalin secara bebas. Semua instans dari `ArcPointer` tertentu berbagi *reference count*, yang bertambah setiap kali `ArcPointer` disalin dan berkurang setiap kali sebuah instans dihancurkan. Ketika *reference count* mencapai nol, nilai yang tersimpan dihancurkan dan memori yang dialokasikan dibebaskan.

Anda dapat menggunakan `ArcPointer` untuk mengimplementasikan tipe bersemantik referensi yang aman. Misalnya, pada cuplikan kode berikut `SharedDict` memakai `ArcPointer` untuk menyimpan *dictionary*. Menyalin instans `SharedDict` hanya menyalin `ArcPointer`, bukan *dictionary*-nya, yang dibagikan di antara semua salinan.

```mojo
from std.memory import ArcPointer

struct SharedDict(ImplicitlyCopyable):
    var attributes: ArcPointer[Dict[String, String]]

    def __init__(out self):
        var attributesDict: Dict[String, String] = {}
        self.attributes = ArcPointer(attributesDict^)

    def __init__(out self, *, copy: Self):
        self.attributes = copy.attributes

    def __setitem__(mut self, key: String, value: String):
        self.attributes[][key] = value

    def __getitem__(self, key: String) -> String:
        return self.attributes[].get(key, default="")

def main():
    var thing1 = SharedDict()
    var thing2 = thing1
    thing1["Flip"] = "Flop"
    print(thing2["Flip"])
```

`ArcPointer` membuat *reference count* itu sendiri *thread-safe*, tetapi operasi baca dan tulis ke nilai yang tersimpan tidak—pemanggil bertanggung jawab atas sinkronisasi.
