# Tukang Aja

Platform jasa tukang yang menghubungkan pelanggan dengan tukang berdasarkan layanan dan lokasi. Aplikasi terdiri dari frontend React/Vite dan backend Laravel API.

## Fitur

### Pelanggan

- Registrasi dan login
- Melihat daftar serta profil tukang
- Memposting pekerjaan
- Menerima penawaran dan mengelola pesanan
- Pembayaran melalui Midtrans
- Chat dengan tukang
- Notifikasi
- Riwayat login dan pengelolaan profil
- Komplain serta konfirmasi pekerjaan selesai

### Tukang

- Registrasi dan login
- Mengelola profil, layanan, sertifikat, dan portofolio
- Melihat pesanan yang tersedia
- Menerima, menawar, menolak, dan menyelesaikan pekerjaan
- Chat dengan pelanggan
- Menarik dana dan melihat riwayat penarikan
- Melihat ulasan dan aktivitas terbaru

### Admin

- Login admin
- Dashboard statistik
- Verifikasi tukang
- Mengelola data tukang dan pelanggan
- Monitoring aktivitas dan rating
- Mengelola pesanan, pembayaran, laporan, dan sengketa

## Struktur Project

```text
Tukang_aja/
├── Tukang_Frontend/   # React 19, Vite, Tailwind CSS
└── Tukang_Backend/    # Laravel 12 REST API
```

## Teknologi

### Frontend

- React 19
- Vite
- React Router
- Axios
- Tailwind CSS
- Leaflet dan React Leaflet
- Supabase Realtime

### Backend

- PHP 8.2+
- Laravel 12
- Laravel Sanctum
- MySQL, PostgreSQL, atau SQLite
- Supabase Storage
- Midtrans
- Intervention Image

## Persyaratan

- Node.js 20+
- npm
- PHP 8.2+
- Composer
- Database yang didukung Laravel
- Akun Supabase untuk storage dan realtime
- Akun Midtrans untuk pembayaran

## Instalasi Backend

```bash
cd Tukang_Backend
composer install
```

Buat file `.env` menggunakan konfigurasi pada bagian berikut, lalu jalankan:

```bash
php artisan key:generate
php artisan migrate
php artisan storage:link
npm install
npm run build
php artisan serve
```

API berjalan pada `http://127.0.0.1:8000`.

## Konfigurasi Backend

Isi `.env` backend dengan konfigurasi environment sesuai kebutuhan:

```env
APP_NAME="Tukang Aja"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=tukang_aja
DB_USERNAME=root
DB_PASSWORD=

SANCTUM_STATEFUL_DOMAINS=localhost,127.0.0.1

SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-service-role-key
SUPABASE_BUCKET=profil

MIDTRANS_SERVER_KEY=your-server-key
MIDTRANS_CLIENT_KEY=your-client-key
MIDTRANS_IS_PRODUCTION=false
```

Jangan commit `.env` atau secret key. Gunakan environment variables pada hosting production.

## Instalasi Frontend

```bash
cd Tukang_Frontend
npm install
npm run dev
```

Frontend berjalan pada URL yang ditampilkan Vite, biasanya `http://localhost:5173`.

## Konfigurasi Frontend

Buat file `.env` di `Tukang_Frontend`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

`VITE_API_BASE_URL` harus berisi base URL backend tanpa akhiran `/api`, karena frontend menambahkan `/api` pada request.

## Perintah Pengembangan

Frontend:

```bash
cd Tukang_Frontend
npm run dev
npm run build
npm run lint
npm run preview
```

Backend:

```bash
cd Tukang_Backend
php artisan serve
php artisan migrate
php artisan route:list
php artisan test
npm run build
```

## Endpoint API Utama

Semua endpoint API menggunakan prefix `/api`.

- `POST /api/auth/login`
- `POST /api/auth/user/register`
- `POST /api/auth/user/login`
- `POST /api/auth/tukang/register`
- `POST /api/auth/tukang/login`
- `POST /api/auth/admin/login`
- `GET /api/tukang`
- `GET /api/tukang/{id}`
- `POST /api/pesanan`
- `GET /api/pesanan/available`
- `GET /api/user/{id}/pesanan`
- `POST /api/chat/start`
- `POST /api/chat/send`
- `GET /api/user/{id}/notifications`
- `GET /api/admin/dashboard-stats`
- `POST /api/payment/notification`

Daftar lengkap endpoint dapat dilihat dengan:

```bash
cd Tukang_Backend
php artisan route:list
```

## Deployment

### Frontend Vercel

1. Import repository ke Vercel.
2. Set Root Directory ke `Tukang_Frontend`.
3. Set Build Command ke `npm run build`.
4. Set Output Directory ke `dist`.
5. Tambahkan environment variables frontend.
6. Deploy.

Frontend production saat ini tersedia di:

https://tukang-frontend.vercel.app

### Backend Vercel

Backend memiliki konfigurasi `Tukang_Backend/vercel.json` untuk runtime PHP. Sebelum production, set minimal:

- `APP_KEY`
- `APP_URL`
- `DB_CONNECTION`
- `DB_HOST`
- `DB_PORT`
- `DB_DATABASE`
- `DB_USERNAME`
- `DB_PASSWORD`
- `SUPABASE_URL`
- `SUPABASE_KEY`
- `SUPABASE_BUCKET`
- `MIDTRANS_SERVER_KEY`
- `MIDTRANS_CLIENT_KEY`
- `MIDTRANS_IS_PRODUCTION`

Database dan storage harus menggunakan layanan persistent. Jangan mengandalkan filesystem lokal serverless untuk data upload atau database production.

## Alur Lokal

1. Jalankan backend pada port `8000`.
2. Jalankan frontend pada port `5173`.
3. Pastikan `VITE_API_BASE_URL` menunjuk ke backend.
4. Pastikan CORS backend mengizinkan origin frontend.
5. Login memakai role pelanggan, tukang, atau admin.

## Troubleshooting

### `MissingAppKeyException`

Jalankan:

```bash
cd Tukang_Backend
php artisan key:generate
```

### Request API gagal

Periksa `VITE_API_BASE_URL`, status backend, konfigurasi CORS, dan token pada browser storage.

### Upload gagal

Periksa kredensial Supabase, nama bucket, permission bucket, dan konfigurasi storage backend.

### Halaman React refresh menjadi 404

Pastikan konfigurasi rewrite Vercel pada `Tukang_Frontend/vercel.json` tetap aktif.

## Keamanan

- Jangan commit `.env`, API key, password, atau token.
- Gunakan `APP_DEBUG=false` pada production.
- Gunakan HTTPS pada frontend, backend, dan webhook pembayaran.
- Batasi CORS ke domain production.
- Gunakan Supabase anon key hanya untuk client-side; simpan service role key di backend.
- Validasi webhook Midtrans sebelum mengubah status pembayaran.

## Lisensi

Project ini bersifat private. Hak penggunaan dan distribusi mengikuti kebijakan pemilik repository.
