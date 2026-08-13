# Product Requirements Document (PRD)

## 1. Informasi Project

**Nama Project:** Laravel Student Management
**Jenis:** Web Application
**Framework:** Laravel
**Bahasa Pemrograman:** PHP
**Database:** MySQL
**Frontend:** HTML, CSS, Blade Template
**Target Pengguna:** Admin / Pengelola Data Mahasiswa

---

## 2. Deskripsi Project

Laravel Student Management adalah aplikasi web sederhana yang digunakan untuk mengelola data mahasiswa.

Aplikasi memungkinkan pengguna untuk melihat, menambahkan, mengubah, dan menghapus data mahasiswa melalui antarmuka web.

Project ini dibuat sebagai latihan dasar penggunaan framework Laravel dengan konsep **MVC (Model-View-Controller)** dan operasi **CRUD (Create, Read, Update, Delete)**.

---

## 3. Tujuan Project

Tujuan utama project:

1. Mempelajari dasar penggunaan Laravel.
2. Memahami konsep MVC pada Laravel.
3. Memahami penggunaan Laravel Routing.
4. Memahami penggunaan Controller.
5. Memahami penggunaan Model dan Eloquent ORM.
6. Memahami Migration Laravel.
7. Menghubungkan Laravel dengan database MySQL.
8. Membuat operasi CRUD.
9. Memahami penggunaan Blade Template.
10. Memahami validasi input pada Laravel.

---

## 4. Ruang Lingkup

### Fitur yang Termasuk

* Menampilkan data mahasiswa.
* Menambahkan data mahasiswa.
* Mengubah data mahasiswa.
* Menghapus data mahasiswa.
* Validasi data mahasiswa.
* Penyimpanan data menggunakan MySQL.
* Pesan notifikasi setelah operasi berhasil.

### Fitur yang Tidak Termasuk

Versi awal project tidak membutuhkan:

* Sistem login.
* Role dan permission.
* Upload foto mahasiswa.
* Search mahasiswa.
* Pagination.
* Export Excel/PDF.
* REST API.
* Dashboard statistik.

Fitur tersebut dapat ditambahkan pada pengembangan berikutnya.

---

# 5. Struktur Data

Aplikasi menggunakan tabel `mahasiswas`.

| Field      | Tipe      | Keterangan            |
| ---------- | --------- | --------------------- |
| id         | BIGINT    | Primary key           |
| nama       | VARCHAR   | Nama mahasiswa        |
| nim        | VARCHAR   | Nomor Induk Mahasiswa |
| jurusan    | VARCHAR   | Program studi/jurusan |
| semester   | INT       | Semester mahasiswa    |
| created_at | TIMESTAMP | Waktu data dibuat     |
| updated_at | TIMESTAMP | Waktu data diperbarui |

### Aturan Data

* `nama` wajib diisi.
* `nim` wajib diisi.
* `nim` harus unik.
* `jurusan` wajib diisi.
* `semester` wajib diisi.
* `semester` harus berupa angka.

---

# 6. Fitur Utama

## 6.1. Menampilkan Data Mahasiswa

Pengguna dapat melihat seluruh data mahasiswa yang tersimpan di database.

Informasi yang ditampilkan:

* Nomor
* Nama
* NIM
* Jurusan
* Semester
* Aksi

Aksi yang tersedia:

* Edit
* Hapus

---

## 6.2. Menambahkan Mahasiswa

Pengguna dapat menambahkan data mahasiswa baru.

Form berisi:

* Nama
* NIM
* Jurusan
* Semester

Setelah form dikirim, sistem melakukan validasi.

Jika valid:

1. Data disimpan ke database.
2. Pengguna diarahkan kembali ke halaman daftar mahasiswa.
3. Sistem menampilkan pesan bahwa data berhasil ditambahkan.

---

## 6.3. Mengedit Mahasiswa

Pengguna dapat mengubah data mahasiswa yang sudah tersedia.

Data yang dapat diubah:

* Nama
* NIM
* Jurusan
* Semester

Setelah data diperbarui:

1. Sistem melakukan validasi.
2. Data diperbarui di database.
3. Pengguna diarahkan ke halaman daftar mahasiswa.
4. Sistem menampilkan pesan berhasil diperbarui.

