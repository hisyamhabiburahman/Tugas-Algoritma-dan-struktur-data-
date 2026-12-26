# Batasan dan asersi comptime (Comptime constraints and assertions)

Sistem batasan (*constraint system*) di Mojo memungkinkan Anda mengekspresikan jaminan program yang melampaui apa yang disediakan oleh sistem tipe. Halaman ini menjelaskan cara menggunakan sistem ini secara efektif.

Sebuah batasan, yang didefinisikan dengan kata kunci `where`, merepresentasikan prasyarat (*precondition*) untuk memanggil fungsi atau menginstansiasi *struct*:

```mojo
def pow2[n: Int]() -> Int where n >= 0:
    ...
```

Di sini, fungsi `pow2()` mensyaratkan parameternya `n` lebih besar dari atau sama dengan `0`. Ekspresi `n >= 0` adalah sebuah proposisi. Kecuali untuk ekspresi yang sangat sederhana, Mojo tidak mengevaluasi proposisi ini secara literal. Sebaliknya, Mojo menganalisisnya secara simbolis, dengan melacak daftar proposisi yang diketahui bernilai benar di dalam *scope* saat ini. Memahami sistem proposisi simbolis ini adalah kunci untuk menggunakan batasan secara efektif.

Mojo juga mendukung asersi waktu kompilasi (*compile-time assertions*), yang menguji sebuah proposisi saat kompilasi—jika asersi bernilai salah (*false*), kompilasi gagal:

```mojo
comptime assert x >= 0, "x must be greater than or equal to 0."
```

## Mendefinisikan batasan

Anda dapat menggunakan batasan di akhir deklarasi fungsi, metode, atau *struct*, untuk membatasi nilai yang dapat diikat ke satu atau beberapa parameter:

```mojo
def pow2[n: Int]() -> Int where n >= 0:
struct Matrix[rank: Int] where rank > 0:
```

Satu klausa `where` dapat membatasi beberapa parameter:

```mojo
def subspan[start: Int, end: Int](...) -> Self where end > start:
```

Metode dapat membatasi ketersediaannya berdasarkan parameter dari *struct* induknya:

```mojo
def sort(mut self) where conforms_to(Self.T, Comparable):
```

Anda juga dapat menggunakan batasan `where` pada daftar konformansi *trait* untuk sebuah *struct*, guna mendeklarasikan bahwa *struct* tersebut memenuhi *trait* hanya ketika kondisi tertentu terpenuhi:

```mojo
struct MyContainer[T: AnyType](...):
```

Gunakan bentuk ini—yang disebut *conditional trait conformance*—saat mendefinisikan tipe berparameter. Untuk detailnya, lihat bagian tentang *conditional trait conformances*.

## Pesan kesalahan kustom

Secara *default*, Mojo mencatat kesalahan generik saat menemukan batasan yang dilanggar. Untuk memberikan pesan kesalahan kustom, gunakan kata kunci `else`:

```mojo
where condition else error-message
```

Sebagai contoh:

```mojo
def pow2[n: Int]() -> Int where n >= 0 else "n must be nonnegative":
    return 2**n

def main():
    print(pow2[-1]())
```

Memanggil `pow2[-1]()` melanggar batasan, sehingga kompilasi gagal. Pesan kustom muncul pada catatan (*note*) yang menunjuk kembali ke batasan tersebut:

```text
error: invalid call to 'pow2': violated constraint
note: constraint declared here evaluated to False, expected '(n >= Int(0))': n must be nonnegative
```

## Proposisi simbolis

Sistem batasan bekerja dengan proposisi simbolis.

```mojo
def first[size: Int](...) -> array.T where size > 0:
    ...
```

Dalam kasus ini, `size > 0` adalah proposisi yang dilacak oleh sistem batasan.

Sebagai analogi, saat Anda menganotasi tipe pada argumen, Anda meminta kompiler memastikan pemanggil hanya meneruskan tipe tersebut. Saat Anda menganotasi batasan pada fungsi, Anda meminta kompiler memastikan proposisi tersebut benar di lokasi pemanggilan (*call site*).

Namun, kompiler tidak dapat menguji setiap proposisi di setiap *call site* tanpa menjalankan atau menginterpretasikan kode dalam jumlah tak terbatas, yang akan sangat memperpanjang waktu kompilasi. Sebaliknya, pemanggil perlu secara eksplisit memasukkan "pengetahuan" (*knowledge*) ke dalam sistem batasan.

