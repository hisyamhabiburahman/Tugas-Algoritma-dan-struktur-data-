# Ekspresi lambda (Lambda expressions)

Fungsi *lambda* adalah fungsi anonim berukuran kecil. Seperti fungsi bernama, *lambda* menerima argumen, mengembalikan nilai, dan dapat menangkap (*capture*) nilai dari *scope* di sekitarnya. Bedanya, Anda dapat menulis *lambda* tepat di tempat ia digunakan alih-alih memberinya deklarasi terpisah.

*Lambda* paling berguna ketika sebuah algoritma tetap sama, tetapi satu bagian kecil dari perilakunya berubah. Transformasi perlu tahu cara mengonversi nilai. Pengurutan (*sort*) perlu tahu cara membandingkannya. Validator perlu memutuskan apakah sebuah nilai memenuhi aturan. *Callback* perlu tahu apa yang harus dilakukan ketika bagian lain dari program memanggilnya.

Anda bisa saja menulis fungsi bernama terpisah untuk tiap kebutuhan ini, tetapi ketika perilakunya singkat dan hanya dipakai di satu tempat, *lambda* menyimpannya tepat di sebelah algoritma yang memakainya. Algoritmanya tetap mudah dibaca, dan perilakunya tidak membutuhkan nama permanen.

## Membuat lambda

Ekspresi *lambda* terlihat seperti deklarasi fungsi tanpa nama:

```mojo
lambda (x: Int) -> Int: x + 1
```

Badannya selalu berupa satu ekspresi. Saat Anda memanggil *lambda*, ekspresi tersebut dievaluasi dan hasilnya dikembalikan:

```mojo
var inc = lambda (x: Int) -> Int: x + 1

print(inc(4))  # 5
```

Perilakunya sama seperti yang Anda harapkan dari fungsi bernama dengan seremoni yang lebih sedikit:

```mojo
def inc(x: Int) -> Int:
    return x + 1

print(inc(4))  # 5
```

## Lambda inline

*Lambda* tidak harus di-*assign* ke variabel. Anda dapat menuliskannya langsung sebagai argumen ketika sebuah fungsi membutuhkan potongan kecil perilaku kustom:

```mojo
transform(
    lambda (x: Int) -> Int: x + 1,
    values
)
```

*Lambda inline* paling cocok saat perilakunya singkat dan jelas. Seiring ukurannya membesar, meletakkannya ke variabel lokal sering kali membuat kode di sekitarnya lebih mudah dibaca.

Saat meneruskan *lambda* ke fungsi lain, Anda mengikat *lambda* tersebut sebagai argumen. Ini memungkinkan fungsi memanggilnya di mana pun perilaku tersebut dibutuhkan. Fungsi tersebut juga dapat meneruskan *lambda* ke fungsi lain atau memakainya di pemanggilan rekursif. Misalnya, algoritma pencarian dapat membawa *lambda* lewat rekursi untuk menyediakan *pattern matching* yang ringan dan dapat dikustomisasi.

## Menggunakan lambda untuk efek samping (side effects)

Anda dapat menggunakan *lambda* untuk memanggil fungsi bagi tiap elemen dalam koleksi tanpa menghasilkan nilai. Ini berguna untuk *side effect*, seperti memperbarui *state*. Tipe kembalian *lambda* bersifat opsional; bila dihilangkan, kompiler menginferensikan tipe kembalian dari badannya:

```mojo
# `histogram`, yang didefinisikan pada contoh berikutnya, adalah dictionary hitungan
var collector = lambda (n: Int) {mut histogram}: increment(histogram, n)
apply(collector, counts)
```

## Higher-order functions

*Higher-order functions* memisahkan algoritma dari logika kustom yang disediakan pemanggil. Saat Anda membuat kerangka algoritma, Anda dapat mendelegasikan bagian yang berubah kepada pemanggil. Ekspresi *lambda* adalah cara yang pas untuk mendefinisikan perilaku tersebut.

