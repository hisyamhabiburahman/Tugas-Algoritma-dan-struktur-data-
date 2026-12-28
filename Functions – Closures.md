# Closures (Klosur)

> **Catatan Perkembangan Fitur**
>
> *Closure* telah lama menjadi komponen inti dalam bahasa Mojo yang dimanfaatkan secara luas di seluruh pustaka standar (*standard library*) dan infrastruktur *kernel*.
>
> Kini Mojo hadir dengan pembaruan sintaks *capture-list*. Seluruh contoh kode pada dokumentasi ini mengikuti rancangan perilaku kompiler yang baru.

## General

Secara sederhana, *closure* merupakan sebuah fungsi yang dikemas bersama data atau nilai dari lingkungan (*scope*) di sekitarnya. Anda dapat membuatnya di suatu bagian kode, lalu mengirimkannya ke bagian lain untuk dieksekusi sambil tetap membawa data yang telah ditangkap (*captured*). Di balik layar, kompiler mengonversi *closure* menjadi tipe data khusus yang menggabungkan logika fungsi sekaligus ruang penyimpanannya. Dengan begitu, bagian kode yang menjalankannya tidak perlu mengetahui asal-usul data tersebut.

Mekanisme ini mempermudah *closure* membawa *state* maupun konfigurasi ke proses yang dijalankan di waktu atau tempat berbeda. Interaksi *closure* dengan data yang ditangkap diatur melalui konvensi penangkapan (*capture conventions*), sehingga pengembang dapat memilih antara referensi *read-only*, referensi *mutable*, penyalinan nilai (*copy*), atau pemindahan kepemilikan (*move*).

Sekilas, *closure* di Mojo menyerupai fungsi bersarang (*nested function*), namun perbedaannya terletak pada penggunaan tanda kurung kurawal setelah daftar parameter. Bagian ini disebut *capture list*, yang berfungsi mendeklarasikan variabel luar apa saja yang diambil beserta cara *closure* memperlakukannya. Melalui deklarasi ini, kompiler dapat menjaga keamanan pengelolaan memori dan mencegah ambiguitas. Tanpa adanya *capture list*, fungsi di dalam tidak diizinkan mengakses variabel milik fungsi yang membungkusnya.

### Peran Penting Closures
*Closure* memungkinkan pemisahan antara tahap mendefinisikan instruksi dan tahap mengeksekusinya. Anda cukup membungkus logika beserta data pendukungnya dalam satu paket, lalu meneruskannya untuk dijalankan belakangan, di lokasi kode berbeda, bahkan pada perangkat keras (*hardware*) lain. Pola inilah yang menjadi fondasi ekspresi komputasi di Mojo.

### Capture List
Penulisan seperti `{imm x, mut y}` memberikan instruksi eksplisit kepada kompiler mengenai perlakuan variabel luar di dalam *closure*. Pada contoh tersebut, `x` diambil sebagai referensi tetap (*immutable*) sehingga hanya dapat dibaca, sedangkan `y` diambil sebagai referensi yang dapat diubah (*mutable*) sehingga perubahannya ikut berdampak ke *scope* luar.

Karena Mojo dirancang sebagai bahasa pemrograman sistem, setiap penangkapan nilai wajib ditulis secara eksplisit. Kejelasan mengenai apakah sebuah *closure* hanya membaca, menyalin, atau mengambil alih kepemilikan data sangat krusial bagi kinerja maupun akurasi program.

---

## Attributes

Tabel berikut merangkum berbagai konvensi penangkapan (*capture conventions*) yang tersedia pada *capture list* Mojo:

| Konvensi | Bentuk Eksplisit | Bentuk Implisit | Penjelasan |
| :--- | :--- | :--- | :--- |
| **Immutable reference** | `{imm name}` | `{imm}` | Mengambil referensi *read-only*. *Closure* akan selalu membaca nilai paling baru dari variabel asli, termasuk jika nilainya berubah setelah *closure* dibuat. |
| **Mutable reference** | `{mut name}` | `{mut}` | Mengambil referensi *mutable*. Modifikasi yang dilakukan di dalam *closure* akan langsung mengubah variabel aslinya di *scope* luar. |
| **Copy** | `{var name}` | `{var}` | Menyalin nilai secara terpisah tepat saat *closure* didefinisikan. Perubahan pada variabel asal tidak memengaruhi salinan di dalam *closure*, begitu pula sebaliknya. |
| **Transfer (Move)** | `{var name^}` | `{var^}` | Memindahkan hak kepemilikan data ke dalam *closure* tanpa proses penyalinan. Variabel asalnya langsung dianggap tidak berlaku dan tak bisa diakses lagi. |
| **Caller-determined** | `{ref name}` | — | Sifat mutabilitasnya menyesuaikan konteks pihak pemanggil (menjadi *mutable* bila diberi referensi *mutable*, dan menjadi *immutable* bila diberi referensi *immutable*). |

