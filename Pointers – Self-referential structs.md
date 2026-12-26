# Struct referensi-diri (Self-referential structs)

Beberapa struktur data kurang cocok dengan semantik nilai (*value semantics*). *List*, *tree*, dan *graph* semuanya membutuhkan *node* yang saling menunjuk. Anda tidak bisa membangunnya dengan menyarangkan satu nilai di dalam nilai lain, karena tipenya akan terus membesar tanpa batas.

Di Mojo, Anda membangun bentuk-bentuk ini dengan *pointer*, alokasi *heap*, dan pembersihan manual. Idenya mungkin terasa baru pada awalnya, tetapi polanya tetap sederhana begitu Anda melihatnya langkah demi langkah.

## Hindari referensi-diri langsung

Mojo tidak mengizinkan Anda membuat tipe yang menyimpan instans dari dirinya sendiri, bahkan saat disarangkan di dalam `Optional`:

```mojo
struct Node:
    var value: String
    var next: Optional[Node]  # ERROR: Recursive reference
    # ...
```

Setiap *struct* memiliki tata letak (*layout*) tetap. Jika `Node` menyimpan `Node` lain secara langsung, kompiler tidak akan tahu berapa banyak ruang yang harus dipesan. *Field* `Optional` tidak membantu, karena nilai luar tetap membutuhkan ruang untuk nilai di dalamnya.

*Pointer* menyelesaikan masalah ini. *Pointer* memiliki ukuran tetap, dan memungkinkan nilai saling menunjuk tanpa meledakkan ukuran tipe.

## Menambahkan pointer referensi-diri

Kode berikut menunjukkan cara menyiapkan *node* yang dapat menunjuk ke tipenya sendiri. Contoh ini memberi Anda tipe *node* dengan slot nilai dan satu tautan ke *node* berikutnya:

```mojo
struct Node[T: ImplicitlyCopyable & Writable & Deinitable](
    Movable
):
    comptime NodePointer = Pointer[Self, MutUnsafeUntrackedOrigin]
    var value: Optional[Self.T]          # Nilai milik `Node`
    var next: Optional[Self.NodePointer]  # Pointer ke `Node` berikutnya

    # Menggunakan nilai `Optional` untuk mengizinkan konstruksi `Node` "kosong"
    # yang dapat dipindahkan ke memori yang baru dialokasikan
    def __init__(out self, value: Optional[Self.T] = None):
        self.value = value
        self.next = {}
```

Kode ini mendefinisikan alias tipe khusus `NodePointer` yang dibangun di atas `Pointer`.

`MutUnsafeUntrackedOrigin` memungkinkan *pointer* merepresentasikan memori yang dialokasikan secara dinamis dan tidak dilacak oleh *lifetime checker*. Anda perlu mengalokasikan sekaligus men-*deallocate* memori sesuai kebutuhan.

*Field* `next` bertipe `Optional[Self.NodePointer]` karena sebuah *node* bisa saja menaut ke *node* lain atau tidak. `Pointer` bersifat *non-nullable*, sehingga `Optional` menyediakan status *null*. `Optional[Pointer]` memiliki tata letak memori yang sama dengan *raw pointer*, sehingga tidak ada *overhead*. Untuk detail pola ini, lihat **Working with nullability**.

Nilai *optional* memungkinkan Anda membuat *node* "kosong", sehingga alokasi memori `Node` baru dapat dipindahkan ke tempatnya.

## Membangun node

Berikut pola utama yang bisa Anda pakai di banyak struktur referensi:

1. Alokasikan ruang.
2. Konstruksi *node* yang memegang nilai.
3. Tulis *node* tersebut ke memori yang dialokasikan.
4. Kembalikan *pointer*-nya.

Contoh penerapan pola tersebut:

```mojo
from std.memory import alloc

@staticmethod
def make_node(value: Self.T) -> Self.NodePointer:
    var node_ptr = alloc[Self](...).unsafe_leak()
    node_ptr.unsafe_write(Self(value))
    return node_ptr
```

Dalam kasus ini, mengonstruksi *node* (`Self(value)`) cukup sederhana sehingga langsung di-*inline* dengan pemanggilan `unsafe_write()`.

