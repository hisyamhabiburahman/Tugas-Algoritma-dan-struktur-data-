# Materialisasi nilai compile-time saat run time (Materializing compile-time values at run time)

Metaprogramming *compile-time* di Mojo memudahkan pembuatan kalkulasi saat kompilasi untuk digunakan nanti. Proses membuat nilai *compile-time* tersedia saat *run time* disebut **materialisasi** (*materialization*). Untuk tipe yang bisa disalin secara trivial, ini bukan masalah. Kompiler cukup menyisipkan nilainya ke program terkompilasi di mana pun dibutuhkan.

```mojo
comptime threshold: Int = some_calculation()  # dihitung saat compile time
for i in range(1000):
    my_function(i, threshold)  # gunakan nilai saat runtime
```

Namun, Mojo juga memungkinkan Anda membuat instans dari tipe yang jauh lebih kompleks saat *compile-time*: tipe yang mengalokasikan memori secara dinamis, seperti `List` dan `Dict`. Menggunakan kembali nilai-nilai ini saat *run time* memunculkan beberapa pertanyaan, seperti di mana memori dialokasikan, siapa yang memiliki nilai tersebut, dan kapan nilai tersebut dihancurkan.

Halaman ini menjelaskan kapan Mojo mematerialisasi nilai, serta menyajikan beberapa teknik untuk menghindari materialisasi nilai kompleks yang tidak perlu.

## Materialisasi implisit dan eksplisit

Saat Anda menggunakan nilai *comptime* pada *run time*, Anda secara eksplisit atau implisit menyalin nilai tersebut ke variabel *run-time*:

```mojo
comptime comptime_value = 1000
var runtime_value = comptime_value
```

Proses memindahkan nilai *compile-time* ke variabel *run-time* ini disebut materialisasi. Jika nilainya bisa disalin secara implisit (*implicitly copyable*), seperti `Int` atau `Bool`, Mojo juga memperlakukannya sebagai dapat dimaterialisasi secara implisit.

Tetapi tipe yang bukan *implicitly copyable* menghadirkan tantangan lain. Pertimbangkan kode berikut:

```mojo
def lookup_fn(count: Int):
    comptime list_of_values: List[Int] = [1, 3, 5, 7]
    for i in range(count):
        # Beberapa komputasi, tidak masalah apa isinya.
        var idx = dynamic_function(i)
        # Cari nilai lain
        var lookup = list_of_values[idx]
        # Gunakan nilai tersebut
        process(lookup)
```

Kode ini terlihat wajar, tetapi mengompilasinya menghasilkan error pada baris ini:

```mojo
var lookup = list_of_values[idx]
```

Error tersebut berkaitan dengan materialisasi nilai `List[Int]` yang bukan `ImplicitlyCopyable`.

Sama seperti Mojo memaksa Anda secara eksplisit menyalin nilai yang mahal untuk disalin, Mojo memaksa Anda secara eksplisit mematerialisasi nilai yang mahal untuk dimaterialisasi, dengan memanggil fungsi `materialize()`.

Berikut kode di atas dengan penambahan materialisasi eksplisit:

```mojo
def lookup_fn(count: Int):
    comptime list_of_values: List[Int] = [1, 3, 5, 7]
    for i in range(count):
        var idx = dynamic_function(i)
        # Ini masalahnya
        var tmp: List[Int] = materialize[list_of_values]()
        var lookup = tmp[idx]
        # tmp dihancurkan di sini
        process(lookup)
```

Kode ini mematerialisasi *list* nilai di dalam *loop*, yang mencakup alokasi memori *heap* secara dinamis dan penyimpanan empat elemen ke memori tersebut. Karena penggunaan terakhir `tmp` ada di baris berikutnya, memori tersebut kemudian di-*deallocate* sebelum *loop* berlanjut ke iterasi berikutnya. Ini membuat dan menghancurkan *list* pada setiap iterasi *loop*, yang jelas boros.

Versi yang lebih efisien akan mematerialisasi *list* di luar *loop*:

```mojo
def lookup_fn(count: Int):
    comptime list_of_values: List[Int] = [1, 3, 5, 7]
    var list = materialize[list_of_values]()
    for i in range(count):
        var idx = dynamic_function(i)
        var lookup = list[idx]
        process(lookup)
        # list yang dimaterialisasi dihancurkan di sini
```

Inilah alasan Mojo mewajibkan Anda mematerialisasi nilai non-trivial secara eksplisit; Mojo memberi Anda kendali atas kapan program mengalokasikan *resource*.

## Tabel lookup global

Mojo saat ini belum memiliki mekanisme serbaguna untuk membuat data statis global. Ini menjadi masalah untuk beberapa kode yang sensitif terhadap performa di mana Anda ingin memakai *static lookup table*. Meskipun Anda mendeklarasikan tabel tersebut sebagai nilai *comptime*, Anda tetap perlu mematerialisasinya setiap kali ingin memakai datanya.

