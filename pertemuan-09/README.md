# LAPORAN PRAKTIKUM 09

## Konstruksi Binary Tree Kustom & Algoritma Traversal (DFS & BFS)

### Identitas Mahasiswa
- Nama: [Muhammad Anzar]
- NIM: [250403010003]
- Kelas: [A]
- Mata Kuliah: Struktur Data

### 1. Implementasi Binary Tree
Membuat Binary Tree menggunakan Python dengan fitur:
- TreeNode
- BinaryTree
- Menghitung tinggi pohon
- Menghitung jumlah node
- Menghitung jumlah daun

### 2. Implementasi DFS
- Pre-Order
- In-Order
- Post-Order

### 3. Implementasi BFS
Menggunakan Level-Order Traversal dengan struktur data LinkedQueue.

### 4. Rekonstruksi Binary Tree
Membangun Binary Tree menggunakan urutan Pre-Order dan In-Order.

### 5. Studi Kasus Ukuran Direktori
Menghitung total ukuran direktori menggunakan rekursi.

Hasil perhitungan:
- Skripsi.pdf = 2.400 KB
- Laporan.docx = 600 KB
- Video_Demo.mp4 = 15.000 KB

**Total ukuran direktori = 18.000 KB**
![Hasil Eksekusi Program](screenshots/hasil_program.png)
### 6. Hasil Pengujian
Seluruh 4 pengujian otomatis berhasil dijalankan.

Hasil: `Ran 4 tests — OK`
![Hasil Unit Test](screenshots/hasil_testing.png)

### 7. Analisis

**Pertanyaan 1: Termasuk kategori pohon apakah struktur tersebut?**

Struktur tersebut bukan Full Binary Tree karena terdapat satu node yang hanya memiliki satu anak, yaitu node C. Struktur tersebut juga bukan Complete Binary Tree dan Perfect Binary Tree.

**Pertanyaan 2: Mengapa penghitungan ukuran folder menggunakan Post-Order?**

Karena Post-Order mengunjungi anak terlebih dahulu sebelum node induknya. Dengan demikian, ukuran seluruh file dan subfolder dapat dihitung sebelum dijumlahkan ke folder induk.

**Pertanyaan 3: Apakah Pre-Order dan Post-Order saja cukup untuk merekonstruksi pohon secara unik?**

Tidak selalu. Pre-Order dan Post-Order saja tidak cukup untuk merekonstruksi semua Binary Tree secara unik.

### 8. Kesimpulan
Praktikum ini membantu memahami implementasi Binary Tree, algoritma DFS, BFS, rekonstruksi pohon, serta penerapan rekursi untuk menghitung ukuran direktori.