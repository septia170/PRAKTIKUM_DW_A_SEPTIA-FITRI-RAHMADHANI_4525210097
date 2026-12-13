# COURSELY – FORM PENDAFTARAN KURSUS

## Praktikum Desain Web – Pertemuan 8
**HTML Form Lanjutan: Pilihan, Upload, Textarea, dan Validasi HTML**

## 1. Identitas Mahasiswa
- **Nama:** Septia Fitri Rahmadhani
- **NPM:** 4525210097
- **Program Studi:** Teknik Informatika
- **Fakultas:** Teknik
- **Universitas:** Universitas Pancasila

## 2. Deskripsi Project
COURSELY merupakan website formulir pendaftaran kursus yang dibuat menggunakan HTML, CSS, dan JavaScript. Website ini dirancang untuk memudahkan calon peserta mengisi data diri, memilih program kursus, menentukan jadwal dan metode pembelajaran, serta mengunggah bukti pembayaran.

Website dilengkapi dengan validasi formulir untuk memeriksa kelengkapan dan kesesuaian data sebelum pendaftaran dinyatakan berhasil.

## 3. Tujuan Praktikum
1. Memahami penggunaan elemen form HTML lanjutan.
2. Menerapkan radio button, checkbox, dan select.
3. Menggunakan textarea untuk input teks lebih dari satu baris.
4. Menerapkan input file untuk mengunggah dokumen.
5. Memahami penggunaan tiga jenis tombol pada formulir.
6. Menerapkan validasi menggunakan JavaScript.
7. Melakukan pengujian terhadap minimal lima skenario input salah.

## 4. Teknologi yang Digunakan
- **HTML5:** Membuat struktur halaman dan formulir pendaftaran.
- **CSS3:** Mengatur tampilan, warna, tata letak, dan desain website.
- **JavaScript:** Melakukan pemeriksaan input dan menampilkan pesan validasi.

## 5. Fitur Website

### A. Header
Menampilkan logo COURSELY dan deskripsi singkat website.

### B. Informasi Pendaftaran
Menampilkan judul utama dan informasi mengenai kemudahan memilih kelas serta jadwal pembelajaran.

### C. Formulir Pendaftaran
Formulir terdiri dari beberapa elemen berikut:

1. **Nama Lengkap:** Menggunakan input text untuk memasukkan nama peserta.
2. **Alamat Email:** Menggunakan input text untuk memasukkan alamat email.
3. **Nomor Telepon:** Menggunakan input text untuk memasukkan nomor telepon.
4. **Jenis Kelamin:** Menggunakan radio button untuk memilih laki-laki atau perempuan.
5. **Program Kursus:** Menggunakan select untuk memilih Web Development, UI/UX Design, Digital Marketing, atau Data Analysis.
6. **Jadwal Kursus:** Menggunakan radio button untuk memilih pagi, siang, atau malam.
7. **Metode Pembelajaran:** Menggunakan checkbox untuk memilih online dan offline.
8. **Alasan Mengikuti Kursus:** Menggunakan textarea untuk menuliskan alasan mengikuti kursus.
9. **Bukti Pembayaran:** Menggunakan input file dengan format JPG, JPEG, PNG, atau PDF.
10. **Persetujuan:** Menggunakan checkbox untuk menyetujui ketentuan pendaftaran.

## 6. Tiga Jenis Button

Website menggunakan tiga jenis tombol:

1. **Button – Periksa Form:** Memeriksa kelengkapan dan kesesuaian data menggunakan JavaScript.
2. **Reset:** Menghapus isian formulir dan pesan validasi.
3. **Submit – Daftar Sekarang:** Melakukan pemeriksaan data sebelum formulir dinyatakan siap dikirim ke server.

## 7. Aturan Validasi

Validasi formulir menggunakan JavaScript dengan aturan berikut:

1. Nama lengkap tidak boleh kosong.
2. Email harus memiliki format yang benar.
3. Nomor telepon harus diawali angka 08 dan terdiri dari 10–13 digit.
4. Jenis kelamin wajib dipilih.
5. Program kursus wajib dipilih.
6. Jadwal kursus wajib dipilih.
7. Minimal satu metode pembelajaran harus dipilih.
8. Alasan mengikuti kursus minimal 10 karakter.
9. Bukti pembayaran wajib diunggah.
10. Format file harus JPG, PNG, atau PDF.
11. Ukuran file maksimal 2 MB.
12. Persetujuan ketentuan wajib dicentang.

## 8. Struktur Folder Project

```text
pertemuan 8/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
└── dokumentasi/
    ├── desktop_.jpeg
    └── mobile.png
```

## 9. Cara Menjalankan Website
1. Buka folder project menggunakan Visual Studio Code.
2. Pastikan file index.html, style.css, dan script.js tersedia.
3. Buka file index.html.
4. Klik kanan dan pilih Open with Live Server.
5. Website COURSELY akan ditampilkan melalui browser.
6. Isi formulir untuk mencoba fitur pemeriksaan dan validasi.