## Memasukkan pengetahuan

Kompiler melacak pengetahuan berdasarkan *scope*: setiap *scope* berisi himpunan proposisi yang diketahui benar, yang juga dikenal sebagai "pengetahuan" (*knowledge*), dan *scope* bersarang mengakumulasi pengetahuan dari *scope* luar.

Ada empat cara untuk memasukkan pengetahuan ke dalam sistem:

1. **Di dalam deklarasi *struct***, kompiler mengetahui semua batasan yang dideklarasikan pada *struct* tersebut, karena Anda hanya dapat membuat instans konkret dari tipe *struct* tersebut ketika proposisinya benar:

   ```mojo
   struct SizedList[size: Int] where size >= 0:
       # Basis pengetahuan:
       # - `size >= 0`
       var data: List[Int]
       def __init__(out self):
           self.data = List[Int](...)
   ```

2. **Di dalam fungsi**, kompiler mengetahui semua batasan yang dideklarasikan pada fungsi tersebut, karena pemanggil hanya dapat memanggil fungsi jika menjamin batasan tersebut berlaku:

   ```mojo
   def create_sized_list[size: Int]() -> SizedList[size] where size >= 0:
       # Basis pengetahuan:
       # - `size >= 0`
       return SizedList[size]()
   ```

3. **Di dalam `comptime if`**, kompiler mengetahui kondisi `if` tersebut, karena hanya menginstansiasi kode di dalam badannya jika kondisinya benar:

   ```mojo
   comptime if size >= 0:
       # Basis pengetahuan:
       # - `size >= 0`
       comptime if size % 2 == 0:
           # Basis pengetahuan:
           # - `size >= 0`
           # - `size % 2 == 0`
           print("nonnegative and even")
       else:
           print("nonnegative and odd")
   ```

4. **Setelah `comptime assert`**, kompiler mengetahui kondisi yang diaserikan, karena tidak akan menginstansiasi fungsi jika kondisi `comptime assert` bernilai salah. Jadi kompiler hanya menginstansiasi kode setelahnya jika asersi tidak terpicu:

   ```mojo
   comptime assert size >= 0
   # Basis pengetahuan:
   # - `size >= 0`
   var l = create_sized_list[size]()
   ```

## Memenuhi batasan dengan pengetahuan

Setiap kali Anda memanggil fungsi yang memiliki batasan, sistem memeriksa himpunan proposisi yang diketahui benar di *call site* dan menentukan apakah himpunan yang diketahui merupakan *superset* dari himpunan proposisi yang disyaratkan pada fungsi yang dipanggil.

Sistem batasan memperlakukan semua proposisi secara simbolis: sistem tidak mengetahui atau peduli apa arti ekspresi tersebut dan tidak menginterpretasikan kodenya. Kecuali beberapa pengecualian sangat sederhana (dibahas nanti), sistem tidak melakukan matematika simbolis untuk Anda. Sebaliknya, sistem memperlakukan proposisi ini sebagai *opaque* dan hanya memakai pengetahuan yang Anda masukkan secara eksplisit di *scope* pemanggil.

```mojo
from std.collections.array import Array

# Fungsi yang menginginkan list tidak kosong.
def print_first[size: Int](...) where size >= 1:
    print(l[0])

# Pembungkus yang menginginkan list berukuran >= 2.
def print_first_two[size: Int](...) where size >= 2:
    # Error: invalid call to 'print_first': lacking evidence to prove
    # correctness
    print_first[size](...)
    print(l[1])
```

Mojo memeriksa batasan tanpa mengetahui semua *call site*, dan ekspresi ini dapat mereferensikan nilai parameter simbolis—misalnya `is_prime(x)` saat `x` tidak diketahui. Karena itu, Mojo tidak dapat menginterpretasikan `is_prime()` untuk semua kemungkinan nilai `x`, maupun membuat deduksi logis. Misalnya, jika `is_prime(x)` dan `x > 2` benar, Mojo tidak dapat menyimpulkan bahwa `is_odd(x)` juga pasti benar.

## Asersi waktu kompilasi

Gunakan `comptime assert` untuk memasukkan proposisi yang diketahui benar pada titik tertentu di kode:

```mojo
comptime assert x > 0, "x must be greater than 0."
```

Mojo menambahkan kondisi yang diaserikan ke daftar proposisi "diketahui benar" untuk kode apa pun setelah asersi tersebut.