Pendekatan "alokasikan ruang, inisialisasi, dan tulis" ini membuat struktur berbasis *pointer* yang aman di Mojo. `alloc()` mengembalikan `Allocation`, sebuah *handle* pemilik yang diwajibkan kompiler untuk Anda lepaskan sebelum keluar dari *scope*. Itu *default* yang tepat, tetapi *node* harus bertahan lebih lama dari fungsi yang mengalokasikannya, sehingga `make_node()` memanggil `unsafe_leak()` untuk mengambil *raw pointer* dari *handle* tersebut. *Leaking* memindahkan tanggung jawab memori kepada Anda—lihat **More memory allocation patterns** untuk mengetahui kapan memilih tiap pendekatan.

## Membebaskan node

Melepaskan *node* membutuhkan dua langkah: hancurkan nilai yang tersimpan di memori, lalu lepaskan memorinya sendiri. Karena `make_node()` mengembalikan *raw pointer*, Anda perlu memasangkan kembali *pointer* yang di-*leak* dengan *layout* saat dialokasikan agar mendapat `Allocation` yang bisa dikonsumsi `dealloc()`:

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

Kedua langkah ini dipisah karena `dealloc()` melepaskan memori tanpa menjalankan *deinitializer* pada apa pun yang disimpan memori tersebut. Melewatkan `unsafe_deinit_pointee()` akan membocorkan apa pun yang dimiliki nilai *node*, yang pada kasus ini adalah *heap buffer* milik `String`.

Setiap tempat yang menghapus *node* memanggil satu metode ini, sehingga pasangan `make_node()` dan `free_node()` tetap mudah diaudit.

## Menautkan node

Untuk menautkan *node*, buat *node* baru lalu atur *pointer* `next` agar menunjuk ke sana. Contoh ini menunjukkan cara `append()` *node* baru memakai nilai yang diberikan. Jika *node* berikutnya sudah ada, kode akan membebaskannya sebelum menautkan *node* baru:

```mojo
def append(mut self, value: Self.T):
    # Bebaskan rantai jika mengganti `next`
    if case .some(next_ptr) = self.next:
        next_ptr[].free_chain()
        Self.free_node(next_ptr)
    self.next = Self.make_node(value)
```

## Menelusuri list

Untuk menelusuri *list*, ikuti rantainya hingga mencapai akhir. Kode rekursif membuat ini mudah dibaca. Contoh ini mencetak nilai yang tersimpan pada tiap *node*:

```mojo
@staticmethod
def print_list(node: Optional[Self.NodePointer]):
    match node:
        case .none:
            print("Empty list")
        case .some(node_ptr):
            var current_value: Optional[Self.T] = node_ptr[].value
            if case .some(value) = current_value:
                print(value, end=" ")
            if case .some(next_ptr) = node_ptr[].next:
                Self.print_list(next_ptr)
            else:
                print()
```

Polanya sederhana: periksa nilai, cetak jika ada, lalu pindah ke tautan berikutnya. Contoh ini memakai *static method*, tetapi Anda juga bisa mengimplementasikannya sebagai *instance method*.

## Pembersihan (Cleaning up)

Karena Anda mengalokasikan tiap *node* sendiri, Anda juga bertanggung jawab membebaskannya. Pembersihan ini menelusuri rantai dan membebaskan tiap *node* setelah menghancurkan *pointee*-nya:

```mojo
def free_chain(self):
    var current = self.next
    while case .some(current_ptr) = current:
        var next_node = current_ptr[].next
        Self.free_node(current_ptr)
        current = next_node
```

Perhatikan bahwa *loop* membaca `current_ptr[].next` sebelum membebaskan *node*. Begitu `free_node()` kembali, *pointer* menjadi *dangling* dan membaca melaluinya akan menjadi *use-after-free*.

*Node* "head" tetap teralokasi kecuali Anda membebaskannya sendiri secara eksplisit:

```mojo
list_head[].free_chain()
ListNode.free_node(list_head)
```

## Deinitializer

Saat membangun struktur data Mojo yang sesungguhnya, Anda biasanya menginginkan API aman yang menyembunyikan *raw pointer* dari pengguna. Pada tipe *linked-list* yang lengkap (bukan sekadar demo kecil *node* yang bisa ditautkan), *list* induk menangani alokasi dan pembebasan *node*. Karena memilikinya, ia juga melakukan pembersihan di dalam *deinitializer*-nya.

