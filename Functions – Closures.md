# Closures (Klosur)

> **Fitur yang terus berkembang**
>
> *Closures* merupakan bagian lama dari Mojo yang digunakan di seluruh *standard library* dan infrastruktur *kernel*.
>
> Sintaks *capture-list* Mojo yang diperbarui kini tersedia. Contoh kode pada halaman ini mencerminkan perilaku kompiler yang telah didesain ulang.

*Closure* adalah fungsi yang dibundel bersama nilai-nilai dari *scope* di sekitarnya. Anda mendefinisikannya di satu tempat lalu meneruskannya ke tempat lain untuk dijalankan. *Closure* membawa data yang ditangkap (*captured*) bersamanya. Kompiler mengubahnya menjadi tipe yang memiliki perilaku sekaligus penyimpanan. Kode yang mengeksekusi *closure* tidak perlu tahu dari mana data tersebut berasal.

Hal ini memungkinkan *closure* membawa *state* dan konfigurasi ke dalam kode yang dieksekusi belakangan atau di tempat lain. Konfigurasi memakai konvensi penangkapan (*capture conventions*) untuk menentukan bagaimana *closure* berinteraksi dengan nilai yang ditangkap—memilih antara referensi *read-only*, referensi *mutable*, salinan (*copies*), atau pemindahan (*moves*).

*Closure* di Mojo terlihat seperti fungsi bersarang (*nested functions*), tetapi menggunakan sintaks khusus. Kurung kurawal setelah daftar argumen membentuk *capture list* yang mendeklarasikan nilai luar mana saja yang ditangkap *closure* dan bagaimana ia berinteraksi dengannya.

*Capture list*-lah yang membedakan *closure* dari fungsi bersarang biasa. Ini memberi kompiler informasi yang dibutuhkan untuk mengelola nilai yang ditangkap secara aman dan menghilangkan ambiguitas. Saat Anda menentukan cara sebuah nilai ditangkap, kompiler dapat menegakkan penggunaan yang benar:

```mojo
def main():
    var multiplier = 3

    def scale(x: Int) {imm multiplier} -> Int:
        return x * multiplier

    print(scale(5))  # 15
```

`scale` adalah *closure*. Ia menangkap `multiplier` dari *scope* pelingkupnya memakai *capture list* (`{imm multiplier}`). Saat Anda memanggil `scale(5)`, *closure* mengalikan `5` dengan nilai `multiplier` yang ditangkap lalu mengembalikan `15`.

Tanpa *capture list*, fungsi di dalam tidak dapat memakai variabel milik fungsi pelingkupnya.

## Mengapa closures penting

*Closure* mengemas perilaku bersama data yang dibutuhkan perilaku tersebut. Anda mendefinisikan pekerjaan di satu tempat, lalu meneruskan paket tersebut untuk dieksekusi belakangan, di tempat lain, atau di *hardware* yang berbeda.

Pemisahan antara mendefinisikan pekerjaan dan mengeksekusi pekerjaan ini menjadi inti cara Mojo mengekspresikan komputasi.

## Capture list

*Capture list* seperti `{imm x, mut y}` memberi tahu kompiler bagaimana *closure* menangkap dan memakai nilai dari *scope* di sekitarnya.

Pada daftar ini, `x` ditangkap sebagai referensi *immutable*. *Closure* dapat membacanya tetapi tidak bisa mengubahnya. `y` ditangkap sebagai referensi *mutable*, sehingga *closure* dapat mengubahnya dan perubahan tersebut terlihat di *scope* luar.

Mojo mewajibkan penangkapan bersifat eksplisit. Dalam bahasa sistem, mengetahui secara pasti nilai apa saja yang dipegang *closure*—serta apakah ia membaca, menyalin, atau mengambil kepemilikannya—penting untuk performa maupun kebenaran.

## Menangkap berdasarkan referensi immutable: imm

Gunakan `imm` ketika *closure* perlu melihat sebuah nilai tetapi tidak mengubahnya:

```mojo
def main():
    var threshold = 100

    def is_over(x: Int) {imm threshold} -> Bool:
        return x > threshold

    print(is_over(50))   # False
    print(is_over(200))  # True
```

*Closure* membaca referensi *immutable* ke `threshold`. Ia melihat nilai terkini setiap kali dipanggil, termasuk perubahan yang dibuat setelah *closure* dibuat:

```mojo
def main():
    var limit = 10

    def check(x: Int) {imm limit} -> Bool:
        return x < limit

    print(check(5))   # True
    limit = 3
    print(check(5))   # False  (melihat limit yang sudah diperbarui)
```

Karena `imm` menangkap referensi, *closure* mencerminkan *state* aktif dari nilai aslinya.

Untuk menangkap setiap nilai luar yang dipakai sebagai referensi *immutable* tanpa menyebutkannya satu per satu, gunakan `{imm}`:

```mojo
def main():
    var a = 1
    var b = 2

    def sum_ab() {imm} -> Int:
        return a + b

    print(sum_ab())  # 3
```

## Menangkap berdasarkan referensi mutable: mut

Gunakan `mut` ketika *closure* perlu mengubah nilai yang ditangkap dan membuat perubahan tersebut terlihat di *scope* pelingkup:

```mojo
def main():
    var total = 0

    def accumulate(x: Int) {mut total}:
        total += x

    accumulate(10)
    accumulate(20)
    print(total)  # 30
```

Perubahan pada `total` di dalam *closure* mengubah variabel aslinya secara langsung. Ini adalah referensi *mutable*, bukan salinan.

Bentuk implisit `{mut}` menangkap setiap nilai luar yang dipakai dengan referensi *mutable*:

```mojo
def main():
    var count = 0
    var items = List[String]()

    def record(name: String) {mut}:
        items.append(name)
        count += 1

    record("alpha")
    record("beta")
    print(count)  # 2
    print(items)  # [alpha, beta]
```

## Menangkap berdasarkan salinan: var

Gunakan `var` ketika *closure* membutuhkan salinannya sendiri yang independen dari sebuah nilai. Perubahan pada nilai asli tidak memengaruhi *closure*, dan perubahan di dalam *closure* tidak memengaruhi nilai asli.

```mojo
def main():
    var snapshot_val = 42

    def frozen() {var snapshot_val} -> Int:
        return snapshot_val

    snapshot_val = 999
    print(frozen())  # 42  (menangkap nilai saat waktu definisi)
```

*Closure* menyalin `snapshot_val` ketika dibuat. Perubahan berikutnya pada `snapshot_val` di *scope* luar tidak memengaruhi salinan milik *closure*.

Bentuk implisit `{var}` menyalin setiap nilai luar yang dipakai:

```mojo
def main():
    var x = 10
    var y = 20

    def snap() {var} -> Int:
        return x + y

    x = 0
    y = 0
    print(snap())  # 30  (memakai nilai yang disalin)
```

Penangkapan salinan memanggil *copy initializer* nilai tersebut pada titik saat *closure* didefinisikan, sehingga tipe nilainya harus `ImplicitlyCopyable`. `List` bukan tipe tersebut: tangkap dengan `imm` atau `mut`, atau pindahkan dengan `var name^`. Untuk tipe yang salinannya mengalokasikan memori, seperti `String`, utamakan `imm` atau `mut` bila Anda tidak memerlukan salinan independen.

## Transfer capture: var name^

Gunakan `var name^` untuk mentransfer kepemilikan sebuah nilai ke dalam *closure*. *Closure* mengonsumsi *binding* luar, sehingga tidak bisa dipakai lagi setelah *closure* dibuat:

```mojo
def main():
    var data: List[Int] = [1, 2, 3]

    def take_data() {var data^}:
        print(data)

    take_data()  # [1, 2, 3]
    # data tidak bisa dipakai di sini: kepemilikan ditransfer ke closure
    # print(data)  # Hapus komentar untuk error: 'data' belum terinisialisasi setelah transfer
```

*Transfer capture* menghindari penyalinan sepenuhnya. Ini berguna untuk tipe yang mahal disalin atau untuk mentransfer kepemilikan tunggal.

Operator transfer `^` hanya bekerja dengan `var` atau nama polos di dalam *capture list*. `{mut name^}`, `{ref name^}`, dan `{imm name^}` merupakan *compiler error*.

## Mentransfer setiap capture: var^

*Capture list* `{var^}` mentransfer semua nilai luar yang direferensikan ke dalam *closure*. Seperti *closure* lainnya, nilai *closure* dapat disalin (*copyable*) jika setiap nilai yang ditangkap juga *copyable*.

Pada contoh berikut, `label` yang ditangkap adalah `String` (yang *copyable*), sehingga *closure* `tag` juga *copyable* dan bisa di-*assign* ke variabel baru:

```mojo
def main():
    var label = "sensor-1"

    def tag() {var^} -> String:
        return label

    var also_tag = tag  # menyalin closure (beserta capture-nya)
    print(tag())        # sensor-1
    print(also_tag())   # sensor-1
```

Saat Anda menyalin *closure* yang dibuat dengan `{var^}`, setiap nilai yang ditangkap disalin lagi melalui *copy initializer*-nya. Untuk *closure* yang menangkap nilai besar atau mahal, perhatikan biayanya.

Penyalinan tidak bergantung pada `{var^}`. *Closure* dengan *capture* `imm`, `mut`, atau `var` menyalin dengan cara yang sama ketika nilai yang ditangkapnya *copyable*.

## Mutabilitas ditentukan pemanggil: ref

Gunakan `{ref name}` ketika mutabilitas *closure* bergantung pada konteks pemanggil. Jika pemanggil menyediakan referensi *mutable*, *closure* menangkap secara *mutable*. Jika *immutable*, *closure* menangkap secara *immutable*.

Contoh berikut memakai `comptime if origin_of(items).mut` untuk memeriksa bagaimana *closure* menangkap nilai pada tiap *call site*:

```mojo
def show_mutability(ref items: List[Int]):
    def report() {ref items}:
        comptime if origin_of(items).mut:
            print("mut")
        else:
            print("immut")
    report()

# Tampilkan immutabilitas: `xs` memakai konvensi argumen `imm` default
def from_imm(xs: List[Int]):
    show_mutability(xs)  # xs adalah referensi immutable di sini

# Tampilkan mutabilitas: `xs` memakai konvens