Batasan dan asersi memiliki peran yang saling melengkapi: klausa `where` mengekspos kebutuhan yang harus dibuktikan pemanggil, dan `comptime assert` adalah salah satu cara memenuhi kebutuhan tersebut.

Meskipun Mojo menganggap asersi *comptime* benar saat mengevaluasi batasan, Mojo mengujinya lebih lambat dalam proses kompilasi—saat *elaboration*—ketika nilai parameter aktual sudah diketahui. Jika kondisi bernilai salah saat *elaboration*, kompilasi gagal dan kompiler menampilkan pesan kesalahan.

Seperti terlihat di atas, Anda dapat menyertakan pesan kesalahan kustom setelah kondisi. Ini membantu *debugging*; kesalahan yang dihasilkan kompiler saat *elaboration* sering kali kurang membantu dibanding pesan yang ditulis tangan.

## Evaluasi proposisi yang terbatas

Secara umum, aman untuk berasumsi bahwa sistem batasan tidak mengevaluasi proposisi secara langsung, dan Anda perlu menyediakan semua pengetahuan secara eksplisit. Namun, sistem batasan memang menerapkan sedikit "kecerdasan" untuk kasus yang sangat umum. Ini ada sebagai kenyamanan, jadi jangan anggap sebagai aturan baku.

Tujuannya adalah memberikan pengalaman yang konsisten dan terprediksi agar Anda bisa mengenali pola-pola ini seiring makin familiar dengan sistemnya.

### Implikasi sederhana

Proposisi yang diketahui berbentuk `A and B` dapat memenuhi syarat `A` saja (atau `B` saja), meskipun secara simbolis proposisinya tidak identik.

```mojo
def create_list[T: Copyable, size: Int]() -> List[T] where size >= 0:
    return List[T](...)

def create_even_list[
    T: Copyable, size: Int
]() -> List[T] where size >= 0 and (size / 2) * 2 == size:
    # Tidak perlu membuktikan `size >= 0` secara terpisah — bagian dari
    # `and` di atas, jadi pemanggilan `create_list` lolos type-check.
    return create_list[T, size=size]()

def main():
    var l1 = create_even_list[Int, 4]()
    print(len(l1) % 2)  # Mencetak 0, karena list memiliki jumlah elemen genap.
```

Ukuran ganjil gagal pada bagian kedua dari `and`, sehingga panggilan ditolak:

```mojo
# Tidak akan terkompilasi: 5 bukan bilangan genap.
var l2 = create_even_list[Int, 5]()
```

```text
error: invalid call to 'create_even_list': violated constraint
note: constraint declared here evaluated to False
```

Demikian pula, `A` mengimplikasikan `A or B` untuk `B` apa pun.

### Kanonikalisasi (*Canonicalization*)

Terkadang ada lebih dari satu cara menulis ekspresi yang sama. Sistem selalu menyederhanakan ekspresi menjadi bentuk normal secara internal, sehingga dapat memperlakukan ekspresi yang secara permukaan tidak identik sebagai identik.

Contoh berikut cukup jelas (asumsikan `x: Int`):

- `x > 0 == x >= 1`
- `x >= 2 == x > 1`
- `x + x == 2 * x`

Negasi bukan bagian dari ini: sistem memperlakukan `not (x < 2)` sebagai proposisinya sendiri, sehingga tidak memenuhi `x >= 2` maupun `x > 1`.

Ada kasus khusus untuk pemanggilan fungsi. Saat memanggil fungsi sebagai bagian dari proposisi, sistem memperlakukan seluruh pemanggilan fungsi tersebut sebagai *opaque*. Dua pemanggilan fungsi hanya cocok jika identik.

```mojo
def is_even(x: Int) -> Bool:
    return x % 2 == 0

def needs_even[x: Int]() where is_even(x):
    pass
```

Meneruskan syarat dengan penulisan berbeda akan gagal, meskipun kedua proposisinya bermakna sama:

```mojo
def forward_even_bad[x: Int]() where x % 2 == 0:
    # ERROR: Needs evidence for `is_even(x)`.
    needs_even[x]()
```

Mendeklarasikan batasan sebagai pemanggilan yang identik membuatnya cocok:

```mojo
def forward_even_good[x: Int]() where is_even(x):
    # SUCCESS: batasan adalah pemanggilan yang identik, jadi cocok.
    needs_even[x]()
```

### Fungsi *builtin*

