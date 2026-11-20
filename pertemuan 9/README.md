# Tugas Praktikum 11 – Dashboard Akademik Bootstrap 5

## 1. Deskripsi Project

Project ini merupakan tugas individu Praktikum 11 yang dibuat menggunakan Bootstrap 5 melalui CDN. Halaman dashboard akademik menampilkan empat statistic cards dan tabel data mahasiswa yang berisi 10 baris data.

Dashboard dibuat menggunakan grid system Bootstrap agar tata letak dapat menyesuaikan ukuran layar HP, tablet, dan laptop.

## 2. Tujuan Praktikum

- Memahami penggunaan Bootstrap 5 melalui CDN.
- Memahami grid system Bootstrap.
- Menerapkan breakpoint pada halaman web.
- Membuat statistic cards menggunakan komponen Card.
- Membuat tabel responsif menggunakan Bootstrap.
- Menggunakan utility classes, badge, dan button.
- Memahami fungsi container, row, dan column.

## 3. Teknologi yang Digunakan

- HTML5
- CSS3
- Bootstrap 5.3 melalui CDN
- Visual Studio Code

## 4. Struktur Folder Project

    Praktikum-11-Dashboard-Akademik/
    ├── index.html
    ├── css/
    │   └── style.css
    ├── README.md
    └── screenshot/
        ├── hp.png
        ├── tablet.png
        └── laptop.png

## 5. Fitur Dashboard

Dashboard akademik memiliki beberapa fitur:

1. Navbar yang menampilkan nama Dashboard Akademik.
2. Header yang berisi judul dan keterangan dashboard.
3. Empat statistic cards yang menampilkan Total Mahasiswa, Total Dosen, Program Studi, dan Mahasiswa Aktif.
4. Tabel data mahasiswa yang berisi 10 baris data.
5. Badge untuk menampilkan status mahasiswa.
6. Button Tambah Data, Detail, dan Lihat Semua Data.
7. Footer halaman.
8. Responsive layout untuk ukuran layar HP, tablet, dan laptop.

## 6. Penerapan Bootstrap 5

### Bootstrap CDN

Bootstrap dipasang melalui CDN dengan memasukkan link CSS Bootstrap pada bagian head HTML. File JavaScript Bootstrap juga dipanggil melalui CDN pada bagian bawah body.

CSS buatan sendiri diletakkan setelah Bootstrap agar dapat memberikan penyesuaian pada tampilan.

### Grid System

Grid system digunakan untuk mengatur tata letak halaman dashboard. Grid system terdiri dari container, row, dan column.

### Container

Container digunakan untuk membatasi lebar konten dan mengatur posisi konten agar berada di tengah halaman. Pada dashboard, container digunakan untuk membungkus navbar, header, bagian statistik, tabel, dan footer.

### Row

Row digunakan untuk membuat baris yang menampung beberapa column. Row juga membantu mengatur jarak antar kolom menggunakan gutter.

### Column

Column digunakan untuk membagi ruang di dalam row. Pada dashboard, column digunakan untuk mengatur posisi statistic cards agar jumlah kolom berubah sesuai ukuran layar.

## 7. Penerapan Breakpoint

Breakpoint digunakan untuk mengubah tata letak berdasarkan lebar layar perangkat.

Class yang digunakan pada statistic cards adalah:

- `col-12` untuk layar HP.
- `col-md-6` untuk layar tablet.
- `col-lg-3` untuk layar laptop.

Perubahan layout:

### HP

Pada layar HP, statistic cards ditampilkan dalam satu kolom. Setiap card memiliki lebar penuh sehingga card ditampilkan secara berurutan dari atas ke bawah.

### Tablet

Pada layar tablet, statistic cards ditampilkan dalam dua kolom. Pengaturan menggunakan `col-md-6`.

### Laptop

Pada layar laptop, statistic cards ditampilkan dalam empat kolom. Pengaturan menggunakan `col-lg-3`.

## 8. Penerapan Utility Classes

Utility classes digunakan untuk mengatur tampilan secara langsung menggunakan class Bootstrap tanpa perlu menulis CSS tambahan.

Utility classes yang digunakan:

