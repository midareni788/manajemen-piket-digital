# Sistem Manajemen Piket Digital Kelas

Project Laravel untuk UJIKOM kelas XI bertema aplikasi backend dan database real-case. Aplikasi ini dipakai admin kelas, wali kelas, atau ketua kelas untuk mengelola siswa, jadwal piket, tugas piket, dan laporan pelaksanaan piket harian.

## Fitur Utama

- Authentication manual: register, login, logout.
- Role user: `admin`, `wali_kelas`, `ketua_kelas`.
- Dashboard statistik: total siswa, jadwal, tugas, laporan, laporan selesai, dan belum selesai.
- CRUD Students.
- CRUD Picket Schedules.
- CRUD Picket Tasks.
- CRUD Picket Reports.
- Relasi database memakai foreign key.
- Validasi input di controller.
- Password di-hash.
- Route dashboard dan CRUD dilindungi middleware `auth`.
- UI menggunakan Blade, Bootstrap 5, sidebar, navbar, card, table responsive, dan badge status.

## Akun Admin Default

```text
Email    : admin@piketdigital.test
Password : password123
Role     : admin
```

## Instalasi

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Atur database MySQL di `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=manajemen_piket_digital
DB_USERNAME=root
DB_PASSWORD=
```

Jalankan migration dan seeder:

```bash
php artisan migrate
php artisan db:seed
```

Jalankan server:

```bash
php artisan serve
```

Buka:

```text
http://127.0.0.1:8000
```

## Struktur Folder Penting

```text
app/Http/Controllers       Controller auth, dashboard, dan CRUD
app/Models                 Model Eloquent dan relasi database
database/migrations        Struktur tabel dan foreign key
database/seeders           Data awal untuk demo aplikasi
resources/views            Blade template untuk tampilan
resources/views/layouts    Layout utama aplikasi
resources/views/partials   Navbar, sidebar, footer
routes/web.php             Route aplikasi web
```

## Alur Kerja Singkat

1. User membuka aplikasi dan login.
2. Route login memanggil `AuthController@login`.
3. Controller mengecek email dan password memakai `Hash::check()`.
4. Setelah login, user masuk dashboard.
5. Dashboard mengambil rekap dari model `Student`, `PicketSchedule`, `PicketTask`, dan `PicketReport`.
6. Saat user membuat laporan piket, form Blade mengirim request ke controller.
7. Controller memvalidasi input.
8. Model Eloquent menyimpan data ke database.
9. Controller redirect ke halaman index dan menampilkan alert sukses.

## Relasi Database

- `User hasMany PicketReport`
- `Student hasMany PicketSchedule`
- `Student hasMany PicketReport`
- `PicketSchedule belongsTo Student`
- `PicketSchedule hasMany PicketReport`
- `PicketTask hasMany PicketReport`
- `PicketReport belongsTo User`
- `PicketReport belongsTo Student`
- `PicketReport belongsTo PicketSchedule`
- `PicketReport belongsTo PicketTask`

Penjelasan foreign key:

- `cascade` dipakai saat data turunan memang tidak valid lagi tanpa data induknya. Contoh: siswa dihapus, jadwal siswa ikut terhapus.
- `restrict` dipakai saat data master masih menjadi riwayat penting. Contoh: tugas piket tidak boleh dihapus jika sudah dipakai laporan.

## Validasi dan Keamanan

- Semua form Blade memakai `@csrf`.
- Update memakai `@method('PUT')`.
- Delete memakai `@method('DELETE')`.
- Register memakai `Hash::make()`.
- Login memakai `Hash::check()`.
- Query memakai Eloquent ORM.
- Dashboard dan semua CRUD ada di dalam `Route::middleware('auth')`.
- Controller selalu memakai `$request->validate()` sebelum menyimpan data.

## Git dan GitHub

```bash
git init
git add .
git commit -m "Initial commit project Sistem Manajemen Piket Digital Kelas"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPOSITORY.git
git push -u origin main
```

## Dokumentasi Presentasi

Baca file [DOKUMENTASI-UJIKOM.md](DOKUMENTASI-UJIKOM.md) untuk penjelasan lebih lengkap yang bisa dipakai saat presentasi ujian kompetensi.
# manajemen-piket-digital