Kompiler dapat mengevaluasi beberapa fungsi *standard library* di dalam klausa `where`. Fungsi-fungsi ini mengimplementasikan operasi sederhana pada tipe inti yang diketahui kompiler (misalnya numerik `Int`), dan dapat di-*inline* ke ekspresi pemanggil saat dipanggil dalam konteks parameter.

Namun, tidak ada cara mengidentifikasi fungsi *builtin* ini tanpa melihat kode sumbernya, dan apakah suatu fungsi bersifat *builtin* dapat berubah tanpa pemberitahuan.

Jika Anda membutuhkan predikat yang bekerja secara transparan alih-alih *opaque*, pertimbangkan untuk mengimplementasikannya sebagai nilai *comptime* berparameter yang selalu di-*inline* kompiler:

```mojo
comptime is_even[x: Int]: Bool = x % 2 == 0
```

*Inlining* hanya menghilangkan sifat *opaque*. Ekspresi yang di-*inline* tetap harus bisa dievaluasi kompiler, dan `%` pada `Int` tidak bisa—lihat *Folding berhenti pada operasi yang tidak bisa dievaluasi kompiler*.

### *Context-free folding*

Ini lebih merupakan kasus ekstrem dari kanonikalisasi ketimbang kategori terpisah, tetapi bisa mengejutkan.

Sistem dapat mengkanonikalisasi operasi primitif tertentu pada konstanta menjadi konstanta baru. Misalnya:

- `1 + 1 == 2`
- `4 % 2 == 0`
- `1 == 1 == True`

Ini meluas ke ekspresi yang mencampur konstanta dan non-konstanta:

```mojo
1 + x + 1 == 2 + x
```

Secara konkret, artinya Anda bisa melewatkan pemberian pengetahuan eksplisit untuk proposisi yang merupakan operasi sederhana pada konstanta:

```mojo
def create_my_list() -> List[2]:
    # Tidak perlu memberi bukti untuk `2 >= 0`.
    return create_list[2]()
```

### *Folding* berhenti pada operasi yang tidak bisa dievaluasi kompiler

*Folding* terbatas pada operasi yang diketahui kompiler secara *native*. Pada `Int`, perbandingan serta `+`, `-`, `*`, dan `&` dapat di-*fold*, tetapi `%` dan `//` tidak—keduanya men-dispatch ke metode yang tidak dapat dipanggil evaluator batasan.

Meneruskan nilai parameter literal pun tidak menyelamatkannya. Panggilan ini gagal meskipun `4` jelas genap:

```mojo
def needs_even_size[n: Int]() where n % 2 == 0:
    pass

def main():
    # Error: constraint declared here needs evidence for
    # '((Int(4) % Int(2)) == Int(0))'
    needs_even_size[4]()
```

Mensubstitusikan `4` untuk `n` menyisakan `(Int(4) % Int(2)) == Int(0)`, yang masih mengandung pemanggilan yang tidak bisa dilakukan evaluator. Perhatikan bahwa menulis aritmetika yang sama sebagai literal di dalam batasan itu sendiri—`where 4 % 2 == 0`—lolos *type-check*, karena tidak ada lagi pemanggilan metode `Int` yang tersisa untuk dievaluasi. Ini adalah batas yang sama dengan catatan *Builtin functions*, dilihat dari arah sebaliknya.

## Praktik terbaik (*Best practices*)

Contoh di sini berfokus pada fungsi (mendeklarasikan batasan saat menulis fungsi dan memenuhi batasan saat memanggil fungsi), tetapi tips ini berlaku umum untuk bentuk batasan lain seperti batasan parameter *struct* dan *conditional trait conformance*.

### Menulis fungsi

Saat menulis fungsi, bagaimana memutuskan apakah klausa `where` tepat untuk Anda?

**Gambar 1. Memutuskan kapan menggunakan batasan**

- **Q1: Apakah fungsi Anda menangani seluruh domain dari tipe inputnya?**  
  Jika fungsi dapat mengembalikan hasil untuk semua input yang diketahui saat kompilasi, Anda tidak perlu mempedulikan batasan. Batasan tidak membantu untuk kondisi error yang hanya terdeteksi saat *runtime* (seperti gagal membuka file atau argumen di luar batas). Itu masalah *runtime* yang bisa ditangani dengan *raise error* atau *abort*. Batasan meminta *type checker* menyingkirkan kasus eksepsional agar kode yang lolos *type-check* menjamin Anda tidak perlu menangani kasus tersebut di badan fungsi memakai sumber daya *runtime*. Seperti biasa, jaminan statis ada biayanya: Anda menukar logika pengecekan error *runtime* dengan penulisan bukti saat kompilasi.
