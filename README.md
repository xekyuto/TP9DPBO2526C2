# Tugas Praktikum 9 — Model-View-Presenter (MVP)

> **Mata Kuliah:** Desain dan Pemrograman Berbasis Objek (DPBO)
> **Program Studi:** Ilmu Komputer — FPMIPA UPI

* **Nama:** Athar Ghaisan Herman
* **NIM:** 2410957
* **Kelas:** C2

## 1. Deskripsi Program

Aplikasi web berbasis PHP Native dan MySQL ini merupakan sistem manajemen rekrutmen sederhana yang dibangun menggunakan pola arsitektur **Model-View-Presenter (MVP)** dengan pendekatan **Strict Passive View**.

Aplikasi mengelola dua entitas utama dalam domain Human Resources (HR) / Rekrutmen:

1. **Modul Kandidat (`kandidat`):** Mengelola data pelamar kerja (Nama, Posisi Dilamar, Domisili, Skor Tes, dan Pengalaman Kerja).

2. **Modul Lowongan (`lowongan`):** Mengelola data lowongan pekerjaan yang tersedia (Judul Posisi, Departemen, Lokasi Penempatan, Kuota, dan Status Lowongan).

## 2. Desain Program

### A. Arsitektur MVP (*Strict Passive View*)

Seluruh komponen dipisahkan secara tegas dan berkomunikasi melalui *interface* (kontrak) agar bersifat *decoupled*, mudah diuji (*testable*), dan terisolasi:

1. **Layer Model (`models/`)**

   * Bertanggung jawab atas representasi entitas domain dan seluruh operasi akses database menggunakan PDO *Prepared Statements*.

   * Terdiri dari:

     * `DB.php`: Kelas dasar koneksi database PDO dan eksekusi query.

     * `Kandidat.php` & `Lowongan.php`: *Entity class* yang mengenkapsulasi atribut dan *getter/setter* masing-masing objek.

     * `KontrakModel.php` & `KontrakModelLowongan.php`: *Interface* kontrak operasi CRUD untuk Model.

     * `TabelKandidat.php` & `TabelLowongan.php`: Implementasi konkret query SQL (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) serta pemetaan baris hasil query menjadi objek entitas.

2. **Layer View (`views/` & `template/`)**

   * Diterapkan dengan prinsip **Strict Passive View**: View tidak mengenal *entity class* (`Kandidat` / `Lowongan`), tidak melakukan `require_once` ke layer Model, serta bebas dari perulangan (`foreach`) maupun fungsi agregasi (`count()`).

   * Terdiri dari:

     * `KontrakView.php`: *Interface* kontrak tampilan (`renderDaftar` dan `renderForm`).

     * `ViewKandidat.php` & `ViewLowongan.php`: Membaca file template HTML dan mengganti *placeholder token* (seperti `{{TABLE_ROWS}}`, `{{TOTAL_DATA}}`, `{{FORM_TITLE}}`, dll.) dengan string yang telah disiapkan Presenter.

     * `template/skin.html`, `template/form.html`, `template/skin_lowongan.html`, `template/form_lowongan.html`: Berkas antarmuka HTML/CSS murni.

3. **Layer Presenter (`presenters/`)**

   * Menjadi pusat penghubung antara Model dan View serta menangani *business logic* dan *presentation logic*.

   * Terdiri dari:

     * `KontrakPresenter.php` & `KontrakPresenterLowongan.php`: *Interface* kontrak aksi yang dapat dipicu oleh pengguna.

     * `PresenterKandidat.php` & `PresenterLowongan.php`: Mengambil data dari Model, menghitung total data, merakit potongan HTML baris tabel (`<tr>...</tr>`) melalui helper `buildRowHtml()`, menyiapkan *prefill* data form saat mode ubah, serta meneruskan aksi mutasi data ke Model.

4. **Entry Point / Router (`index.php`)**

   * Menerima seluruh request HTTP (`GET` dan `POST`), mengarahkan ke modul aktif (`kandidat` atau `lowongan`), menginisialisasi instance Model, View, dan Presenter, lalu memanggil method Presenter yang sesuai.

### B. Desain Database (`mvp_kandidat_db`)

Database terdiri dari dua tabel utama:

* **Tabel `kandidat`**

  * `id` (`INT`, Primary Key, Auto Increment)

  * `nama` (`VARCHAR(100)`)

  * `posisi` (`VARCHAR(100)`)

  * `domisili` (`VARCHAR(100)`)

  * `skorTes` (`INT`)

  * `pengalamanTahun` (`INT`)

