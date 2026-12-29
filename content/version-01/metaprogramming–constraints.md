---
date: 2026-12-29
title: Metaprogramming - Constraints
group: Metaprogramming
sorts: 7
terms:
  - where
  - comptime assert
  - constraints
  - elaboration
  - canonicalization
owner: hisyammm-coder
description: Panduan batasan where, asersi waktu kompilasi (comptime assert), pelacakan pengetahuan simbolis, dan contoh kode di Mojo.
---

# Batasan dan Asersi Comptime (Comptime Constraints and Assertions)

## General

Sistem batasan (*constraint system*) di Mojo memungkinkan pengembang menuliskan jaminan program yang lebih kuat dibandingkan sekadar sistem tipe biasa. Batasan dideklarasikan memakai kata kunci `where` sebagai prasyarat (*precondition*) untuk memanggil sebuah fungsi atau menginstansiasi *struct*. Ekspresi di dalam klausa `where` (seperti `n >= 0`) disebut **proposisi**. Kecuali pada bentuk yang sangat sederhana, Mojo tidak mengevaluasi proposisi tersebut secara literal, melainkan melacaknya secara simbolis berdasarkan daftar fakta (*knowledge*) yang diketahui benar pada *scope* saat ini.

Selain klausa `where`, Mojo juga menyediakan **asersi waktu kompilasi** (`comptime assert`). Asersi ini memeriksa sebuah proposisi saat proses kompilasi berlangsung; jika bernilai salah (*false*), kompilasi langsung digagalkan. Kedua fitur ini saling melengkapi: `where` menetapkan syarat yang wajib dibuktikan pemanggil, sedangkan `comptime assert` merupakan salah satu cara memasukkan bukti tersebut ke dalam sistem.

### Mendefinisikan Batasan dan Pesan Kesalahan Kustom
Klausa `where` dapat ditempatkan di akhir deklarasi fungsi, metode, *struct*, maupun pada daftar konformansi *trait* (*conditional trait conformance*). Satu klausa juga dapat membatasi beberapa parameter sekaligus. Apabila Anda ingin mengganti pesan kesalahan bawaan kompiler saat batasan dilanggar, tambahkan kata kunci `else` diikuti teks kesalahan kustom (contoh: `where n >= 0 else "n must be nonnegative"`).

### Memasukkan Pengetahuan (*Knowledge*) ke Sistem Batasan
Karena kompiler tidak dapat mensimulasikan semua kemungkinan nilai parameter, pemanggil harus secara eksplisit menyediakan fakta yang diketahui benar. Terdapat empat mekanisme utama untuk memasukkan pengetahuan ke *scope*:
1. **Deklarasi *struct*:** Seluruh batasan pada *struct* otomatis diketahui benar di dalam tubuh *struct* tersebut.
2. **Deklarasi fungsi:** Seluruh batasan pada fungsi otomatis diketahui benar di dalam badan fungsi.
3. **Blok `comptime if`:** Kondisi pada percabangan `if` otomatis diketahui benar di dalam blok badannya (termasuk akumulasi pengetahuan pada blok bersarang).
4. **Setelah `comptime assert`:** Kondisi yang diaserikan dianggap benar untuk seluruh kode setelah baris tersebut.

### Praktik Terbaik (*Best Practices*)
- **Saat menulis fungsi:** Gunakan tipe khusus (*dedicated type*) jika pembatasan merupakan konsep inti yang dipakai berulang. Gunakan `where` untuk prasyarat yang jelas dan dapat dibuktikan pemanggil. Gunakan `comptime assert` atau `abort()` untuk menjaga invarian internal *library*.
- **Saat memanggil fungsi:** Jika mendapat *error* *lacking evidence*, Anda bisa mempropagasi klausa `where` ke fungsi Anda sendiri, menangani kedua kemungkinan cabang secara eksplisit menggunakan `comptime if`, atau menyatakan bukti secara tegas lewat `comptime assert`.

---

## Attributes

Tabel berikut merangkum mekanisme evaluasi terbatas dan aturan utama dalam sistem batasan Mojo:

| Mekanisme / Konsep | Perilaku | Catatan Penting |
| :--- | :--- | :--- |
| **Klausa `where`** | Menetapkan prasyarat statis pada fungsi, metode, *struct*, atau *trait*. | Mendukung pesan kesalahan kustom dengan `else "pesan"`. |
| **`comptime assert`** | Menambahkan fakta ke basis pengetahuan & menguji kebenarannya saat *elaboration*. | Kompilasi gagal bila kondisi bernilai salah saat parameter aktual diketahui. |
| **Implikasi Sederhana** | `A and B` memenuhi syarat `A` maupun `B`; `A` mengimplikasikan `A or B`. | Memudahkan pembuktian tanpa mengulang bagian ekspresi yang sama. |
| **Kanonikalisasi** | Menyederhanakan ekspresi setara (mis. `x > 0` sama dengan `x >= 1`, `x + x` sama dengan `2 * x`). | Tidak berlaku untuk negasi (`not (x < 2)` dianggap berbeda) dan pemanggilan fungsi bersifat *opaque*. |
| **Fungsi *Builtin*** | Beberapa fungsi *standard library* dapat di-*inline* oleh kompiler dalam `where`. | Sifat *builtin* bisa berubah; gunakan nilai `comptime` berparameter jika ingin transparan. |
| **Context-Free Folding** | Menyederhanakan operasi primitif pada konstanta (mis. `1 + 1 == 2`, `4 % 2 == 0`). | Pada `Int`, hanya perbandingan, `+`, `-`, `*`, dan `&` yang bisa di-*fold*; `%` dan `//` tidak. |