- **Q2: Apakah pembatasan ini merupakan konsep inti dari kode Anda?**  
  Jika kondisi tersebut merepresentasikan konsep inti, tipe khusus (*dedicated type*) bisa lebih mudah daripada menyebar `where` ke mana-mana. Contoh: pustaka SIMD untuk lebar SIMD, pustaka *filesystem* untuk format *path*, atau pustaka jaringan untuk rentang *port* valid. Pendekatan ini bagus karena pembuktian dilakukan sekali (saat konstruksi), meski ada biaya interoperabilitas tipe dan implementasi *dunder method*.
- **Q3: Apakah batasannya mudah dipahami dan dapat dibuktikan oleh pemanggil?**  
  Jika ya, gunakan batasan sebagai bagian dari kontrak fungsi (misalnya `def take_prefix[n: Int, len: Int](...) -> ... where 0 <= n <= len:`). Jika tidak mudah dipahami atau tidak dapat dibuktikan pengguna (misalnya *handle* internal bertipe `Int`), gunakan `comptime assert` atau `abort()`, atau pertimbangkan tipe khusus yang lebih aman.

**Ringkasan menulis fungsi:** Gunakan tipe khusus untuk kondisi umum yang dipakai berulang; gunakan `where` untuk prasyarat yang dipahami pengguna; gunakan `comptime assert` atau `abort()` untuk inkonsistensi internal *library*.

### Memanggil fungsi

Saat memanggil fungsi, bagaimana menunjukkan bukti bahwa batasan telah terpenuhi?

**Gambar 2. Menggunakan API yang dibatasi**

- **Q1: Apakah parameter yang dibatasi berasal dari daftar parameter induk?**  
  Jika ya (dari fungsi atau *struct* penutup), Anda pada dasarnya "meneruskan" nilai → lanjut ke **Q2**. Jika dihitung di badan fungsi → lanjut ke **Q3**.
- **Q2: Apakah pembatasan yang sama berlaku untuk fungsi Anda?**  
  Jika meneruskan ke API terbatas lain, biasanya ini petunjuk untuk mempropagasi syarat yang sama ke fungsi Anda sendiri:

  ```mojo
  def create_list[T: Copyable, size: Int]() -> List[T] where size >= 0:
      return List[T](...)

  # Fungsi ini juga hanya bermakna saat size >= 0.
  # Jadikan itu bagian dari kontrak juga.
  def create_list_and_process[T: Copyable, size: Int](...) where size >= 0:
      comptime xs = create_list[T, size=size]()
      ...
  ```

  Jika ingin menerima domain input yang lebih luas, tangani kedua kasus secara eksplisit dengan `comptime if`:

  ```mojo
  def create_list_and_fill[size: Int]() -> Optional[List[size]]:
      comptime if size >= 0:
          return needs_nonneg[size]()
      else:
          return None
  ```

- **Q3: Apakah Anda tahu parameter tersebut sudah memenuhi kondisi ini?**  
  Jika dihitung di badan fungsi dan pasti valid secara konstruksi, nyatakan ke sistem batasan lewat `comptime assert`:

  ```mojo
  # Batasan pada hi & lo menjamin ukuran valid.
  # Masukkan pengetahuan ini secara eksplisit.
  comptime size = hi - lo
  comptime assert size >= 0, "span is guaranteed non-negative"
  return create_list[size]()
  ```

  Jika belum tentu valid, gunakan `comptime if` dan tangani kedua cabang:

  ```mojo
  # Versi ini TIDAK memiliki batasan pada inputnya.
  # Bercabang berdasarkan perhitungan untuk menangani kedua kasus.
  def create_list_from_span[lo: Int, hi: Int]() -> Optional[List[hi - lo]]:
      comptime size = hi - lo
      comptime if size >= 0:
          return create_list[size]()
      else:
          return None
  ```

**Ringkasan memanggil fungsi:** Batasan adalah bagian dari kontrak API. Klausa `where` adalah prasyarat yang harus dibuktikan pemanggil, dan kompiler tidak otomatis menurunkan bukti tersebut. Jika mendapat error *lacking evidence*, Anda bisa: menambah batasan untuk meneruskannya ke pemanggil Anda, bercabang dengan `comptime if`, atau mengaserikan invarian dengan `comptime assert`.
