---
date: 2026-12-29
title: Metaprogramming - Reflection
group: Metaprogramming
sorts: 7
terms:
  - reflection
  - reflect
  - field_offset
  - call_location
  - type_of
  - origin_of
owner: hisyammm-coder
description: Panduan refleksi waktu kompilasi di Mojo, termasuk reflect[T], field_offset, call_location, dan contoh kode.
---

# Refleksi (Reflection)

> **Peringatan**
>
> Fitur refleksi di Mojo baru saja diperkenalkan dan saat ini masih dalam tahap pengembangan (belum lengkap). Sejumlah kapabilitasnya masih terbatas, belum sepenuhnya stabil, atau belum terbuka seluruhnya melalui antarmuka bahasa. Seluruh contoh di halaman ini mengikuti kondisi bahasa saat dokumentasi diterbitkan dan berpotensi berubah seiring pematangan fitur[cite: 6].

## General

Refleksi (*reflection*) memungkinkan Anda menulis kode yang dapat memeriksa strukturnya sendiri pada waktu kompilasi (*compile time*) serta mengambil informasi mengenai suatu tipe[cite: 6]. Dengan kemampuan ini, Anda dapat membangun fitur seperti validasi struktural, perbandingan otomatis, serialisasi, asersi yang lebih aman, hingga pesan kesalahan yang lebih informatif tanpa perlu menulis detail secara *hardcode* untuk setiap tipe[cite: 6].

### Mengapa Refleksi Penting?
Refleksi merupakan salah satu kapabilitas *compile-time* Mojo yang sangat efisien[cite: 6]. Anda cukup mendeklarasikan sebuah *struct* dan membuatnya memenuhi *trait* seperti `Equatable`, `Hashable`, atau `Writable`; Mojo otomatis memeriksa setiap *field* saat kompilasi dan membangkitkan kode perbandingan, *hashing*, maupun pencetakan tanpa *boilerplate* ataupun *operator overload*[cite: 6]. Seluruh proses berlangsung saat kompilasi sehingga tidak menimbulkan biaya *runtime*[cite: 6].

### Memeriksa Struktur Tipe dengan `reflect[T]`
Untuk mengkueri tipe pada *compile time*, gunakan alias bawaan `reflect[T]` (yang merujuk pada `Reflected[T]`)[cite: 6]. Anda dapat mengambil nama tipe, jumlah *field*, nama setiap *field*, dan tipe datanya, lalu mengiterasinya memakai `comptime for`[cite: 6].
- Nama tipe akan menampilkan parameter yang telah diterapkan beserta *path* modulnya (sebagian tipe inti seperti `Int`, `Float64`, `Bool`, `String`, dan `List` tampil tanpa *path*, sedangkan `Dict`, `Optional`, dan `Set` menampilkan *path* lengkap)[cite: 6].
- Jika hanya memerlukan nama dasar tanpa parameter maupun *path*, gunakan `base_name()`[cite: 6].
- Untuk mengambil satu *field* spesifik pada tipe konkret, akses langsung berdasarkan nama melalui `reflect[T].field["nama"]`[cite: 6]. Untuk tipe berparameter, gunakan iterasi berbasis indeks[cite: 6].

### Penggunaan bersama Traits dan Utilitas Tingkat Rendah
Refleksi bekerja sangat efektif di dalam *trait* dengan metode bawaan (*provided methods*), sehingga perilaku yang ditulis sekali dapat langsung dinikmati oleh setiap *struct* yang memenuhi *trait* tersebut menggunakan `Self`[cite: 6]. Selain itu, Mojo menyediakan utilitas untuk mengecek tata letak memori (`field_offset()`), tipe ekspresi (`type_of(x)`), *origin* atau *lifetime* referensi (`origin_of(x)`), lokasi kode sumber (`call_location()` dan `source_location()`), serta nama fungsi (`get_function_name` dan `get_linkage_name`)[cite: 6].

---

## Attributes

Tabel berikut merangkum API refleksi, utilitas tipe, dan fungsi lokasi kode sumber di Mojo:

| API / Utilitas | Asal Modul | Fungsi Utama | Catatan Penting |
| :--- | :--- | :--- | :--- |
| **`reflect[T]`** | Bawaan (*builtin*) | Alias untuk `Reflected[T]`; mengkueri `name()`, `base_name()`, `field_count()`, `field_names()`, `field_types()`, dan `field["nama"]`. | Pencarian berbasis nama wajib memakai tipe konkret; tipe berparameter memakai indeks. |
| **`reflect[T].field_ref[idx]`** | Bawaan (*builtin*) | Mengakses referensi ke *field* berdasarkan indeks pada *compile time*. | Berguna untuk perbandingan (`diff_fields`) atau penyalinan otomatis di dalam *trait*. |
| **`reflect[T].field_offset`** | Bawaan (*builtin*) | Mengembalikan *byte offset* suatu *field* (menerima `name=` atau `index=`). | Memperhitungkan *alignment padding* untuk serialisasi *zero-copy* atau *interop* C. |
| **`type_of(x)`** | Bawaan (tanpa impor) | Mengambil tipe dari sebuah ekspresi untuk dipakai pada posisi parameter. | Bekerja sepenuhnya pada *compile time*. |
| **`origin_of(x)`** | Bawaan (tanpa impor) | Menangkap *origin* (*lifetime* dan mutabilitas) dari sebuah referensi. | Mengikat masa hidup referensi kembalian ke inputnya. |
| **`call_location()`** | `std.reflection` | Mengembalikan lokasi kode sumber milik pemanggil (*call site*). | Bungkus fungsi dengan `@inline(.always)` atau `@inline(.nodebug)` agar akurat. |
| **`source_location()`** | `std.reflection` | Mengembalikan lokasi tempat fungsi tersebut dipanggil. | Kurang ideal untuk pesan asersi karena tidak menunjuk ke pemanggil. |
| **`get_function_name[f]()`** | `std.reflection` | Mengambil nama fungsi sesuai penulisan di kode sumber. | Menerima fungsi sebagai nilai parameter pada *compile time*. |
| **`get_linkage_name[f]()`** | `std.reflection` | Mengambil nama simbol fungsi hasil *mangling* untuk *linker*. | Berguna untuk *logging*, *tracing*, atau *dispatch*. |[cite: 6]

---

## Examples

Berikut adalah 5 contoh kode penerapan refleksi dan utilitas tipe di Mojo[cite: 6]:

### 1. Memeriksa Struktur Tipe dengan `reflect[T]` (`show_type`)
```mojo
def show_type[T: AnyType]():
    comptime type_name = reflect[T].name()
    comptime field_count = reflect[T].field_count()
    comptime field_names = reflect[T].field_names()
    comptime field_types = reflect[T].field_types()
    print("struct", type_name)
    comptime for idx in range(field_count):
        comptime field_name = field_names[idx]
        comptime field_type = reflect[field_types[idx]].name()
        var intro = "├──" if idx < (field_count - 1) else "└──"
        print(intro, " var ", field_name, ": ", field_type, sep="")

@fieldwise_init
struct MyStruct:
    var x: String
    var y: Optional[Int]

def main():
    show_type[MyStruct]()
    print(reflect[List[Int]].base_name())  # List
```

### 2. Mendeteksi Perubahan Tingkat Field (`diff_fields`)
```mojo
def diff_fields[T: AnyType](a: T, b: T) -> List[String]:
    comptime names = reflect[T].field_names()
    comptime types = reflect[T].field_types()
    var diffs = List[String]()
    comptime for idx in range(reflect[T].field_count()):
        comptime if conforms_to(types[idx], Equatable):
            ref a_val = reflect[T].field_ref[idx](a)
            ref b_val = reflect[T].field_ref[idx](b)
            if a_val != b_val:
                diffs.append(String(comptime (names[idx])))
    return diffs^

@fieldwise_init
struct Config(Equatable):
    var host: String
    var port: Int
    var verbose: Bool
    var timeout: Float64
```