Berikut contoh kecil yang menunjukkan cara men-*deinitialize* `self`:

```mojo
struct LinkedList[T: ImplicitlyCopyable & Writable & Deinitable]:
    comptime _Node = Node[Self.T]
    var _head: Optional[Self._Node.NodePointer]

    def __deinit__(deinit self):
        """Bersihkan list dengan membebaskan semua node.

        Lihat juga:
        "Choose the form of the Destructor!"
        -- Gozer, "Ghostbusters" (1984).
        """
        var curr = self._head
        while case .some(curr_ptr) = curr:
            var next = curr_ptr[].next
            Self._Node.free_node(curr_ptr)
            curr = next
```

## Menggabungkan semuanya

```mojo
from std.memory import alloc, ThinAllocation, dealloc

comptime Element = String  # Sesuaikan untuk tipe Anda
comptime ListNode = Node[Element]

struct Node[T: ImplicitlyCopyable & Writable & Deinitable](Movable):
    comptime NodePointer = Pointer[Self, MutUnsafeUntrackedOrigin]
    var value: Optional[Self.T]          # Nilai milik `Node`
    var next: Optional[Self.NodePointer]  # Pointer ke `Node` berikutnya

    # Menggunakan nilai `Optional` untuk mengizinkan konstruksi `Node` "kosong"
    # yang dapat dipindahkan ke memori yang baru dialokasikan
    def __init__(out self, value: Optional[Self.T] = None):
        self.value = value
        self.next = {}

    # Mengonstruksi `Node` dengan `value` memakai alokasi heap dan
    # mengembalikan pointer ke `Node` baru.
    @staticmethod
    def make_node(value: Self.T) -> Self.NodePointer:
        var node_ptr = alloc[Self](...).unsafe_leak()
        node_ptr.unsafe_write(Self(value))
        return node_ptr

    # Menghancurkan pointee, lalu melepaskan alokasi heap `Node` dengan
    # memasangkan kembali pointer yang di-leak ke layout saat dialokasikan.
    @staticmethod
    def free_node(var node_ptr: Self.NodePointer):
        node_ptr.unsafe_deinit_pointee()
        dealloc(
            ThinAllocation(unsafe_owned_ptr=node_ptr).unsafe_with_layout(
                {length = 1}
            )
        )

    # Mengonstruksi `Node` dengan memori teralokasi, meng-assign nilai,
    # menautkan pointer ke `self.next`. Mengganti `next` yang sudah ada.
    def append(mut self, value: Self.T):
        # Bebaskan rantai jika mengganti `next`
        if case .some(next_ptr) = self.next:
            next_ptr[].free_chain()
            Self.free_node(next_ptr)
        self.next = Self.make_node(value)

    # Mencetak list mulai dari pointee pointer ini
    @staticmethod
    def print_list(node: Optional[Self.NodePointer]):
        match node:
            case .none:
                print("Empty list")
            case .some(node_ptr):
                var current_value: Optional[Self.T] = node_ptr[].value
                if case .some(value) = current_value:
                    print(value, end=" ")
                if case .some(next_ptr) = node_ptr[].next:
                    Self.print_list(next_ptr)
                else:
                    print()

    # Melepaskan semua pointee `Node` yang dialokasikan berurutan. Tidak melepas self.
    def free_chain(self):
        var current = self.next
        while case .some(current_ptr) = current:
            var next_node = current_ptr[].next
            Self.free_node(current_ptr)
            current = next_node

def main():
    var values: List[Element] = ["one", "one", "two", "three", "five", "eight"]
    var list_head = ListNode.make_node(values[0])
    var current = list_head
    for idx in range(1, len(values), 1):
        current[].append(values[idx])
        if case .some(next_ptr) = current[].next:
            current = next_ptr
    ListNode.print_list(list_head)
    # Contoh pembersihan. Pada program berumur pendek, OS mengambil kembali memori
    # saat keluar
    list_head[].free_chain()
    ListNode.free_node(list_head)
```

Output:

```text
one one two three five eight
```

## Langkah berikutnya

Pelajari lebih lanjut tentang *pointer* dan keamanan memori pada panduan **using pointers** serta aturan *lifetime* dan *origin* di Mojo. Pelajari juga cara mengelola pembersihan pada dokumentasi *deinitializer* Mojo.