Bayangkan Anda mengonversi koleksi nilai menjadi tipe baru. Algoritmanya tahu cara mengunjungi tiap elemen, membangun koleksi baru, dan mengembalikan hasilnya—tetapi tidak tahu cara mengonversi tiap nilai. Memakai *lambda* memungkinkan Anda mengustomisasi perilaku di *callsite* tanpa mengubah fungsi transformasi. Anda bisa memilih efek apa pun selama bentuk *lambda*-nya cocok:

```mojo
# Mengonversi Int menjadi c_int
lambda (value: Int) -> c_int: c_int(value)

# Menggandakan nilai Int
lambda (value: Int) -> Int: value * 2
```

*Higher-order functions* biasanya menerima fungsi sebagai argumen *runtime*, dengan tipe argumen berupa parameter *infer-only*. Fungsi juga dapat menjadi parameter *compile-time*, seperti yang ditunjukkan pada **Thin lambdas and parameters**.

## Bubble sort

*Lambda* memudahkan pembungkusan komparator. Perhatikan implementasi *bubble sort* berikut. `F` mendeskripsikan bentuk fungsi perbandingan yang disediakan pengguna:

```mojo
def bubble_sort[
    T: ImplicitlyCopyable & Deinitable, F: def(T, T) -> Bool, //
](compare_fn: F, mut values: List[T]):
    for end in reversed(range(len(values))):
        for i in range(end):
            if compare_fn(values[i], values[i + 1]):
                values[i], values[i + 1] = values[i + 1], values[i]
```

Anda dapat mendefinisikan fungsi bebas untuk membandingkan nilai, lalu meneruskannya ke `bubble_sort`:

```mojo
def ascending(x: Int, y: Int) -> Bool:
    return x > y

def main():
    var values: List[Int] = [3, 1, 4, 1, 5, 9]
    bubble_sort(ascending, values)  # [1, 1, 3, 4, 5, 9]
```

Atau, tulis perbandingannya secara *inline* dengan *lambda*:

```mojo
bubble_sort(lambda (a: Int, b: Int) -> Bool: a > b, values)
```

Hasilnya sama, tanpa deklarasi fungsi. Ini adalah fitur utama *lambda*: Anda bisa menulis perilaku tanpa memberinya nama atau mengeksposnya lewat API permanen, dan algoritma Anda bisa langsung memakainya.

Balikkan perbandingan dari lebih-besar-dari menjadi kurang-dari untuk mengurutkan dengan arah sebaliknya.

## Thin lambdas dan parameter

*Thin lambda* tidak membawa *state*. Artinya, ia tidak menangkap nilai dari *scope* di sekitarnya dan tidak mendeklarasikan daftar parameter *compile-time* dengan nilai yang belum terikat. Ini hanyalah fungsi satu-ekspresi yang ditulis secara *inline*.

Perhatikan fungsi transformasi berikut yang memakai parameter *pointer* fungsi *thin* untuk mentransformasi tiap elemen *list*:

```mojo
def inplace_transform[
    T: ImplicitlyCopyable & Deinitable, //, f: def(T) thin -> T
](mut list: List[T]):
    for index in range(len(list)):
        list[index] = f(list[index])
```

Perhatikan bagaimana *pointer* fungsi diteruskan sebagai parameter dan dideklarasikan dengan efek `thin`.

Anda dapat memanggil `inplace_transform` dengan algoritma sederhana untuk menggandakan tiap nilai:

```mojo
def main():
    var numbers: List[Int] = [1, 2, 3, 4, 5]
    inplace_transform[lambda (x: Int) -> Int: x * 2](numbers)
    print(t"transformed numbers: {numbers}")  # [2, 4, 6, 8, 10]
```

Contoh ini berhasil karena *lambda* tidak menangkap *state*, sehingga bukan *closure*. Bandingkan dengan contoh berikutnya yang tidak akan terkompilasi:

```mojo
var factor = 3
inplace_transform[lambda (x: Int) -> Int: x ** factor](numbers)
```

`factor` dideklarasikan di *scope* yang sama dengan *lambda*, dan *lambda* menangkapnya. Satu hal ini menjadikan *lambda* sebagai *closure*, sehingga tidak bisa dipakai pada *compile-time* sebagai parameter *pointer* fungsi yang dibutuhkan `inplace_transform()`.

## Lambdas dan closures

*Lambda* yang menangkap nilai dari *scope* di sekitarnya adalah *closure*. Alih-alih meneruskan nilai ke dalam *lambda*, *closure* mengambilnya dari konteks di sekitarnya sehingga kode bisa lebih ringkas.

Anda menentukan konvensi yang dipakai untuk menangkap dan memanipulasi nilai di dalam ekspresi *lambda*. Bila tidak ditentukan, *default*-nya adalah referensi *immutable* (`imm`). Anda dapat membaca lebih lanjut tentang konvensi *closure* di referensi bahasa Mojo.

Ada dua cara memakai *lambda closure*: pemanggilan langsung (*direct calls*) dan argumen *runtime*.

### Menggunakan closures dengan pemanggilan langsung

Pada contoh ini, *lambda closure* menangkap `x` dan `y` dari *scope* di sekitarnya. *Lambda* dipanggil langsung dan hasilnya dikembalikan. Memperbarui nilai `x` dan `y` lalu memanggil *lambda* lagi mengembalikan hasil baru:

```mojo
var x, y = 3.0, 4.5
var magnitude = (
    lambda -> Float64: (x**2 + y**2) ** 0.5
)
var distance = magnitude()
print(t"distance of ({x}, {y}): {distance}")  # kira-kira 5.41

x, y = -2.5, 1.5
distance = magnitude()
print(t"distance of ({x}, {y}): {distance}")  # kira-kira 2.92
```

### Argumen runtime

Argumen *runtime* dapat menerima *thin lambda* maupun *closure*. Berikut fungsi `transform()` yang memakai argumen *runtime*, dengan tipe fungsi *infer-only*:

```mojo
def transform[
    T: Copyable, U: Copyable,
    F: def(T) -> U, //
](f: F, list: List[T]) -> List[U]:
    return [f(item) for item in list]
```

Pada bagian sebelumnya, *lambda closure* berikut tidak akan terkompilasi karena diteruskan pada *compile-time* ke parameter yang tidak menerima *closure*. `transform()` memakai argumen fungsi *runtime*, sehingga kini kode dapat dikompilasi dan dijalankan:

```mojo
var numbers: List[Int] = [2, 4, 6, 8, 10]

var factor = 3
var transformed = transform(lambda (x: Int) -> Int: x**factor, numbers)
print(t"transformed numbers: {transformed}")  # [8, 64, 216, 512, 1000]

factor = 2
transformed = transform(lambda (x: Int) -> Int: x**factor, numbers)
print(t"transformed numbers: {transformed}")  # [4, 16, 36, 64, 100]
```

## Menangkap dan memutasi state

Sebuah *closure* dapat memperbarui nilai yang ditangkapnya tanpa menyebut nilai-nilai tersebut di kodenya sendiri. Contoh berikutnya menampilkan *lambda* untuk membuat histogram panjang kata.

Kode dimulai dengan fungsi `apply()`, yang memanggil fungsi untuk tiap anggota *list*. Seperti terlihat dari tipe fungsinya (`F`), fungsi ini menerima *lambda* tanpa nilai kembalian—dipanggil untuk *side effect*, bukan nilai ekspresinya:

```mojo
def apply[T: Copyable, F: def(T) -> None, //](f: F, i: List[T]):
    for item in i:
        f(item)
```