* **Tabel `lowongan`**

  * `id` (`INT`, Primary Key, Auto Increment)

  * `judulPosisi` (`VARCHAR(100)`)

  * `departemen` (`VARCHAR(100)`)

  * `lokasi` (`VARCHAR(100)`)

  * `kuota` (`INT`)

  * `status` (`VARCHAR(50)`)

### C. Struktur Direktori Proyek

```
project/
├── index.php
├── mvp_db.sql
├── models/
│   ├── DB.php
│   ├── Kandidat.php
│   ├── KontrakModel.php
│   ├── TabelKandidat.php
│   ├── Lowongan.php
│   ├── KontrakModelLowongan.php
│   └── TabelLowongan.php
├── presenters/
│   ├── KontrakPresenter.php
│   ├── PresenterKandidat.php
│   ├── KontrakPresenterLowongan.php
│   └── PresenterLowongan.php
├── views/
│   ├── KontrakView.php
│   ├── ViewKandidat.php
│   └── ViewLowongan.php
└── template/
    ├── skin.html
    ├── form.html
    ├── skin_lowongan.html
    └── form_lowongan.html


```

## 3. Alur Program

1. **Alur Menampilkan Daftar Data (*Read*)**

   * Pengguna mengakses `index.php` (untuk Kandidat) atau `index.php?modul=lowongan` (untuk Lowongan).

   * `index.php` memanggil method `tampilkanKandidat()` / `tampilkanLowongan()` pada Presenter.

   * Presenter meminta seluruh daftar objek dari Model (`getAll...()`), menghitung jumlah elemen, lalu merakit setiap objek menjadi baris HTML `<tr>...</tr>` menggunakan `buildRowHtml()`.

   * Presenter mengirimkan string baris HTML dan total data ke View (`renderDaftar()`), kemudian View menyisipkannya ke dalam template HTML dan menampilkannya ke browser.

2. **Alur Menambah Data (*Create*)**

   * Pengguna menekan tombol **+ Tambah** (`?screen=add`), sehingga Presenter memanggil `renderForm()` dengan data kosong dan `action="tambah"`.

   * Setelah pengguna mengisi form dan menekan **Simpan**, form mengirim request `POST` ke `index.php`.

   * `index.php` meneruskan input ke method `tambah...()` pada Presenter, yang kemudian memanggil `add...()` pada Model untuk mengeksekusi query `INSERT` menggunakan *prepared statement*, lalu mengalihkan (*redirect*) pengguna kembali ke halaman daftar.

3. **Alur Mengubah Data (*Update*)**

   * Pengguna menekan tombol **Edit** pada salah satu baris (`?screen=edit&id=...`).

   * Presenter mengambil detail entitas berdasarkan ID dari Model (`get...ById($id)`), memetakannya ke array asosiatif `$formData`, lalu mengirimkannya ke `renderForm()` dengan `action="ubah"` agar input form terisi otomatis (*prefill*).

   * Saat form disubmit (`POST` dengan `action="ubah"`), Presenter memanggil `update...()` pada Model untuk mengeksekusi query `UPDATE` berdasarkan ID, lalu melakukan *redirect* ke halaman daftar.

4. **Alur Menghapus Data (*Delete*)**

   * Pengguna menekan tombol **Hapus** pada baris data dan mengonfirmasi dialog browser.

   * Form mengirim request `POST` dengan `action="hapus"` dan `id` terkait ke `index.php`.

   * Presenter memanggil `hapus...()` yang meneruskan perintah `delete...($id)` ke Model untuk mengeksekusi query `DELETE`, lalu me-refresh halaman daftar.

## 4. Cara Menjalankan Aplikasi

1. Salin isi folder `project/` ke dalam direktori web server lokal (misalnya `C:\xampp\htdocs\MVP_Kandidat\`).

2. Jalankan layanan **Apache** dan **MySQL** pada XAMPP Control Panel.

3. Buka `http://localhost/phpmyadmin`, buat/pilih database `mvp_kandidat_db`, lalu import file `mvp_db.sql`.

4. Akses aplikasi melalui browser di alamat `http://localhost/MPV_Kandidat/index.php`.

## 5. Dokumentasi Program

Rekaman layar pengujian seluruh fitur CRUD pada modul **Kandidat** dan **Lowongan** tersedia di dalam folder utama


* **Fitur yang Didemonstrasikan:**

  * Navigasi antarhalaman Data Kandidat dan Data Lowongan.

  * Operasi Create, Read, Update (*prefill*), dan Delete pada tabel `kandidat`.

  * Operasi Create, Read, Update (*prefill*), dan Delete pada tabel `lowongan`.