---

## 6.4. Menghapus Mahasiswa

Pengguna dapat menghapus data mahasiswa.

Sistem akan:

1. Menerima permintaan penghapusan.
2. Menghapus data dari database.
3. Mengarahkan pengguna kembali ke halaman daftar.
4. Menampilkan pesan bahwa data berhasil dihapus.

---

# 7. User Flow

## Menampilkan Data

```text
User
 ↓
Membuka /mahasiswa
 ↓
Route
 ↓
MahasiswaController@index
 ↓
Mahasiswa Model
 ↓
Database
 ↓
Blade View
 ↓
Daftar mahasiswa ditampilkan
```

## Menambah Data

```text
User
 ↓
Klik "Tambah Mahasiswa"
 ↓
Form tambah mahasiswa
 ↓
Mengisi data
 ↓
Submit
 ↓
Validasi
 ↓
Database
 ↓
Redirect
 ↓
Daftar mahasiswa
```

## Mengedit Data

```text
User
 ↓
Klik "Edit"
 ↓
Form edit
 ↓
Mengubah data
 ↓
Submit
 ↓
Validasi
 ↓
Database
 ↓
Redirect
 ↓
Daftar mahasiswa
```

## Menghapus Data

```text
User
 ↓
Klik "Hapus"
 ↓
Request DELETE
 ↓
Controller
 ↓
Database
 ↓
Data dihapus
 ↓
Redirect
 ↓
Daftar mahasiswa
```

---

# 8. Arsitektur Laravel

Project menggunakan pola **MVC**.

```text
                    Laravel Application

                           User
                            │
                            ▼
                         Routes
                      routes/web.php
                            │
                            ▼
                       Controller
                  MahasiswaController
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
              Model                   View
          Mahasiswa.php          Blade Template
                │                       │
                ▼                       │
             MySQL ◄────────────────────┘
```

### Model

File:

```text
app/Models/Mahasiswa.php
```

Berfungsi untuk mengelola data mahasiswa dan komunikasi dengan database melalui Eloquent ORM.

### Controller

File:

```text
app/Http/Controllers/MahasiswaController.php
```

Berfungsi menangani logic aplikasi dan request dari pengguna.

### View

Folder:

```text
resources/views/mahasiswa/
```

Berisi halaman antarmuka aplikasi menggunakan Blade Template.

### Route

File:

```text
routes/web.php
```

Berfungsi menentukan URL dan menghubungkannya dengan Controller.

### Migration

Folder:

```text
database/migrations/
```

Berfungsi menentukan struktur tabel database.

---

# 9. Daftar Route

Aplikasi menggunakan Laravel Resource Controller.

| Method    | URL                    | Function | Keterangan            |
| --------- | ---------------------- | -------- | --------------------- |
| GET       | `/mahasiswa`           | index    | Menampilkan mahasiswa |
| GET       | `/mahasiswa/create`    | create   | Form tambah           |
| POST      | `/mahasiswa`           | store    | Menyimpan mahasiswa   |
| GET       | `/mahasiswa/{id}/edit` | edit     | Form edit             |
| PUT/PATCH | `/mahasiswa/{id}`      | update   | Memperbarui mahasiswa |
| DELETE    | `/mahasiswa/{id}`      | destroy  | Menghapus mahasiswa   |

---

# 10. Halaman Aplikasi

## Halaman Daftar Mahasiswa

URL:

```text
/mahasiswa
```

Komponen:

* Judul halaman.
* Tombol tambah mahasiswa.
* Tabel mahasiswa.
* Tombol edit.
* Tombol hapus.
* Notifikasi keberhasilan.

---

## Halaman Tambah Mahasiswa

URL:

```text
/mahasiswa/create
```

Komponen:

* Input nama.
* Input NIM.
* Input jurusan.
* Input semester.
* Tombol simpan.
* Tombol kembali.

---

## Halaman Edit Mahasiswa

URL:

```text
/mahasiswa/{id}/edit
```

Komponen:

* Input nama.
* Input NIM.
* Input jurusan.
* Input semester.
* Tombol update.
* Tombol kembali.

---

# 11. Validasi

Sistem harus melakukan validasi sebelum menyimpan atau mengubah data.

### Nama

```text
Required
```

### NIM

