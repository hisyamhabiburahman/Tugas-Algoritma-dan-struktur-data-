# Ekspresi Lambda (Lambda Expressions)

## General

*Lambda* merupakan fungsi anonim ringkas yang dapat menerima argumen, mengembalikan nilai, sekaligus menangkap (*capture*) variabel dari *scope* di sekitarnya. Berbeda dari fungsi bernama yang memerlukan deklarasi terpisah, *lambda* bisa ditulis langsung di lokasi penggunaannya.

Fitur ini sangat ideal ketika kerangka sebuah algoritma bersifat tetap, tetapi terdapat bagian kecil perilaku yang perlu disesuaikan. Misalnya, fungsi transformasi memerlukan aturan konversi nilai, algoritma pengurutan (*sort*) memerlukan aturan perbandingan, validator memerlukan pengecekan syarat, atau *callback* memerlukan aksi tertentu saat dipanggil. Dengan menempatkan *lambda* langsung di sebelah algoritma yang memakainya, kode tetap ringkas dan mudah dibaca tanpa harus menambah nama fungsi permanen yang hanya dipakai sekali.

### Membuat dan Menggunakan Lambda Inline
Penulisan *lambda* menyerupai deklarasi fungsi tanpa nama dengan isi berupa **satu ekspresi tunggal**. Ketika dipanggil, ekspresi tersebut langsung dievaluasi dan nilainya dikembalikan. Tipe nilai kembaliannya bersifat opsional; apabila tidak ditulis, kompiler akan menyimpulkannya secara otomatis dari isi ekspresi.

*Lambda* dapat disimpan ke dalam variabel lokal, maupun ditulis langsung sebagai argumen (*inline*) ketika suatu fungsi meminta perilaku kustom. Saat diteruskan sebagai argumen, fungsi penerima dapat memanggilnya sesuai kebutuhan, meneruskannya ke fungsi lain, atau membawanya ke dalam pemanggilan rekursif (seperti *pattern matching* ringan pada algoritma pencarian). Jika logika *lambda* mulai membesar, menyimpannya ke variabel lokal biasanya lebih menjaga keterbacaan kode.

### Lambda dalam Higher-Order Functions dan Efek Samping
*Higher-order functions* memisahkan struktur utama algoritma dari logika khusus yang disediakan pemanggil. Sebagai contoh, fungsi transformasi hanya perlu mengurus proses iterasi dan pembuatan koleksi baru, sementara cara mengonversi tiap elemen diserahkan ke *lambda* di *callsite*. Selain menghasilkan nilai baru, *lambda* juga bisa dijalankan untuk *side effect* (tanpa nilai kembalian), seperti memperbarui *state* atau mengisi *dictionary* histogram.

---

## Attributes

Berikut adalah informasi pelengkap mengenai jenis, peran, dan perilaku *lambda* di Mojo:

| Kategori / Fitur | Deskripsi | Catatan Penggunaan |
| :--- | :--- | :--- |
| **Thin Lambda** | *Lambda* yang tidak membawa *state* (tidak menangkap variabel luar dan tidak memiliki parameter *compile-time* yang belum terikat). | Bisa diteruskan sebagai parameter *pointer* fungsi `thin` pada *compile-time* maupun berinteroperasi dengan C FFI (`abi(.c)`). |
| **Lambda Closure** | *Lambda* yang menangkap nilai dari *scope* di sekitarnya. | Tidak dapat dipakai sebagai parameter *pointer* fungsi `thin` di *compile-time*; harus dipanggil langsung (*direct call*) atau diteruskan sebagai argumen *runtime*. |
| **Capture Default (`imm`)** | Apabila konvensi penangkapan tidak disebutkan pada ekspresi *lambda*, Mojo menggunakan referensi *immutable* (`imm`) secara *default*. | Membaca nilai terbaru dari variabel di *scope* luar tanpa memodifikasinya. |
| **Mutable Capture (`mut`)** | Mengizinkan *lambda* mengubah nilai variabel luar yang ditangkapnya. | Umumnya digunakan untuk *side effect*, seperti memperbarui koleksi atau *dictionary* di dalam fungsi `apply()`. |
| **Infer-Only Function Argument** | Cara *higher-order function* menerima *lambda* pada saat *runtime* (misalnya `F: def(T) -> U`). | Fleksibel karena dapat menerima *thin lambda* maupun *closure*. |

---

## Examples

Berikut adalah 5 contoh potongan kode penerapan ekspresi *lambda* di Mojo:

### 1. Dasar Pembuatan dan Pemanggilan Lambda
```mojo
var inc = lambda (x: Int) -> Int: x + 1

print(inc(4))  # 5
```