**Poin Tambahan:**
- **Syarat Penyalinan (`var`):** Karena penangkapan salinan memicu *copy initializer* saat *closure* dibentuk, tipe datanya wajib memenuhi `ImplicitlyCopyable`. Tipe seperti `List` tidak mendukung ini (gunakan `imm`, `mut`, atau `var name^`). Sementara untuk tipe yang mengalokasikan memori saat disalin seperti `String`, sebaiknya pilih `imm` atau `mut` jika salinan terpisah tidak dibutuhkan.
- **Batasan Operator Transfer (`^`):** Operator ini hanya sah dipasangkan dengan `var` atau nama variabel polos di dalam *capture list*. Menulis `{mut name^}`, `{ref name^}`, atau `{imm name^}` akan memicu *compiler error*.
- **Penyalinan Closure:** Sebuah *closure* bisa disalin (*copyable*) selama seluruh nilai yang ditangkapnya juga bersifat *copyable*. Ketika *closure* hasil `{var^}` disalin, setiap data di dalamnya ikut disalin ulang melalui *copy initializer*-nya. Perilaku penyalinan ini berlaku serupa untuk konvensi `imm`, `mut`, maupun `var`.

---

## Examples

Berikut lima contoh penggunaan *closure* dalam kode Mojo:

### 1. Capture Referensi Immutable (`imm`)
```mojo
def main():
    var multiplier = 3

    def scale(x: Int) {imm multiplier} -> Int:
        return x * multiplier

    print(scale(5))  # 15
```

### 2. Referensi Immutable dan Pembaruan State Aktif (`imm`)
```mojo
def main():
    var limit = 10

    def check(x: Int) {imm limit} -> Bool:
        return x < limit

    print(check(5))   # True
    limit = 3
    print(check(5))   # False  (membaca nilai limit terbaru)
```

### 3. Menangkap Berdasarkan Referensi Mutable (`mut`)
```mojo
def main():
    var total = 0

    def accumulate(x: Int) {mut total}:
        total += x

    accumulate(10)
    accumulate(20)
    print(total)  # 30
```

### 4. Menangkap Berdasarkan Salinan (`var`)
```mojo
def main():
    var snapshot_val = 42

    def frozen() {var snapshot_val} -> Int:
        return snapshot_val

    snapshot_val = 999
    print(frozen())  # 42  (memakai nilai saat closure didefinisikan)
```

### 5. Transfer Kepemilikan (`var name^`)
```mojo
def main():
    var data: List[Int] = [1, 2, 3]

    def take_data() {var data^}:
        print(data)

    take_data()  # [1, 2, 3]
    # data tidak bisa dipakai lagi karena kepemilikannya sudah berpindah ke closure
    # print(data)  # Aktifkan baris ini untuk melihat error 'data' belum terinisialisasi
```

---

## Security and Privacy

- **Keamanan Memori & Kepemilikan:** Kewajiban menuliskan *capture list* secara eksplisit memudahkan kompiler memantau variabel mana yang dibaca, disalin, atau diambil kepemilikannya, sehingga mencegah kesalahan akses dan ambiguitas.
- **Mencegah Akses Pasca-Transfer:** Melalui mekanisme `var name^`, variabel di *scope* luar langsung berstatus belum terinisialisasi setelah kepemilikannya dipindahkan, sehingga meminimalkan risiko *use-after-move*.
- **Menjaga Keutuhan State:** Konvensi `imm` membatasi *closure* agar hanya memiliki akses baca (*read-only*), sementara `var` mengisolasi data sebagai salinan terpisah agar tidak terdampak perubahan dari luar.

---

## Technical Summary

- *Closure* dikompilasi menjadi tipe data terpadu yang menyimpan logika eksekusi beserta data tangkapannya.
- Memisahkan proses pendefinisian tugas dari eksekusinya agar bisa dijalankan di waktu, lokasi, atau *hardware* yang berbeda.
- Pada penggunaan `{ref name}`, sifat mutabilitas dapat dicek saat kompilasi (*compile-time*) memakai `comptime if origin_of(items).mut:`.

---

## Specifications

- **Letak Sintaks Capture List:** Tanda `{...}` ditulis tepat setelah daftar argumen fungsi bersarang dan sebelum deklarasi tipe kembalian (`-> ReturnType:`).
- **Persyaratan Trait Salinan:** Penangkapan dengan `var` menuntut tipe data mengimplementasikan `ImplicitlyCopyable`.
- **Ketentuan Transfer Kepemilikan:** Operator `^` hanya diperbolehkan untuk `var` atau nama variabel polos di dalam *capture list*.

---

## Compatibility

- **Standard Library & Infrastruktur Kernel Mojo:** Telah terintegrasi dan dipakai secara menyeluruh di *standard library* serta infrastruktur *kernel* Mojo.
- **Kompiler Mojo:** Mengikuti sintaks *capture-list* terbaru sesuai desain ulang kompiler Mojo.
- **Dukungan Lintas Hardware:** Memfasilitasi pengiriman paket tugas dan data untuk dieksekusi di beragam *hardware*.

---

## References

https://mojolang.org/docs/manual/functions/closures/