Fungsi `global_constant()` menyediakan solusi untuk menyimpan nilai *compile-time* ke penyimpanan global statis, sehingga Anda bisa mengaksesnya tanpa berulang kali mematerialisasi nilai tersebut. Namun, saat ini fungsi ini hanya bekerja untuk nilai yang *self-contained* dan tidak memuat *pointer* ke lokasi lain di memori. Itu menutup kemungkinan pemakaian tipe koleksi seperti `List` dan `Dict`.

Cara paling mudah memakai `global_constant()` adalah dengan `Array`, yang mengalokasikan *array* berukuran statis dari elemen-elemen di *stack*. Kode berikut memakai `global_constant()` untuk membuat *static lookup table*.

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

Saat *compile time*, Mojo mengalokasikan *array* `numbers`, lalu fungsi `global_constant()` menyalinnya ke memori konstanta statis, tempat kode bisa mereferensikannya tanpa memerlukan logika dinamis untuk membuat atau mengisi *array*. Saat *run time*, pengenal `lookup_table` menerima referensi *immutable* ke memori ini.

Perhatikan penggunaan `ref lookup_table` untuk mengikat referensi yang dikembalikan oleh `global_constant()`. Menggunakan `var lookup_table` akan menyebabkan error kompiler, karena memicu penyalinan, sedangkan `Array` tidak mendukung penyalinan implisit.

## Menggunakan kata kunci comptime

Pendekatan lain yang bisa Anda gunakan untuk menghindari materialisasi nilai kompleks adalah menggunakan kata kunci `comptime` untuk mengontrol kapan Mojo mengevaluasi ekspresi. Menetapkan ekspresi ke nilai `comptime` membuat Mojo mengevaluasi ekspresi tersebut saat *compile time*.

Misalnya, jika Anda ingin memaksa fungsi berjalan saat *compile time*:

```mojo
comptime tmp = calculate_something()  # dieksekusi saat compile time
var y = x * tmp  # dieksekusi saat run time
```

Jika Anda hanya membuat nilai `comptime` untuk satu kali pakai, Anda bisa menggunakan *comptime sub-expression* sebagai gantinya:

```mojo
var y = x * comptime (calculate_something())
```

Ini bekerja persis seperti contoh sebelumnya, tanpa membuat nilai sementara bernama. Kata kunci `comptime` di sini memberi tahu Mojo untuk mengevaluasi ekspresi di dalam tanda kurung (`calculate_something()`) saat *compile time*.

Misalkan sebuah kalkulasi *run-time* membutuhkan panjang dari sebuah `List` *compile-time*:

```mojo
def scaled_count(x: Int) -> Int:
    comptime primes: List[Int] = [2, 3, 5, 7, 11, 13]
    var total = x * len(primes)
    return total
```

Memanggil `len()` saat *run time* membutuhkan salinan *run-time* dari seluruh *list*, sehingga mengompilasi kode ini menghasilkan error tentang materialisasi nilai `List[Int]` yang bukan `ImplicitlyCopyable`. Kompiler juga menyarankan solusinya: bungkus pemanggilan `len()` dalam *comptime sub-expression*.

Dengan perbaikan diterapkan, kode dapat dikompilasi:

```mojo
def scaled_count(x: Int) -> Int:
    comptime primes: List[Int] = [2, 3, 5, 7, 11, 13]
    var total = x * comptime (len(primes))
    return total
```

Kini Mojo mengevaluasi `len(primes)` saat *compile time* dan hanya mematerialisasi `Int` hasilnya, bukan *list*-nya.

Anda juga bisa mencapai efek yang sama menggunakan nilai `comptime` bernama:

```mojo
def scaled_count(x: Int) -> Int:
    comptime primes: List[Int] = [2, 3, 5, 7, 11, 13]
    comptime num_primes = len(primes)
    var total = x * num_primes
    return total
```

*Comptime sub-expression* hanyalah cara yang lebih ringkas untuk menyatakan hal yang sama.

## Materialisasi literal

Nilai literal, seperti *string literal* dan *numeric literal*, juga dimaterialisasi menjadi padanan *run-time*-nya, tetapi ini sebagian besar ditangani secara otomatis oleh kompiler:

```mojo
comptime str_literal = "Hello"  # saat compile time, sebuah StringLiteral
var str = str_literal  # saat run time, sebuah String.
var static_str: StaticString = str_literal  # atau sebuah StaticString
```

Baik `String` maupun `StaticString` dapat dibuat secara implisit dari `StringLiteral`, tetapi tanpa anotasi tipe, Mojo secara *default* mematerialisasi `StringLiteral` sebagai `String`.