Pada contoh ini, *closure* akan memperbarui *dictionary* histogram yang ditangkap dengan memanggil `increment[]()`, yang menaikkan nilai untuk *key* tertentu sebesar satu:

```mojo
def increment[
    Key: ImplicitlyCopyable & Hashable & Equatable & Deinitable
](mut d: Dict[Key, Int], key: Key):
    d[key] = d.get(key, 0) + 1
```

Contoh ini diberi *string* berisi kata-kata, menghapus tanda baca, memecahnya menjadi *list* kata, lalu menghitung panjang tiap kata memakai *lambda*:

```mojo
var words = String(
    "Lorem ipsum dolor sit amet, consectetur adipiscing elit. "
    "Sed fringilla nons sapien quis pharetra."
).replace(",", "").replace(".", "")
var word_list = [String(w) for w in words.split(" ")]
print(t"word_list: {word_list}")

# Hitung tiap kata
var counts = transform(
    lambda (x: String) -> Int: x.count_codepoints(), word_list
)
print(t"Initial counts: {counts}")
# [5, 5, 5, 3, 4, 11, 10, 4, 3, 9, 4, 6, 4, 8]
```

Untuk membangun histogram, *lambda* berikutnya menangkap *dictionary* histogram dan memakai `increment[]()` untuk memperbarui hitungan tiap panjang kata:

```mojo
# Buat histogram dari hitungan
var histogram: Dict[Int, Int] = {}
var collector = lambda (n: Int) {mut histogram}: increment(histogram, n)
apply(collector, counts)
print(t"Histogram: {histogram}")
# {5: 3, 3: 2, 4: 4, 11: 1, 10: 1, 9: 1, 6: 1, 8: 1}
```

*Capture* `mut` menetapkan bahwa *lambda* dapat memutasi variabel yang ditangkap. `apply()` memanggil *lambda* ini untuk tiap panjang kata sambil memperbarui *dictionary* histogram.

*Lambda* terakhir mengubah tiap hitungan menjadi bintang—transformasi ringkas yang membuat *lambda* begitu berguna:

```mojo
var stars = lambda (n: Int) -> String: "*" * n
for key in histogram.keys():
    print(t"{key}: {stars(histogram.get(key, 0))}")
```

## Lambdas dan interoperabilitas FFI

*Thin lambda* bekerja dengan baik bersama C FFI. Contoh terakhir ini memakai *lambda* untuk mengurutkan *list* bilangan bulat menggunakan fungsi `qsort()` dari *standard library* C. *Lambda* diteruskan sebagai komparator ke `qsort()` untuk mengurutkan *list* secara menaik (*ascending*):

```mojo
from std.ffi import external_call, c_int, c_size_t
from std.memory import MutOpaquePointer
from std.sys import size_of

def main():
    var values: List[Int] = [5, 3, 11, 10, 9, 6, 4]

    # Transform didefinisikan lebih awal di halaman ini
    var c_values: List[c_int] = transform(
        lambda (v: Int) -> c_int: c_int(v), values
    )

    external_call["qsort", NoneType](
        c_values.unsafe_ptr(),  # nilai diteruskan sebagai opaque pointer
        c_size_t(len(c_values)),
        c_size_t(size_of[c_int]()),
        lambda (
            a: MutOpaquePointer[MutUnsafeUntrackedOrigin],
            b: MutOpaquePointer[MutUnsafeUntrackedOrigin],
        ) abi(.c) -> c_int: a.unsafe_bitcast[c_int]()[]
- b.unsafe_bitcast[c_int]()[]
    )
    # Bitcast mengambil nilai `c_int` dari opaque pointer

    print(t"Sorted keys: {c_values}")  # [3, 4, 5, 6, 9, 10, 11]
```

Jangan lewatkan pemanggilan *lambda* pertama pada contoh ini: ia mengonversi *list* bilangan bulat menjadi *list* nilai `c_int` dengan `transform()` sebelum meneruskannya ke `"qsort"`.
