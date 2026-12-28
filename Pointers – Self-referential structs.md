# Struct Referensi-Diri (Self-referential Structs)

## General

Struktur data tertentu seperti *list*, *tree*, dan *graph* tidak cocok bila dibangun murni menggunakan semantik nilai (*value semantics*), karena setiap *node* perlu saling menunjuk satu sama lain. Di Mojo, sebuah *struct* tidak diperbolehkan menyimpan instans dari dirinya sendiri secara langsung—bahkan bila dibungkus dengan `Optional`—karena setiap *struct* wajib memiliki ukuran tata letak (*layout*) yang tetap saat kompilasi. Menyarangkan tipe secara rekursif akan membuat ukuran tipe membesar tanpa batas.

Solusi untuk membangun struktur data tersebut di Mojo adalah memadukan ***pointer***, **alokasi *heap***, dan **pembersihan memori secara manual**. Karena *pointer* selalu berukuran tetap, sebuah *node* dapat menunjuk ke *node* lain tanpa meledakkan ukuran tipenya.

### Pola Membangun dan Mengelola Node Referensi-Diri
1. **Mendefinisikan Alias Pointer & Status *Null*:** Gunakan alias tipe seperti `Pointer[Self, MutUnsafeUntrackedOrigin]` yang dibungkus dalam `Optional` untuk merepresentasikan tautan `next`. `MutUnsafeUntrackedOrigin` menandakan memori dialokasikan secara dinamis di luar pelacakan *lifetime checker*, sedangkan `Optional` menyediakan status *null* tanpa *overhead* memori tambahan.
2. **Alokasi dan Penulisan Node (`make_node`):** Pesan ruang dengan `alloc()`, lepaskan kepemilikan sementara memakai `unsafe_leak()` agar *node* dapat bertahan melewati *scope* fungsi, lalu tulis instans *node* ke alamat tersebut menggunakan `unsafe_write()`.
3. **Pembebasan Dua Langkah (`free_node`):** Panggil `unsafe_deinit_pointee()` terlebih dahulu untuk menjalankan *deinitializer* nilai yang disimpan (misalnya membebaskan *heap buffer* milik `String`), baru kemudian pasangkan kembali *pointer* ke `ThinAllocation` dengan *layout* `{length = 1}` dan bebaskan menggunakan `dealloc()`.
4. **Menautkan, Menelusuri, dan Membersihkan:** Saat menautkan *node* baru lewat `append()`, bebaskan rantai yang sudah ada terlebih dahulu jika mengganti `next`. Saat membersihkan rantai (`free_chain()`), selalu baca `current_ptr[].next` **sebelum** memanggil `free_node()` pada *node* saat ini. Untuk API *linked-list* yang aman di produksi, sembunyikan *raw pointer* di dalam *struct* induk dan bersihkan seluruh *node* secara otomatis di dalam metode `__deinit__`.

---

## Attributes

Tabel berikut merangkum komponen dan API utama dalam membangun *struct* referensi-diri di Mojo:

| Komponen / API | Modul / Tipe | Peran Utama | Catatan Penting |
| :--- | :--- | :--- | :--- |
| **`MutUnsafeUntrackedOrigin`** | Bawaan (*builtin*) | Menandai *pointer* ke memori dinamis yang tidak dilacak *lifetime checker*. | Pengembang wajib mengalokasikan dan membebaskan memori secara manual. |
| **`Optional[Pointer]`** | `std.collections.optional` | Merepresentasikan *pointer* yang bisa bernilai kosong (*null*). | Memiliki tata letak memori identik dengan *raw pointer* (tanpa *overhead*). |
| **`alloc()` & `unsafe_leak()`** | `std.memory` | Mengalokasikan ruang *heap* dan mengambil *raw pointer* dari `Allocation`. | Diperlukan agar *node* dapat bertahan lebih lama dari fungsi pembuatnya. |
| **`unsafe_write()`** | Metode `Pointer` | Menginisialisasi dan menulis nilai *node* ke memori yang baru dialokasikan. | Dipasangkan bersama `alloc(...).unsafe_leak()`. |
| **`unsafe_deinit_pointee()`** | Metode `Pointer` | Menjalankan *deinitializer* pada nilai yang tersimpan di dalam memori. | Wajib dipanggil sebelum `dealloc()` agar *resource* internal (mis. `String`) tidak bocor. |
| **`ThinAllocation` & `dealloc()`** | `std.memory` | Memasangkan kembali *raw pointer* dengan *layout* aslinya lalu membebaskannya. | Tidak otomatis menjalankan *deinitializer* pada isi *node*. |
| **`__deinit__(deinit self)`** | Metode *struct* | Membersihkan seluruh rantai *node* secara otomatis saat *struct* induk dihancurkan. | Menyembunyikan detail *raw pointer* dari pengguna API. |