### 2. Lambda Inline sebagai Komparator pada `bubble_sort`
```mojo
def bubble_sort[
    T: ImplicitlyCopyable & Deinitable, F: def(T, T) -> Bool, //
](compare_fn: F, mut values: List[T]):
    for end in reversed(range(len(values))):
        for i in range(end):
            if compare_fn(values[i], values[i + 1]):
                values[i], values[i + 1] = values[i + 1], values[i]

def main():
    var values: List[Int] = [3, 1, 4, 1, 5, 9]
    bubble_sort(lambda (a: Int, b: Int) -> Bool: a > b, values)  # [1, 1, 3, 4, 5, 9]
```

### 3. Thin Lambda sebagai Parameter Compile-Time (`inplace_transform`)
```mojo
def inplace_transform[
    T: ImplicitlyCopyable & Deinitable, //, f: def(T) thin -> T
](mut list: List[T]):
    for index in range(len(list)):
        list[index] = f(list[index])

def main():
    var numbers: List[Int] = [1, 2, 3, 4, 5]
    inplace_transform[lambda (x: Int) -> Int: x * 2](numbers)
    print(t"transformed numbers: {numbers}")  # [2, 4, 6, 8, 10]
```

### 4. Lambda Closure dengan Argumen Runtime (`transform`)
```mojo
def transform[
    T: Copyable, U: Copyable,
    F: def(T) -> U, //
](f: F, list: List[T]) -> List[U]:
    return [f(item) for item in list]

var numbers: List[Int] = [2, 4, 6, 8, 10]

var factor = 3
var transformed = transform(lambda (x: Int) -> Int: x**factor, numbers)
print(t"transformed numbers: {transformed}")  # [8, 64, 216, 512, 1000]

factor = 2
transformed = transform(lambda (x: Int) -> Int: x**factor, numbers)
print(t"transformed numbers: {transformed}")  # [4, 16, 36, 64, 100]
```

### 5. Lambda untuk Efek Samping dan Mutasi State (`mut histogram`)
```mojo
def apply[T: Copyable, F: def(T) -> None, //](f: F, i: List[T]):
    for item in i:
        f(item)

def increment[
    Key: ImplicitlyCopyable & Hashable & Equatable & Deinitable
](mut d: Dict[Key, Int], key: Key):
    d[key] = d.get(key, 0) + 1

# Contoh penggunaan pada pembuatan histogram
var histogram: Dict[Int, Int] = {}
var counts: List[Int] = [5, 5, 5, 3, 4, 11]
var collector = lambda (n: Int) {mut histogram}: increment(histogram, n)
apply(collector, counts)
print(t"Histogram: {histogram}")  # {5: 3, 3: 2, 4: 1, 11: 1}
```

---

## Security and Privacy

- **Pembatasan Akses State (*Default Immutable*):** Secara *default*, *lambda closure* menangkap variabel dengan akses `imm` (*read-only*), sehingga meminimalkan risiko perubahan data luar secara tidak sengaja.
- **Keamanan Interoperabilitas Memori (C FFI):** Penggunaan *lambda* bersama fungsi C seperti `qsort()` melibatkan *opaque pointer* (`MutOpaquePointer`) dan `unsafe_bitcast[c_int]()` serta `unsafe_ptr()`. Pengembang harus memastikan tipe data sudah dikonversi dengan tepat (misalnya menjadi `c_int`) agar tidak menimbulkan kesalahan pembacaan memori atau *undefined behavior*.

---

## Technical Summary

- *Lambda* mempermudah pemisahan logika algoritma umum dari perilaku kustom di *callsite*, baik saat *compile-time* (*thin lambda*) maupun *runtime* (*closure*).
- *Thin lambda* bebas dari penyimpanan *state* sehingga bisa dikompilasi menjadi *pointer* fungsi ringan, sedangkan *lambda closure* menyimpan referensi/nilai dari *scope* pemanggilnya.
- Dukungan anotasi `abi(.c)` memungkinkan *thin lambda* dipakai langsung sebagai fungsi *callback* atau komparator untuk pustaka C.

---

## Specifications

- **Struktur Badan:** Badan *lambda* wajib berupa satu ekspresi tunggal yang dievaluasi sebagai nilai kembalian.
- **Tipe Kembalian:** Opsional; jika dihilangkan, kompiler Mojo akan melakukan inferensi tipe otomatis dari badan ekspresi.
- **Aturan Parameter Compile-Time:** Parameter bertipe *pointer* fungsi `thin` menolak *lambda* yang menangkap variabel dari *scope* luar.

---

## Compatibility

- **Standard Library C (FFI):** *Thin lambda* dengan konvensi `abi(.c)` kompatibel untuk diteruskan melalui `external_call` ke fungsi pustaka standar C seperti `qsort()`.
- **Higher-Order Functions Mojo:** Kompatibel dengan fungsi generik yang memakai parameter *infer-only* (`F: def(T) -> U`, `F: def(T) -> None`, maupun `F: def(T, T) -> Bool`).

---

## References

https://mojolang.org/docs/manual/functions/lambda/