---

## Examples

Berikut adalah 5 contoh potongan kode penerapan batasan dan asersi *comptime* di Mojo:

### 1. Batasan `where` dengan Pesan Kesalahan Kustom (`else`)
```mojo
def pow2[n: Int]() -> Int where n >= 0 else "n must be nonnegative":
    return 2**n

def main():
    print(pow2[-1]())  # Gagal kompilasi dengan catatan: "n must be nonnegative"
```

### 2. Memasukkan Pengetahuan melalui `comptime if` Bersarang
```mojo
comptime if size >= 0:
    # Basis pengetahuan: `size >= 0`
    comptime if size % 2 == 0:
        # Basis pengetahuan: `size >= 0` dan `size % 2 == 0`
        print("nonnegative and even")
    else:
        print("nonnegative and odd")
```

### 3. Implikasi Sederhana (`and`) pada Batasan Parameter
```mojo
def create_list[T: Copyable, size: Int]() -> List[T] where size >= 0:
    return List[T](...)

def create_even_list[
    T: Copyable, size: Int
]() -> List[T] where size >= 0 and (size / 2) * 2 == size:
    # Lolos type-check tanpa membuktikan `size >= 0` secara terpisah
    return create_list[T, size=size]()

def main():
    var l1 = create_even_list[Int, 4]()
    print(len(l1) % 2)  # 0
```

### 4. Menggunakan `comptime assert` untuk Memasukkan Bukti
```mojo
comptime size = hi - lo
comptime assert size >= 0, "span is guaranteed non-negative"
# Basis pengetahuan setelah asersi: `size >= 0`
return create_list[Int, size=size]()
```

### 5. Menangani Domain Input Luas dengan `comptime if`
```mojo
def create_list_from_span[lo: Int, hi: Int]() -> Optional[List[Int]]:
    comptime size = hi - lo
    comptime if size >= 0:
        return create_list[Int, size=size]()
    else:
        return None
```

---

## Security and Privacy

- **Pencegahan Kondisi Tak Valid saat Kompilasi:** Batasan `where` dan `comptime assert` memaksa *type checker* menyingkirkan nilai parameter yang tidak sah sebelum program dijalankan. Ini mencegah bug atau kondisi *error* akibat asumsi ukuran/nilai yang keliru (seperti ukuran negatif) tanpa membebani performa *runtime*.
- **Catatan Pesan Kesalahan:** Menyertakan pesan kustom pada `comptime assert` maupun `where ... else` mempermudah proses *debugging* ketika terjadi pelanggaran invarian internal *library*.

---

## Technical Summary

- Sistem batasan bekerja secara simbolis dengan memeriksa apakah himpunan proposisi yang diketahui di *call site* merupakan *superset* dari prasyarat fungsi yang dipanggil.
- Pemanggilan fungsi di dalam proposisi diperlakukan sebagai *opaque*: dua fungsi bermakna sama (misalnya `is_even(x)` dan `x % 2 == 0`) tidak dianggap cocok kecuali ditulis identik.
- Evaluasi `comptime assert` dilakukan pada tahap *elaboration*, yakni saat nilai parameter aktual telah tersedia.

---

## Specifications

- **Sintaks Batasan:** `where <proposisi>` atau `where <proposisi> else "<pesan>"`.
- **Sintaks Asersi:** `comptime assert <proposisi>, "<pesan>"`.
- **Batas *Folding* pada `Int`:** Kompiler hanya melakukan *folding* *native* untuk operator perbandingan, `+`, `-`, `*`, dan `&`. Operator `%` dan `//` pada nilai parameter `Int` (seperti `where n % 2 == 0` saat dipanggil dengan `4`) tidak dapat di-*fold* dan akan memicu kegagalan kompilasi.

---

## Compatibility

- **Fitur Bahasa Mojo:** Terintegrasi penuh dengan fungsi, metode, *struct* berparameter, *conditional trait conformance*, dan percabangan `comptime if` di Mojo.
- **Pengecualian Runtime:** Batasan tidak dapat digunakan untuk kondisi *error* yang nilainya baru diketahui saat *runtime* (seperti gagal membuka file atau indeks dinamis di luar batas); kasus tersebut tetap ditangani melalui mekanisme *error* atau *abort*.

---

## References

https://mojolang.org/docs/manual/metaprogramming/constraints/