## 10. Test Case Pengujian Validasi

Pengujian dilakukan dengan memasukkan data yang tidak sesuai untuk memastikan sistem dapat mendeteksi kesalahan.

| No. | Field | Input Uji | Hasil yang Diharapkan | Hasil Aktual |
|---|---|---|---|---|
| 1 | Nama | Kosong | Muncul pesan nama wajib diisi | Diisi setelah pengujian |
| 2 | Email | Format email salah | Muncul pesan email tidak valid | Diisi setelah pengujian |
| 3 | Telepon | Kurang dari 10 digit | Muncul pesan nomor tidak valid | Diisi setelah pengujian |
| 4 | Jenis Kelamin | Tidak dipilih | Muncul pesan pilih jenis kelamin | Diisi setelah pengujian |
| 5 | Program Kursus | Tidak dipilih | Muncul pesan pilih program | Diisi setelah pengujian |
| 6 | Jadwal | Tidak dipilih | Muncul pesan pilih jadwal | Diisi setelah pengujian |
| 7 | Metode | Tidak dipilih | Muncul pesan pilih metode | Diisi setelah pengujian |
| 8 | Alasan | Kurang dari 10 karakter | Muncul pesan minimal 10 karakter | Diisi setelah pengujian |
| 9 | Bukti Pembayaran | Tidak diunggah | Muncul pesan bukti pembayaran wajib | Diisi setelah pengujian |
| 10 | Bukti Pembayaran | Format tidak sesuai | Muncul pesan format file salah | Diisi setelah pengujian |
| 11 | Bukti Pembayaran | Lebih dari 2 MB | Muncul pesan ukuran maksimal 2 MB | Diisi setelah pengujian |
| 12 | Persetujuan | Tidak dicentang | Muncul pesan persetujuan wajib | Diisi setelah pengujian |

## 11. Validasi Sisi Server

Validasi sisi server tetap wajib dilakukan meskipun formulir sudah menggunakan validasi JavaScript.

Beberapa pemeriksaan yang harus dilakukan oleh server adalah:

1. Memeriksa kembali kelengkapan data peserta.
2. Memastikan format email dan nomor telepon sesuai.
3. Memastikan pilihan program dan jadwal tersedia.
4. Memeriksa isi dan panjang alasan pendaftaran.
5. Memeriksa tipe file bukti pembayaran.
6. Membatasi ukuran file yang diunggah.
7. Memastikan file yang diterima aman sebelum disimpan.
8. Memeriksa persetujuan ketentuan pendaftaran.

Validasi sisi browser membantu memberikan informasi kesalahan secara langsung kepada pengguna, sedangkan validasi sisi server berfungsi sebagai perlindungan utama karena validasi browser dapat dimanipulasi.

## 12. Penjelasan Perubahan, Masalah, dan Solusi

Pada praktikum Desain Web Pertemuan 8, saya membuat website COURSELY berupa formulir pendaftaran kursus. Pengerjaan dilakukan dengan menggunakan HTML untuk menyusun elemen formulir, CSS untuk mengatur tampilan website, dan JavaScript untuk melakukan validasi data.

Perubahan yang dilakukan meliputi penambahan radio button untuk jenis kelamin dan jadwal kursus, checkbox untuk metode pembelajaran dan persetujuan, select untuk pilihan program kursus, textarea untuk alasan mengikuti kursus, serta input file untuk bukti pembayaran. Selain itu, ditambahkan tiga jenis tombol, yaitu button, reset, dan submit.

Masalah yang ditemukan adalah kemungkinan pengguna mengisi data secara tidak lengkap atau memasukkan format yang tidak sesuai. Solusinya adalah menerapkan validasi JavaScript agar setiap kesalahan dapat diketahui melalui pesan yang ditampilkan pada formulir. Pengujian dilakukan dengan mencoba beberapa kondisi input salah, seperti nama kosong, email tidak valid, nomor telepon tidak sesuai, pilihan belum ditentukan, dan bukti pembayaran tidak memenuhi ketentuan.

Website ini masih berupa simulasi front-end sehingga data pendaftaran belum dikirim atau disimpan ke server maupun database.

## 13. Dokumentasi
Dokumentasi project terdiri dari:
- Screenshot tampilan website pada desktop.
- Screenshot tampilan website pada perangkat mobile.

## 14. Kesimpulan
Melalui praktikum Pertemuan 8, saya memahami penggunaan elemen form HTML lanjutan, termasuk radio button, checkbox, select, textarea, dan upload file. Saya juga memahami penggunaan tiga jenis tombol serta penerapan validasi menggunakan JavaScript. Dengan adanya validasi, pengguna dapat mengetahui kesalahan pengisian sebelum formulir dinyatakan berhasil diperiksa.

**Copyright © 2026 Septia Fitri Rahmadhani.**