- `bg-primary` untuk memberikan warna latar biru.
- `text-white` untuk memberikan warna teks putih.
- `text-secondary` untuk memberikan warna teks sekunder.
- `fw-bold` untuk membuat teks tebal.
- `text-center` untuk mengatur teks berada di tengah.
- `mt-4` untuk memberikan margin atas.
- `mb-3` untuk memberikan margin bawah.
- `py-3` untuk memberikan padding atas dan bawah.
- `shadow-sm` untuk memberikan bayangan ringan.
- `d-flex` untuk mengatur elemen menggunakan flexbox.
- `gap-2` untuk memberikan jarak antar elemen.
- `align-middle` untuk mengatur posisi vertikal isi tabel.

## 9. Penerapan Komponen Bootstrap

### Card

Card digunakan untuk menampilkan informasi statistik akademik. Pada dashboard terdapat empat cards yang menampilkan jumlah mahasiswa, dosen, program studi, dan mahasiswa aktif.

### Button

Button digunakan sebagai pelengkap tampilan dan menampilkan tombol Tambah Data, Detail, dan Lihat Semua Data.

### Badge

Badge digunakan untuk menampilkan label status mahasiswa seperti Aktif, Cuti, dan Nonaktif dengan warna yang berbeda.

## 10. Penerapan Tabel Bootstrap

Tabel menggunakan beberapa class Bootstrap:

- `table` digunakan untuk memberikan styling dasar tabel.
- `table-striped` digunakan untuk memberikan warna selang-seling pada baris tabel.
- `table-hover` digunakan untuk memberikan efek saat kursor diarahkan ke baris tabel.
- `table-responsive` digunakan agar tabel dapat digeser secara horizontal ketika lebar tabel melebihi layar.
- `align-middle` digunakan untuk mengatur posisi isi tabel secara vertikal.

## 11. Perubahan Layout pada Tiga Ukuran Layar

### HP

Pada ukuran HP, statistic cards ditampilkan dalam satu kolom. Tabel menggunakan table-responsive agar data tetap dapat dilihat dengan cara menggeser tabel secara horizontal.

### Tablet

Pada ukuran tablet, statistic cards ditampilkan dalam dua kolom. Layout menyesuaikan lebar layar sehingga cards tidak terlalu sempit.

### Laptop

Pada ukuran laptop, statistic cards ditampilkan dalam empat kolom. Tabel ditampilkan lebih luas sehingga data dapat terlihat lebih lengkap.

## 12. Masalah dan Solusi

### Masalah

Pada ukuran layar yang lebih kecil, susunan cards dan tabel dapat menjadi kurang teratur apabila tidak menggunakan grid system dan breakpoint. Tabel yang memiliki banyak kolom juga dapat melebihi lebar layar HP.

### Solusi

Masalah tersebut diatasi dengan menggunakan grid system Bootstrap 5, breakpoint, dan table-responsive. Grid system digunakan untuk mengatur pembagian kolom, breakpoint untuk mengubah tata letak sesuai ukuran layar, dan table-responsive untuk memungkinkan tabel digeser secara horizontal pada layar yang lebih kecil.

## 13. Dokumentasi Screenshot

Screenshot hasil dashboard diambil pada tiga ukuran layar:

- HP: Menampilkan statistic cards dalam satu kolom.
- Tablet: Menampilkan statistic cards dalam dua kolom.
- Laptop: Menampilkan statistic cards dalam empat kolom.

Screenshot disimpan pada folder screenshot.

## 14. Kesimpulan

Pada praktikum ini, saya membuat dashboard akademik menggunakan Bootstrap 5 melalui CDN. Saya menggunakan grid system, breakpoint, utility classes, card, badge, button, serta tabel responsif.

Melalui praktikum ini, saya memahami fungsi container, row, dan column serta bagaimana Bootstrap membantu membuat tampilan halaman web yang dapat menyesuaikan berbagai ukuran layar.

## 15. Identitas

Nama: Septia Fitri Rahmadhani

NPM: 4525210097

Program Studi: Teknik Informatika

Fakultas: Fakultas Teknik

Universitas Pancasila
