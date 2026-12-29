---
date: 2026-12-29
title: Metaprogramming - Materialization
group: Metaprogramming
sorts: 7
terms:
  - materialization
  - materialize
  - global_constant
  - comptime
  - ImplicitlyCopyable
owner: hisyammm-coder
description: Panduan materialisasi nilai compile-time saat run time di Mojo, termasuk materialize[](), global_constant(), dan comptime sub-expression.
---

# Materialisasi Nilai Compile-Time saat Run Time (Materializing Compile-Time Values at Run Time)

## General

*Metaprogramming* pada waktu kompilasi (*compile-time*) di Mojo memudahkan perhitungan nilai lebih awal untuk digunakan nanti[cite: 4]. Proses menghadirkan nilai *compile-time* agar tersedia ketika program berjalan (*run time*) dikenal sebagai **materialisasi** (*materialization*)[cite: 4]. Bagi tipe data yang dapat disalin secara sederhana (*trivial*), kompiler cukup menyisipkan nilainya langsung ke dalam program hasil kompilasi di setiap lokasi pemakaian[cite: 4].

Namun, Mojo juga mendukung pembuatan instans dari tipe kompleks saat *compile time*—termasuk tipe yang mengalokasikan memori *heap* secara dinamis seperti `List` dan `Dict`[cite: 4]. Penggunaan ulang nilai kompleks tersebut saat *run time* memicu pertanyaan terkait lokasi alokasi memori, kepemilikan nilai, hingga kapan memori tersebut dibebaskan[cite: 4].

### Materialisasi Implisit vs. Eksplisit
Saat nilai *comptime* dipakai di konteks *run time*, nilainya disalin ke variabel *run time*[cite: 4]. Tipe yang memenuhi `ImplicitlyCopyable` (seperti `Int` atau `Bool`) dapat dimaterialisasi secara implisit[cite: 4]. Sebaliknya, tipe yang tidak mendukung penyalinan implisit (seperti `List[Int]`) wajib dimaterialisasi secara eksplisit menggunakan `materialize[]()`[cite: 4]. Hal ini sengaja dirancang agar pengembang memegang kendali penuh atas kapan alokasi *heap* terjadi—misalnya memindahkan panggilan `materialize[]()` ke luar *loop* agar tidak terus-menerus mengalokasikan dan membebaskan memori di tiap iterasi[cite: 4].

### Tabel Lookup Global (`global_constant()`)
Untuk kode yang sensitif terhadap performa, fungsi `global_constant()` (dari `std.builtin.globals`) dapat menyimpan nilai *compile-time* ke penyimpanan konstanta global statis sehingga dapat diakses tanpa materialisasi berulang[cite: 4]. Fitur ini bekerja untuk tipe yang *self-contained* (tidak memuat *pointer* ke lokasi memori lain), sehingga sangat cocok digunakan bersama `Array`[cite: 4]. Pengikatannya harus memakai `ref` agar tidak memicu penyalinan tak sengaja[cite: 4].

### Mengendalikan Evaluasi dengan `comptime` Sub-Expression
Jika Anda hanya membutuhkan hasil perhitungan ringan dari koleksi *compile-time* (seperti panjang sebuah `List`), bungkus ekspresinya menggunakan *comptime sub-expression* (`comptime (len(primes))`)[cite: 4]. Dengan begitu, Mojo mengevaluasi pemanggilan tersebut saat *compile time* dan hanya mematerialisasi angka `Int` hasilnya, bukan seluruh koleksi[cite: 4].

### Materialisasi Literal
Nilai literal (seperti `StringLiteral` dan literal numerik) dimaterialisasi secara otomatis oleh kompiler ke padanan *run time*-nya[cite: 4]. Tanpa anotasi tipe eksplisit, Mojo secara *default* mematerialisasi `StringLiteral` menjadi `String` (meskipun `StaticString` juga dapat dibentuk secara implisit)[cite: 4].

---

## Attributes

Tabel berikut merangkum mekanisme materialisasi dan penyimpanan nilai *compile-time* di Mojo:

| Mekanisme | Tipe yang Didukung | Cara Pemanggilan / Pengikatan | Catatan Performa & Perilaku |
| :--- | :--- | :--- | :--- |
| **Materialisasi Implisit** | Tipe `ImplicitlyCopyable` (`Int`, `Bool`, dll.) | `var runtime_val = comptime_val` | Otomatis disisipkan oleh kompiler tanpa biaya alokasi dinamis. |
| **Materialisasi Eksplisit** | Tipe non-`ImplicitlyCopyable` (`List`, `Dict`) | `var x = materialize[comptime_val]()` | Mengalokasikan memori *heap* dan menyalin elemen saat dipanggil; letakkan di luar *loop*. |
| **Tabel Lookup Global** | Tipe *self-contained* tanpa *pointer* (mis. `Array`) | `ref table = global_constant[numbers]()` | Disimpan di memori konstanta statis; wajib diikat dengan `ref` (bukan `var`). |
| **Comptime Sub-Expression** | Ekspresi yang menghasilkan nilai ringan | `comptime (ekspresi())` | Mengevaluasi ekspresi saat *compile time* dan hanya mematerialisasi hasil akhirnya. |
| **Materialisasi Literal** | `StringLiteral`, literal numerik | `var s = str_literal` atau `var s: StaticString = str_literal` | Otomatis; `StringLiteral` menjadi `String` secara *default* tanpa anotasi tipe[cite: 4]. |

---

## Examples

Berikut adalah 5 contoh kode penerapan materialisasi nilai *compile-time* di Mojo[cite: 4]:

### 1. Materialisasi Implisit pada Tipe Trivial (`Int`)
```mojo
comptime comptime_value = 1000
var runtime_value = comptime_value
```

### 2. Materialisasi Eksplisit yang Efisien di Luar Loop (`materialize[]()`)
```mojo
def lookup_fn(count: Int):
    comptime list_of_values: List[Int] = [1, 3, 5, 7]
    var list = materialize[list_of_values]()
    for i in range(count):
        var idx = dynamic_function(i)
        var lookup = list[idx]
        process(lookup)
    # list yang dimaterialisasi dihancurkan setelah loop selesai
```

### 3. Tabel Lookup Statis dengan `global_constant()` dan `Array`
```mojo
from std.builtin.globals import global_constant

def use_lookup(idx: Int) -> Int64:
    comptime numbers: Array[Int64, 10] = [
        1, 3, 14, 34, 63, 101, 148, 204, 269, 343
    ]
    ref lookup_table = global_constant[numbers]()
    if idx >= len(lookup_table):
        return 0
    return lookup_table[idx]

def main():
    print(use_lookup(3))
```

### 4. Menghindari Materialisasi Koleksi dengan `comptime` Sub-Expression
```mojo
def scaled_count(x: Int) -> Int:
    comptime primes: List[Int] = [2, 3, 5, 7, 11, 13]
    # Hanya mematerialisasi Int hasil len(primes), bukan seluruh List
    var total = x * comptime (len(primes))
    return total
```

### 5. Materialisasi Otomatis `StringLiteral`
```mojo
comptime str_literal = "Hello"  # bertipe StringLiteral saat compile time
var str = str_literal           # menjadi String saat run time (default)
var static_str: StaticString = str_literal  # atau menjadi StaticString
```

---

## Security and Privacy

- **Manajemen Memori & Efisiensi Resource:** Mewajibkan `materialize[]()` untuk tipe non-`ImplicitlyCopyable` mencegah terjadinya alokasi dan dealokasi *heap* yang tersembunyi serta berulang di dalam *loop*. Pengikatan `ref` pada `global_constant()` juga mencegah penyalinan memori yang tidak diinginkan dan menjaga akses bersifat *immutable*[cite: 4].

---

## Technical Summary

- Memanggil `len(primes)` secara langsung pada *run time* akan gagal dikompilasi karena menuntut salinan *run time* dari `List[Int]`. Membungkusnya dengan `comptime (len(primes))` mengalihkan evaluasi ke waktu kompilasi sehingga hanya nilai `Int` yang dimaterialisasi[cite: 4].
- `global_constant()` menyalin data *array* ke memori konstanta statis sehingga kode *run time* langsung menerima referensi *immutable* tanpa logika pembentukan *array* dinamis[cite: 4].

---

## Specifications

- **Keterbatasan `global_constant()`:** Saat ini hanya mendukung nilai yang *self-contained* dan bebas dari *pointer* internal (seperti `Array`); tidak dapat digunakan pada `List` maupun `Dict`[cite: 4].
- **Aturan Pengikatan `global_constant()`:** Wajib menggunakan `ref` (penggunaan `var` akan gagal kompilasi karena `Array` tidak mendukung penyalinan implisit)[cite: 4].
- **Default Materialisasi Literal:** Tanpa anotasi tipe, `StringLiteral` selalu dimaterialisasi menjadi `String`[cite: 4].

---

## Compatibility

- **Fitur Bahasa Mojo:** Bekerja terpadu dengan mekanisme *trait* `ImplicitlyCopyable`, blok `comptime`, *array* statis (`Array`), koleksi dinamis (`List`, `Dict`), dan modul `std.builtin.globals`[cite: 4].

---

## References

https://mojolang.org/docs/manual/metaprogramming/materialization/