---

## Examples

Berikut adalah 5 contoh kode bertahap untuk membangun dan mengelola *struct* referensi-diri di Mojo:

### 1. Definisi `Node` dengan Pointer Referensi-Diri
```mojo
struct Node[T: ImplicitlyCopyable & Writable & Deinitable](Movable):
    comptime NodePointer = Pointer[Self, MutUnsafeUntrackedOrigin]
    var value: Optional[Self.T]          # Nilai milik `Node`
    var next: Optional[Self.NodePointer]  # Pointer ke `Node` berikutnya

    def __init__(out self, value: Optional[Self.T] = None):
        self.value = value
        self.next = {}
```

### 2. Mengalokasikan dan Membuat Node Baru (`make_node`)
```mojo
from std.memory import alloc

@staticmethod
def make_node(value: Self.T) -> Self.NodePointer:
    var node_ptr = alloc[Self](...).unsafe_leak()
    node_ptr.unsafe_write(Self(value))
    return node_ptr
```

### 3. Membebaskan Node dalam Dua Langkah (`free_node`)
```mojo
from std.memory import ThinAllocation, dealloc

@staticmethod
def free_node(var node_ptr: Self.NodePointer):
    node_ptr.unsafe_deinit_pointee()
    dealloc(
        ThinAllocation(unsafe_owned_ptr=node_ptr).unsafe_with_layout(
            {length = 1}
        )
    )
```

### 4. Membersihkan Rantai Node Secara Aman (`free_chain`)
```mojo
def free_chain(self):
    var current = self.next
    while case .some(current_ptr) = current:
        # Baca pointer berikutnya SEBELUM membebaskan node saat ini
        var next_node = current_ptr[].next
        Self.free_node(current_ptr)
        current = next_node
```

### 5. Pembungkus `LinkedList` dengan Deinitializer Otomatis (`__deinit__`)
```mojo
struct LinkedList[T: ImplicitlyCopyable & Writable & Deinitable]:
    comptime _Node = Node[Self.T]
    var _head: Optional[Self._Node.NodePointer]

    def __deinit__(deinit self):
        var curr = self._head
        while case .some(curr_ptr) = curr:
            var next = curr_ptr[].next
            Self._Node.free_node(curr_ptr)
            curr = next
```

---

## Security and Privacy

- **Pencegahan *Use-After-Free*:** Di dalam `free_chain()` maupun `__deinit__()`, tautan `next` wajib dibaca terlebih dahulu sebelum `free_node()` dipanggil. Setelah `free_node()` selesai, *pointer* tersebut menjadi *dangling*, sehingga membacanya lagi akan memicu *use-after-free*.
- **Pencegahan Kebocoran Memori (*Memory Leak*):** Melewatkan langkah `unsafe_deinit_pointee()` sebelum `dealloc()` akan membocorkan *resource* yang dimiliki oleh isi *node* (seperti *heap buffer* milik `String`). Selain itu, *node* kepala (`list_head`) tetap berada di memori kecuali dibebaskan secara eksplisit atau ditangani oleh `__deinit__`.

---

## Technical Summary

- Referensi-diri langsung (`var next: Optional[Node]`) ditolak kompiler dengan *error* *Recursive reference* karena melanggar syarat ukuran *layout* statis pada *struct*.
- Penggunaan `Optional[Self.T]` pada *field* `value` memungkinkan konstruksi *node* "kosong" yang siap dipindahkan ke ruang memori yang baru dialokasikan.
- Menyatukan alokasi di `make_node()` dan pembebasan di `free_node()` membuat manajemen memori *pointer* jauh lebih mudah diaudit.

---

## Specifications

- **Konvensi *Trait* `Node`:** Pada contoh ini, tipe elemen `T` dibatasi dengan *trait* `ImplicitlyCopyable & Writable & Deinitable`, sedangkan `Node` memenuhi `Movable`.
- **Tata Letak `ThinAllocation`:** Pemasangan kembali *pointer* dari `unsafe_leak()` pada contoh ini menggunakan *layout* `{length = 1}`.
- **Pembebasan *Head*:** Pemanggilan `list_head[].free_chain()` hanya membebaskan *node-node* setelah *head*; *node* *head* sendiri tetap harus dibebaskan lewat `ListNode.free_node(list_head)`.

---

## Compatibility

- **Fitur Memori Mojo:** Menggunakan API manajemen memori tingkat rendah di `std.memory` (`Pointer`, `alloc`, `dealloc`, `ThinAllocation`, `MutUnsafeUntrackedOrigin`) dan `Optional`.

---

## References

https://mojolang.org/docs/manual/pointers/reference/
