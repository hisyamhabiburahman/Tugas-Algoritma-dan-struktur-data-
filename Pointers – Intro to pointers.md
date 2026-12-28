# Pengantar Pointer (Intro to Pointers)

## General

*Pointer* merupakan referensi tidak langsung yang menyimpan alamat memori menuju satu atau beberapa nilai. Nilai yang ditunjuk oleh sebuah *pointer* disebut *pointee*. Di dalam *standard library* Mojo, seluruh tipe *pointer* bersifat berparameter (*parameterized*), sehingga Anda dapat menentukan tipe data yang ingin ditunjuk sebagai parameter.

Untuk membaca maupun memperbarui nilai pada alamat yang ditunjuk (*dereferencing*), cukup tambahkan sepasang tanda kurung siku kosong `[]` tepat setelah nama variabel *pointer* (misalnya `ptr[] += 10`).

### Terminologi Utama Pointer
- ***Safe Pointer*:** Dirancang untuk mencegah kesalahan memori (seperti *double-free* atau *use-after-free*) selama Anda tidak memanggil API yang secara eksplisit bertanda *unsafe*.
- ***Nullable Pointer*:** Tidak ada tipe *pointer* di *standard library* Mojo yang dapat bernilai *null*. Untuk memodelkan *pointer* opsional atau kosong, bungkus menggunakan tipe `Optional` (contohnya `Optional[Pointer]` atau `Optional[OwnedPointer]`).
- ***Owning Pointer*:** *Smart pointer* yang memiliki *pointee*-nya sendiri, mengalokasikan memori saat dibuat, dan otomatis men-*deallocate* memori ketika *pointer* tersebut dihancurkan.
- **Memori Belum Diinisialisasi (*Uninitialized Memory*):** Lokasi memori yang baru dipesan dan mungkin masih menyimpan data acak. API aman melarang akses ke memori ini; hanya API *unsafe* yang dapat mengakses dan menginisialisasinya satu per satu.
- ***Copyability*:** Sebagian besar *pointer* (umumnya berukuran 64-bit) dapat disalin secara implisit. Menyalin *pointer* hanya menduplikasi alamatnya, bukan *pointee*-nya—sehingga salinan dan aslinya tetap menunjuk ke lokasi memori yang sama.

### Tiga Tipe Pointer Utama
1. **`Pointer`:** Tipe *pointer* inti Mojo yang dapat menunjuk ke satu atau beberapa lokasi memori bersebelahan (*contiguous*), termasuk memori yang belum diinisialisasi. Aman digunakan bila dibuat dari nilai yang sudah ada (`Pointer(to=some_value)`), namun juga menyediakan metode *unsafe* untuk pemrograman sistem tingkat rendah (seperti membangun `List` atau *interop* C++/Python).
2. **`OwnedPointer`:** *Smart pointer* dengan kepemilikan tunggal dan eksklusif atas satu nilai. Ia dapat dipindahkan (*moved*), tetapi tidak dapat disalin (*copied*).
3. **`ArcPointer`:** *Smart pointer* berbasis *reference-counted* yang memungkinkan kepemilikan bersama atas satu nilai. Setiap salinan menambah hitungan referensi, dan memori baru dibebaskan saat hitungan mencapai nol.

---

## Attributes

Tabel berikut membandingkan karakteristik ketiga tipe *pointer* di *standard library* Mojo:

| Karakteristik | `Pointer` | `OwnedPointer` | `ArcPointer` |
| :--- | :--- | :--- | :--- |
| **Aman (*Safe*)** | Kondisional<sup>1</sup> | Ya | Ya |
| **Alokasi Memori** | Manual lewat `alloc()` | Implisit<sup>2</sup> | Implisit<sup>2</sup> |
| **Memiliki *Pointee*** | Tidak<sup>3</sup> | Ya | Ya |
| **Dapat Disalin Implisit** | Ya | Tidak | Ya |
| ***Nullable*** | Tidak | Tidak | Tidak |
| **Menunjuk Memori Belum Diinisialisasi** | Ya | Tidak | Tidak |
| **Menunjuk Banyak Nilai (Akses ala *Array*)** | Ya | Tidak | Tidak |

