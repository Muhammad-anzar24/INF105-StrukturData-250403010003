# LAPORAN PRAKTIKUM 10
## IMPLEMENTASI BINARY SEARCH TREE (BST) KUSTOM DAN SIMULASI AVL ROTATION

### A. IDENTITAS MAHASISWA

- Nama: [Muhammad Anzar]
- NIM: [250403010003]
- Kelas: [B]
- Mata Kuliah: Struktur Data

### B. TUJUAN PRAKTIKUM

1. Memahami implementasi Binary Search Tree (BST).
2. Memahami operasi insert, search, dan delete.
3. Memahami In-Order Traversal.
4. Memahami Balance Factor dan rotasi AVL.
5. Melakukan pengujian menggunakan unittest.

### C. HASIL PRAKTIKUM

#### 1. Tugas 1 – Konstruksi Dasar BST

Data yang dimasukkan:
`[50, 30, 70, 20, 40, 60, 80]`

Hasil Inorder Traversal:
`[20, 30, 40, 50, 60, 70, 80]`

Hasil pencarian:
- Pencarian 40: True
- Pencarian 99: False

#### 2. Tugas 2 – Operasi Penghapusan (Delete)

Pengujian dilakukan terhadap tiga kasus penghapusan:

- Kasus 1: Menghapus node tanpa anak (Leaf Node).
- Kasus 2: Menghapus node dengan satu anak.
- Kasus 3: Menghapus node dengan dua anak menggunakan In-Order Successor.

Root baru setelah penghapusan node 50: 60.

#### 3. Tugas 3 – Eksperimen Skewed BST dan AVL Rotation

Pengujian dilakukan dengan membandingkan BST Balanced dan BST Skewed.

BST Balanced:
- Data: [40, 20, 60, 10, 30, 50, 70]
- Tinggi pohon: 2
- Balance Factor root: 0

BST Skewed:
- Data: [10, 20, 30, 40, 50, 60, 70]
- Tinggi pohon: 6
- Balance Factor root: -6

Pengujian juga dilakukan menggunakan Right Rotation dan Left Rotation.

### D. DOKUMENTASI SCREENSHOT

#### 1. Hasil Eksekusi Program

![Hasil Program](screenshots/hasil_program.png)

#### 2. Hasil Pengujian Unittest

![Hasil Testing](screenshots/hasil_testing.png)

### E. JAWABAN PERTANYAAN ANALISIS

#### Analisis 1

Mengapa inorder_traversal() pada Binary Search Tree selalu menghasilkan urutan ascending?

Jawaban:

Karena Binary Search Tree memiliki aturan bahwa nilai pada subtree kiri lebih kecil daripada root, sedangkan nilai pada subtree kanan lebih besar daripada root. Inorder Traversal mengunjungi subtree kiri, root, kemudian subtree kanan (Left-Node-Right). Oleh karena itu, hasil traversal selalu terurut dari nilai terkecil ke terbesar.

#### Analisis 2

Di manakah letak In-Order Predecessor dan mengapa penggantian dengan salah satunya tetap menjaga properti BST?

Jawaban:

In-Order Predecessor merupakan simpul dengan nilai terbesar pada subtree kiri. Penggantian menggunakan predecessor tetap menjaga properti BST karena nilainya lebih kecil daripada root lama dan lebih besar daripada nilai lain di subtree kiri. Dengan demikian, aturan pengurutan BST tetap terjaga.

#### Analisis 3

Mengapa std::map di C++ dan TreeMap di Java lebih memilih Red-Black Tree dibandingkan AVL Tree?

Jawaban:

Red-Black Tree memiliki aturan keseimbangan yang lebih fleksibel sehingga operasi penyisipan dan penghapusan umumnya membutuhkan lebih sedikit rotasi. AVL Tree memiliki keseimbangan yang lebih ketat sehingga pencarian dapat sedikit lebih cepat. Red-Black Tree memberikan keseimbangan yang baik antara operasi pencarian, penyisipan, dan penghapusan.

### F. PENGUJIAN OTOMATIS

Pengujian dilakukan menggunakan perintah:

`python -m unittest test_praktikum_10.py`

Hasil pengujian:
- Jumlah pengujian: 5
- Status: OK
- Keterangan: Seluruh pengujian berhasil.

### G. KESIMPULAN

Berdasarkan praktikum yang telah saya lakukan, Binary Search Tree dapat digunakan untuk menyimpan dan mencari data secara terstruktur. Operasi insert, search, dan delete berhasil diimplementasikan. Selain itu, Balance Factor dan rotasi AVL membantu memahami proses penyeimbangan pohon. Pengujian otomatis dilakukan menggunakan unittest untuk memastikan fungsi program berjalan sesuai harapan.