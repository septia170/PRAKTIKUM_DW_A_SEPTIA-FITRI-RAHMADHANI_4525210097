# DASHBOARD AKADEMIK
## Praktikum Desain Web – Pertemuan 9
### Bootstrap Framework: Grid System dan Table Responsif

## 1. Identitas Mahasiswa
- **Nama:** Septia Fitri Rahmadhani
- **NPM:** 4525210097
- **Program Studi:** Teknik Informatika
- **Fakultas:** Teknik
- **Universitas:** Universitas Pancasila

## 2. Deskripsi Project
Dashboard Akademik merupakan halaman website yang dibuat menggunakan Bootstrap 5 untuk menampilkan informasi akademik secara terstruktur dan responsif. Dashboard ini menampilkan empat kartu statistik yang berisi informasi jumlah mahasiswa, jumlah dosen, program studi, dan mahasiswa aktif.

Selain itu, terdapat tabel data mahasiswa yang menampilkan 10 data dengan informasi NPM, nama, program studi, semester, status, dan aksi. Tampilan website dirancang agar dapat menyesuaikan ukuran layar HP, tablet, dan laptop.

## 3. Tujuan Praktikum
1. Memahami penggunaan framework Bootstrap 5.
2. Menghubungkan Bootstrap menggunakan CDN.
3. Memahami konsep grid system yang terdiri dari container, row, dan column.
4. Menerapkan breakpoint untuk membuat tampilan responsif.
5. Membuat empat kartu statistik menggunakan komponen Card.
6. Membuat tabel menggunakan class table-striped, table-hover, dan table-responsive.
7. Menerapkan utility classes, badge, dan button Bootstrap.
8. Memahami perubahan tata letak pada ukuran layar HP, tablet, dan laptop.

## 4. Teknologi yang Digunakan
- **HTML5:** Membuat struktur halaman Dashboard Akademik.
- **CSS3:** Mengatur tampilan tambahan website.
- **Bootstrap 5.3.8:** Mengatur grid system, komponen, utility classes, dan tampilan responsif melalui CDN.
- **Visual Studio Code:** Digunakan untuk menulis dan mengedit kode program.
- **Google Chrome:** Digunakan untuk menjalankan dan menguji website.

## 5. Fitur Dashboard

### A. Navbar
Menampilkan nama Dashboard Akademik dan keterangan Admin Akademik.

### B. Header
Menampilkan judul Dashboard Akademik dan informasi singkat mengenai isi dashboard.

### C. Empat Kartu Statistik
Menampilkan informasi akademik:
1. Total Mahasiswa: 1.250.
2. Total Dosen: 85.
3. Program Studi: 8.
4. Mahasiswa Aktif: 1.180.

### D. Tabel Data Mahasiswa
Menampilkan 10 data mahasiswa dengan kolom:
- Nomor.
- NPM.
- Nama.
- Program Studi.
- Semester.
- Status.
- Aksi.

### E. Badge
Digunakan untuk membedakan status mahasiswa, yaitu Aktif, Cuti, dan Nonaktif.

### F. Button
Menampilkan tombol Tambah Data, Detail, dan Lihat Semua Data sebagai elemen antarmuka dashboard.

### G. Footer
Menampilkan informasi hak cipta dan program studi.

## 6. Penerapan Bootstrap CDN

Bootstrap 5.3.8 dihubungkan melalui CDN pada bagian `<head>` menggunakan file CSS Bootstrap.

File JavaScript Bootstrap dipanggil melalui CDN pada bagian bawah `<body>`. CSS buatan sendiri ditempatkan setelah CSS Bootstrap agar dapat menyesuaikan tampilan bawaan Bootstrap.

## 7. Penerapan Grid System

Grid system Bootstrap digunakan untuk mengatur tata letak halaman dengan tiga bagian utama.

### A. Container
`container` digunakan untuk membatasi lebar konten dan menempatkan isi halaman agar berada di tengah. Pada website ini, container digunakan pada navbar, header, dan bagian utama dashboard.

### B. Row
`row` digunakan untuk membuat baris yang menampung beberapa kolom. Pada dashboard, row digunakan untuk mengelompokkan empat kartu statistik dalam satu baris responsif.

### C. Column
`column` digunakan untuk membagi ruang di dalam row. Class kolom mengatur lebar kartu berdasarkan ukuran layar menggunakan `col-12`, `col-md-6`, dan `col-lg-3`.

## 8. Penerapan Breakpoint Responsif

Breakpoint digunakan agar tampilan dashboard dapat menyesuaikan ukuran layar perangkat.

Class yang digunakan pada empat kartu statistik:

- `col-12`: Kartu ditampilkan dalam satu kolom pada layar kecil.
- `col-md-6`: Kartu ditampilkan dalam dua kolom mulai breakpoint medium.
- `col-lg-3`: Kartu ditampilkan dalam empat kolom mulai breakpoint large.

### A. Tampilan HP
Pada layar HP, empat kartu statistik ditampilkan dalam satu kolom sehingga setiap kartu memiliki lebar penuh. Tabel menggunakan table-responsive agar dapat digeser secara horizontal.

### B. Tampilan Tablet
Pada layar tablet, empat kartu statistik ditampilkan dalam dua kolom sehingga susunan kartu menjadi lebih ringkas dan teratur.

### C. Tampilan Laptop
Pada layar laptop, empat kartu statistik ditampilkan dalam empat kolom dalam satu baris. Tabel juga memiliki ruang yang lebih luas untuk menampilkan informasi mahasiswa.

## 9. Penerapan Utility Classes