*Catatan Tabel:*
1. `Pointer` memiliki metode aman maupun *unsafe* (metode *unsafe* selalu berawalan `unsafe_` atau mensyaratkan argumen kata kunci `unsafe_`).
2. `OwnedPointer` dan `ArcPointer` mengalokasikan memori secara otomatis ketika diinisialisasi dengan sebuah nilai.
3. `Pointer` menyediakan metode *unsafe* untuk menginisialisasi serta menghancurkan instans; pengelolaan *lifecycle* menjadi tanggung jawab pengembang.

---

## Examples

Berikut adalah 5 contoh kode penerapan *pointer* di Mojo:

### 1. Membuat dan Melakukan *Dereference* pada `OwnedPointer`
```mojo
from std.memory import OwnedPointer

var ptr: OwnedPointer[Int]
ptr = OwnedPointer(100)

# Perbarui nilai yang sudah diinisialisasi
ptr[] += 10
# Akses nilai yang sudah diinisialisasi
print(ptr[])  # 110
```

### 2. Membuat `Pointer` Aman dari Nilai yang Sudah Ada
```mojo
var ptr = Pointer(to=some_value)
print(ptr[])
```

### 3. Memindahkan Nilai Besar ke `OwnedPointer` (Kepemilikan Tunggal)
```mojo
from std.memory import OwnedPointer

var o_ptr = OwnedPointer(some_big_struct^)
```

### 4. Berbagi Kepemilikan Data dengan `ArcPointer`
```mojo
from std.memory import ArcPointer

var attributesDict: Dict[String, String] = {}
var attributes = ArcPointer(attributesDict^)
```

### 5. Implementasi Tipe Bersemantik Referensi Aman (`SharedDict`)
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
    print(thing2["Flip"])  # Flop
```

---

## Security and Privacy

- **Pencegahan Kesalahan Memori:** Penggunaan *safe pointer* (`OwnedPointer`, `ArcPointer`, dan `Pointer(to=...)`) mencegah risiko *double-free* serta *use-after-free*. Tidak adanya *null pointer* bawaan juga memaksa penggunaan `Optional` agar potensi ketiadaan nilai selalu diperiksa.
- **Keamanan Thread pada `ArcPointer`:** Meskipun mekanisme penghitungan referensi (*reference count*) pada `ArcPointer` bersifat *thread-safe*, operasi baca dan tulis terhadap nilai di dalamnya **tidak otomatis *thread-safe***. Pemanggil tetap wajib menyediakan sinkronisasi sendiri saat mengakses data dari banyak *thread*.
- **Kehati-hatian API `unsafe_`:** Mengakses memori yang belum diinisialisasi menggunakan metode `unsafe_` pada `Pointer` menempatkan tanggung jawab keamanan dan *lifecycle* sepenuhnya pada pengembang.

---

## Technical Summary

- Tipe *pointer* lain di Mojo membungkus `Pointer` di balik layar untuk mengakses memori *heap*.
- Saat dibuat lewat `Pointer(to=some_value)`, `Pointer` membawa informasi *origin* dari nilai yang ditunjuknya sehingga aman disimpan sebagai *field* di dalam *struct*.
- `OwnedPointer` memang tidak bisa disalin secara langsung, tetapi menyediakan *initializer* untuk menduplikasi nilai di dalamnya ke alokasi `OwnedPointer` baru yang terpisah.

---

## Specifications

- **Persyaratan Tipe `OwnedPointer`:** Nilai yang disimpan ke dalam `OwnedPointer` wajib memenuhi *trait* `Movable` atau `Copyable`.
- **Konvensi Penamaan Unsafe:** Seluruh metode *unsafe* pada `Pointer` diberi prefiks `unsafe_` atau memerlukan argumen kata kunci `unsafe_`.
- **Ukuran Salinan Pointer:** *Pointer* umumnya berukuran 64-bit dan penyalinan hanya menyalin alamat memorinya.

---

## Compatibility

- **Interoperabilitas Eksternal:** `Pointer` mendukung skenario pemrograman sistem tingkat rendah seperti membangun koleksi berperforma tinggi (`List`) serta mengirim *buffer* data ke atau dari pustaka eksternal, termasuk **C++** dan **Python**.

---

## References

https://mojolang.org/docs/manual/pointers/
