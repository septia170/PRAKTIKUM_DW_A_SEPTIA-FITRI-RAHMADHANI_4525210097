# TUGAS PRAKTIKUM 4 – DESAIN WEB
## Modifikasi Profil Mahasiswa dengan HTML dan External CSS

### 1. Identitas Mahasiswa
- Nama: Septia Fitri Rahmadhani
- NIM: 4525210097
- Program Studi: Teknik Informatika
- Mata Kuliah: Praktikum Desain Web
- Pertemuan: 4

### 2. Tujuan Praktikum
Tujuan praktikum ini adalah membangun ulang halaman profil mahasiswa menggunakan HTML dan External CSS dengan menerapkan konsep Box Model, Class, ID, Flexbox, dan Responsive Layout.

### 3. Struktur Folder
```text
PRAK4_DW A_4525210097_Septia Fitri Rahmadhani/
│
├── README.md
│
├── Dokumentasi/
│   └── images/
│       ├── desktop.jpeg
│       └── mobile.png
│
└── profil/
    ├── index.html
    └── style.css
```

### 4. Teknologi yang Digunakan
1. HTML5 untuk membuat struktur halaman website.
2. CSS3 untuk mengatur tampilan website.
3. External CSS untuk memisahkan kode CSS dari HTML.
4. Flexbox untuk mengatur tata letak elemen.
5. Media Query untuk membuat tampilan responsif.

### 5. Penerapan Materi Praktikum

**A. External CSS**

Memisahkan kode HTML dan CSS menjadi dua file, yaitu index.html dan style.css. File CSS dihubungkan menggunakan tag link pada bagian head HTML.

**B. Box Model**

Menerapkan empat bagian Box Model, yaitu:
- Content: isi dari elemen.
- Padding: jarak antara isi dan batas elemen.
- Border: garis tepi elemen.
- Margin: jarak antara elemen dengan elemen lainnya.

**C. Class Reusable**

Menggunakan class yang dapat digunakan kembali pada beberapa elemen, seperti:
- `.section-shell` untuk mengatur jarak dan area bagian halaman.
- `.button` untuk mengatur tampilan tombol.

**D. Responsive Layout**

Menggunakan Media Query dengan ukuran layar di bawah 768px agar tampilan website dapat menyesuaikan perangkat mobile.

### 6. Perubahan yang Dilakukan
1. Mengatur header agar tetap berada di bagian atas menggunakan position sticky.
2. Menggunakan Flexbox untuk mengatur posisi judul dan navigasi.
3. Mengatur warna dan ukuran teks pada halaman.
4. Mengatur jarak menggunakan margin dan padding.
5. Menambahkan border dan border-radius pada elemen.
6. Mengatur tampilan kartu proyek menggunakan Flexbox.
7. Menambahkan efek bayangan menggunakan box-shadow.
8. Menambahkan efek hover pada kartu proyek.
9. Mengubah bentuk tombol menjadi lonjong menggunakan border-radius.
10. Mengatur perubahan warna tombol ketika kursor diarahkan ke tombol.
11. Mengatur tampilan footer agar lebih rapi.
12. Menyesuaikan tampilan website pada perangkat mobile menggunakan Media Query.

### 7. Dokumentasi
Dokumentasi hasil praktikum disimpan dalam folder Dokumentasi/images.

- desktop.jpeg: Screenshot hasil tampilan website pada desktop.
- mobile.png: Screenshot hasil tampilan website pada perangkat mobile.

Screenshot sebelum perubahan ditambahkan untuk memperlihatkan perbandingan tampilan website sebelum dan sesudah dimodifikasi.

### 8. Masalah dan Solusi

**Masalah 1:** Tampilan website kurang sesuai ketika dibuka melalui perangkat mobile.

**Solusi:** Menggunakan Media Query untuk menyesuaikan tata letak, ukuran teks, dan susunan kartu proyek.

**Masalah 2:** Kode HTML dan CSS sulit dikelola jika digabungkan dalam satu file.

**Solusi:** Memisahkan kode HTML dan CSS menjadi file index.html dan style.css.

**Masalah 3:** Susunan kartu proyek kurang rapi pada layar kecil.

**Solusi:** Menggunakan Flexbox dan Media Query agar kartu proyek tersusun menjadi satu kolom pada perangkat mobile.

### 9. Cara Menjalankan Program
1. Ekstrak folder project.
2. Buka folder project menggunakan Visual Studio Code.
3. Buka folder profil.
4. Pastikan file index.html dan style.css berada dalam satu folder.
5. Jalankan file index.html melalui browser.
6. Periksa tampilan website pada desktop dan perangkat mobile.

### 10. Kesimpulan
Berdasarkan praktikum Pertemuan 4, saya dapat memahami penggunaan External CSS untuk memisahkan struktur HTML dan tampilan CSS. Saya juga mempelajari penerapan Box Model, Class, ID, Flexbox, dan Media Query. Dengan penerapan materi tersebut, halaman profil mahasiswa menjadi lebih rapi, terstruktur, dan responsif ketika dibuka melalui perangkat desktop maupun mobile.