Utility classes digunakan untuk mengatur tampilan tanpa harus membuat seluruh aturan CSS sendiri.

Class yang diterapkan antara lain:

| Class Bootstrap | Fungsi |
|---|---|
| `bg-primary` | Memberikan warna latar utama |
| `text-white` | Memberikan warna teks putih |
| `text-secondary` | Memberikan warna teks sekunder |
| `text-center` | Mengatur teks agar berada di tengah |
| `fw-bold` | Membuat teks menjadi tebal |
| `mt-4` | Memberikan margin atas |
| `mb-3` | Memberikan margin bawah |
| `py-3` | Memberikan padding atas dan bawah |
| `shadow-sm` | Memberikan bayangan ringan |
| `d-flex` | Mengatur elemen menggunakan Flexbox |
| `gap-2` | Memberikan jarak antar elemen |
| `align-middle` | Mengatur posisi vertikal isi tabel |

## 10. Penerapan Komponen Bootstrap

### A. Card
Card digunakan untuk menampilkan empat informasi statistik akademik, yaitu Total Mahasiswa, Total Dosen, Program Studi, dan Mahasiswa Aktif.

### B. Button
Button digunakan sebagai elemen tombol pada dashboard, seperti Tambah Data, Detail, dan Lihat Semua Data.

### C. Badge
Badge digunakan untuk memberikan tanda status mahasiswa dengan warna berbeda:
- Hijau untuk Aktif.
- Kuning untuk Cuti.
- Merah untuk Nonaktif.

## 11. Penerapan Tabel Responsif

Tabel data mahasiswa menggunakan beberapa class Bootstrap:

- `table`: Memberikan tampilan dasar tabel.
- `table-striped`: Memberikan warna selang-seling pada baris tabel.
- `table-hover`: Memberikan efek ketika kursor diarahkan ke baris tabel.
- `table-responsive`: Memungkinkan tabel digeser secara horizontal pada layar kecil.
- `align-middle`: Mengatur posisi isi tabel agar sejajar secara vertikal.

Tabel menampilkan minimal 10 data mahasiswa sesuai ketentuan tugas praktikum.

## 12. Struktur Folder Project

```text
pertemuan 9/
├── index.html
├── README.md
├── css/
│   └── style.css
└── screenshot/
    ├── HP.png
    ├── Tablet.png
    └── Laptop.png
```

## 13. Cara Menjalankan Website
1. Buka folder project menggunakan Visual Studio Code.
2. Pastikan file index.html, folder css, dan folder screenshot tersedia.
3. Buka file index.html.
4. Klik kanan dan pilih Open with Live Server.
5. Website Dashboard Akademik akan ditampilkan melalui browser.
6. Pastikan komputer terhubung ke internet agar Bootstrap CDN dapat dimuat.
7. Uji tampilan website menggunakan ukuran layar HP, tablet, dan laptop.

## 14. Perubahan, Masalah, dan Solusi

Pada praktikum Desain Web Pertemuan 9, saya membuat halaman Dashboard Akademik menggunakan Bootstrap 5.3.8 melalui CDN. Halaman ini berisi navbar, header, empat kartu statistik, tabel data mahasiswa sebanyak 10 baris, badge status, button, dan footer.

Perubahan yang dilakukan adalah menerapkan grid system menggunakan container, row, dan column untuk mengatur tata letak halaman. Saya menggunakan breakpoint `col-12`, `col-md-6`, dan `col-lg-3` agar empat kartu statistik dapat berubah menjadi satu kolom pada HP, dua kolom pada tablet, dan empat kolom pada laptop. Selain itu, tabel menggunakan class table-striped, table-hover, dan table-responsive agar tampilannya lebih teratur dan dapat menyesuaikan layar perangkat.

Masalah yang ditemukan adalah tampilan tabel memiliki banyak kolom sehingga dapat melebihi lebar layar HP. Selain itu, susunan kartu statistik perlu disesuaikan agar tetap rapi pada ukuran layar yang berbeda. Solusi yang dilakukan adalah menggunakan table-responsive agar tabel dapat digeser secara horizontal serta menerapkan grid system dan breakpoint Bootstrap untuk mengatur susunan kartu statistik.

Pengujian dilakukan pada tiga ukuran layar, yaitu HP, tablet, dan laptop. Hasil pengujian menunjukkan bahwa tata letak kartu statistik dapat menyesuaikan ukuran layar dan tabel tetap dapat diakses pada perangkat dengan layar kecil.

## 15. Dokumentasi Screenshot

Dokumentasi hasil pengerjaan terdiri dari:

1. **HP.png:** Menampilkan dashboard pada ukuran layar HP dengan empat kartu statistik dalam satu kolom.
2. **Tablet.png:** Menampilkan dashboard pada ukuran layar tablet dengan empat kartu statistik dalam dua kolom.
3. **Laptop.png:** Menampilkan dashboard pada ukuran layar laptop dengan empat kartu statistik dalam empat kolom.

## 16. Kesimpulan

Melalui praktikum Pertemuan 9, saya memahami penggunaan Bootstrap 5 untuk membuat halaman website yang responsif. Saya dapat menerapkan grid system menggunakan container, row, dan column, serta menggunakan breakpoint untuk menyesuaikan tampilan pada HP, tablet, dan laptop.

Saya juga memahami penggunaan komponen Card, Button, Badge, utility classes, dan tabel responsif. Dengan penerapan Bootstrap, pembuatan tampilan dashboard menjadi lebih terstruktur dan mudah disesuaikan dengan berbagai ukuran layar.

**Copyright © 2026 Septia Fitri Rahmadhani.**