### 3. Metode Bawaan pada Trait (`MakeCopyable`)
```mojo
trait MakeCopyable:
    def copy_to(self, mut other: Self):
        comptime field_count = reflect[Self].field_count()
        comptime field_types = reflect[Self].field_types()
        comptime Usable = Copyable & Deinitable
        comptime for idx in range(field_count):
            comptime field_type = field_types[idx]
            comptime if conforms_to(field_type, Usable):
                reflect[Self].field_ref[idx](other) = reflect[Self].field_ref[
                    idx
                ](self).copy()
```

### 4. Memeriksa Tata Letak Memori dan Byte Offset (`field_offset`)
```mojo
struct Packet:
    var flags: UInt8
    var id: UInt32
    var payload: UInt64

def show_layout[T: AnyType]():
    var names = materialize[reflect[T].field_names()]()
    comptime for i in range(reflect[T].field_count()):
        comptime off = reflect[T].field_offset[index=i]()
        print(names[i], "at byte", off)

def main():
    show_layout[Packet]()
    # flags at byte 0
    # id at byte 4 (alignment padding: 3 bytes)
    # payload at byte 8
```

### 5. Melaporkan Lokasi Pemanggil pada Asersi (`call_location`)
```mojo
from std.reflection import call_location

@inline(.always)
def require(cond: Bool, msg: String = "requirement failed") raises:
    if not cond:
        raise Error(call_location().prefix(msg))

def main() raises:
    var x = 5
    require(x > 10, "x must be > 10")
    # Error: At /path/to/file.mojo:10:5: x must be > 10
```

---

## Security and Privacy

- **Asersi dan Audit Lebih Aman:** Kemampuan memeriksa struktur *struct* saat kompilasi (`diff_fields`) dan melaporkan lokasi pemanggilan secara presisi (`call_location()`) memperkuat validasi input, pengujian, serta pencatatan *audit log* tanpa risiko kebocoran data akibat salah *hardcode*.
- **Pencegahan Referensi Dangling:** Utilitas `origin_of(x)` memastikan referensi yang dikembalikan suatu fungsi selalu terikat pada *lifetime* inputnya sehingga kompiler mencegah penggunaan referensi setelah nilai aslinya dihancurkan[cite: 6].

---

## Technical Summary

- Seluruh iterasi `comptime for` dan kueri `reflect[T]` diselesaikan di waktu kompilasi; pada saat *runtime*, hanya instruksi akhir (seperti pemanggilan `print()`) yang dieksekusi sehingga menghasilkan performa setara kode yang ditulis manual.
- Alias tipe diselesaikan ke tipe dasarnya saat direfleksikan—sebagai contoh, `Int` dan `Float64` muncul sebagai representasi vektor `SIMD` satu elemen.
- `field_offset()` memperhitungkan *alignment padding* secara otomatis (misalnya 3 byte *padding* antara `UInt8` pada byte 0 dan `UInt32` pada byte 4)[cite: 6].

---

## Specifications

- **Syarat `call_location()`:** Fungsi pembungkus wajib diberi dekorator `@inline(.always)` atau `@inline(.nodebug)` agar lokasi pemanggil selalu terlapor akurat. Parameter opsional `inline_count` (bawaan `1`) dapat dinaikkan jika perlu melewati beberapa lapisan fungsi yang seluruhnya di-*inline*.
- **Akses Field Berdasarkan Nama:** `reflect[T].field["nama"]` hanya dapat digunakan pada tipe konkret; gunakan iterasi berbasis indeks untuk tipe generik/berparameter[cite: 6].

---

## Compatibility

- **Interoperabilitas C & Serialisasi:** `field_offset()` dirancang untuk membantu verifikasi tata letak memori pada skenario serialisasi *zero-copy* dan interoperabilitas dengan struktur data C.
- **Ekosistem Trait Mojo:** Terintegrasi penuh dengan *trait* bawaan seperti `Equatable`, `Hashable`, `Writable`, `Copyable`, `Deinitable`, dan `Defaultable`, serta dukungan `conforms_to()`.
- **Stabilitas API:** Karena fitur masih dalam pengembangan, format output nama tipe yang diselesaikan kompiler maupun antarmuka paket *reflection* dapat berubah pada rilis Mojo mendatang[cite: 6].

---

## References

https://mojolang.org/docs/manual/metaprogramming/reflection/[cite: 6]