```text
Required
Unique
```

### Jurusan

```text
Required
```

### Semester

```text
Required
Numeric
```

Jika validasi gagal, sistem harus menampilkan error dan tidak menyimpan data yang tidak valid.

---

# 12. Teknologi

## Backend

* PHP
* Laravel
* Laravel Eloquent ORM

## Frontend

* HTML
* CSS
* Blade Template

## Database

* MySQL

## Development Tools

* Visual Studio Code
* Composer
* PHP
* MySQL
* Laravel Artisan
* Browser

---

# 13. Struktur Folder

Struktur project yang diharapkan:

```text
student-app/
│
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── MahasiswaController.php
│   │
│   └── Models/
│       └── Mahasiswa.php
│
├── database/
│   └── migrations/
│       └── create_mahasiswas_table.php
│
├── resources/
│   └── views/
│       └── mahasiswa/
│           ├── index.blade.php
│           ├── create.blade.php
│           └── edit.blade.php
│
├── routes/
│   └── web.php
│
├── .env
└── prd.md
```

---

# 14. Requirement Sistem

## Software

* PHP
* Composer
* Laravel
* MySQL
* Visual Studio Code
* Web Browser

## Minimum Requirement

Project dapat dijalankan menggunakan:

```text
PHP 8.x
Composer
MySQL
Laravel
```

Versi PHP dan Laravel harus mengikuti kompatibilitas versi Laravel yang digunakan.

---

# 15. Acceptance Criteria

Project dianggap berhasil apabila:

### Database

* [ ] Database `student_app` berhasil dibuat.
* [ ] Migration berhasil dijalankan.
* [ ] Tabel `mahasiswas` tersedia.
* [ ] Data dapat disimpan ke database.

### Read

* [ ] Halaman `/mahasiswa` dapat dibuka.
* [ ] Data mahasiswa dapat ditampilkan.

### Create

* [ ] Form tambah mahasiswa dapat dibuka.
* [ ] Pengguna dapat mengisi data.
* [ ] Data valid dapat disimpan.
* [ ] NIM tidak boleh duplikat.

### Update

* [ ] Form edit dapat dibuka.
* [ ] Data mahasiswa dapat diperbarui.
* [ ] Data hasil update tersimpan di database.

### Delete

* [ ] Data mahasiswa dapat dihapus.
* [ ] Data yang dihapus tidak lagi muncul pada daftar.

### Validation

* [ ] Field wajib tidak boleh kosong.
* [ ] NIM harus unik.
* [ ] Semester harus berupa angka.

---

# 16. Command Laravel

Command yang diperlukan:

```bash
composer create-project laravel/laravel student-app

cd student-app

php artisan make:model Mahasiswa -m

php artisan make:controller MahasiswaController --resource

php artisan migrate

php artisan serve
```

---

# 17. Pengembangan Berikutnya

Setelah versi dasar selesai, project dapat dikembangkan dengan fitur:

### Level 1 — Beginner

* [ ] CSS yang lebih baik.
* [ ] Bootstrap atau Tailwind CSS.
* [ ] Konfirmasi sebelum menghapus.
* [ ] Pesan error validasi yang lebih jelas.

### Level 2 — Intermediate

* [ ] Login admin.
* [ ] Search mahasiswa.
* [ ] Pagination.
* [ ] Dashboard.
* [ ] Filter berdasarkan jurusan.
* [ ] Upload foto mahasiswa.

### Level 3 — Advanced

* [ ] Role dan permission.
* [ ] REST API.
* [ ] Export Excel.
* [ ] Export PDF.
* [ ] Statistik mahasiswa.
* [ ] Integrasi API eksternal.

---

# 18. Tujuan Pembelajaran

Setelah menyelesaikan project ini, pengguna diharapkan memahami:

```text
PHP
 ↓
Laravel
 ↓
Routing
 ↓
Controller
 ↓
MVC
 ↓
Migration
 ↓
Model
 ↓
Eloquent ORM
 ↓
MySQL
 ↓
Blade
 ↓
CRUD
```

Project ini menjadi dasar sebelum membuat aplikasi Laravel yang lebih kompleks seperti **aplikasi kasir, inventory, sistem akademik, perpustakaan, atau sistem informasi kampus**.
