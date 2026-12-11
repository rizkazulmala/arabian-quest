# Arabia Quest

Aplikasi pembelajaran Bahasa Arab berbasis React, Vite, dan Supabase.

## Struktur proyek

```text
arabicquest/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   ├── style.css
│   ├── content.js
│   └── supabase.js
├── supabase/
│   └── migrations/
│       └── 001_initial.sql
├── index.html
├── package.json
├── README.md
├── vercel.json
├── .env.example
└── .gitignore
```

## 1. Persiapan

Pastikan Node.js versi LTS sudah terpasang. Ekstrak ZIP, buka terminal pada folder `arabicquest`, lalu jalankan:

```bash
npm install
```

## 2. Menjalankan website

Salin `.env.example` menjadi `.env.local`.

Isi `.env.local` dengan kredensial project Supabase milik Anda:

```env
VITE_SUPABASE_URL=https://PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=SUPABASE_ANON_KEY
```

Jalankan mode pengembangan:

```bash
npm run dev
```

Untuk memeriksa build produksi:

```bash
npm run build
```

Untuk melihat hasil build secara lokal:

```bash
npm run preview
```

Jika Supabase belum dikonfigurasi, aplikasi dapat dibuka dalam mode demo lokal. Fitur autentikasi Google, penyimpanan progres cloud, dan pengelolaan kelas memerlukan konfigurasi Supabase.

## 3. Menyiapkan Supabase

1. Buat project baru di Supabase.
2. Buka **SQL Editor**.
3. Jalankan isi file `supabase/migrations/001_initial.sql`.
4. Buka **Authentication → Providers**, lalu aktifkan Google.
5. Masukkan OAuth Client ID dan Client Secret dari Google Cloud Console.
6. Atur **Site URL** dan **Redirect URLs** untuk alamat localhost dan domain Vercel.
7. Login menggunakan akun pemilik.
8. Setelah profil akun terbentuk, ubah role akun pemilik menjadi admin melalui SQL berikut di Supabase SQL Editor:

```sql
update public.profiles
set role = 'admin'
where email = 'EMAIL_AKUN_PEMILIK';
```

Ganti `EMAIL_AKUN_PEMILIK` dengan email akun yang digunakan untuk login.

**Keamanan:** jangan pernah memasukkan `service_role` key ke kode frontend atau ke variabel environment yang diawali `VITE_`. Gunakan anon/publishable key dan kebijakan Row Level Security yang tersedia pada migration.

## 4. Upload ke GitHub

1. Buat repository baru di GitHub.
2. Buka repository tersebut.
3. Upload isi folder `arabicquest` (folder `src`, `supabase`, serta file root di dalamnya).
4. Pastikan `package.json`, `index.html`, dan `vercel.json` berada di root repository, bukan di dalam folder tambahan.
5. Pastikan `.env.local` tidak ikut diunggah.

## 5. Deploy ke Vercel

1. Masuk ke Vercel dan pilih **Add New → Project**.
2. Import repository GitHub Arabia Quest.
3. Gunakan pengaturan berikut:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Tambahkan Environment Variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
5. Klik **Deploy**.
6. Setelah berhasil, tambahkan domain Vercel ke daftar Redirect URLs di pengaturan autentikasi Supabase.

File `vercel.json` sudah disertakan untuk mengarahkan rute aplikasi kembali ke `index.html`.

## 6. Batasan versi sumber ini

ZIP ini merapikan dan menyiapkan sumber aplikasi yang diberikan. Fitur dan materi yang tersedia tetap mengikuti isi sumber tersebut. Saat ini aplikasi memuat tujuh dunia pembelajaran dan satu materi contoh Qira'ah dengan tiga pertanyaan kuis. Kartu misi untuk kelas 7–12 dan dunia lainnya masih berupa kerangka/draf, bukan kumpulan materi lengkap yang telah diverifikasi.

Konten contoh perlu diperiksa dan dikembangkan lebih lanjut sebelum digunakan sebagai bahan ajar resmi. Audio rekaman manusia, seluruh bank soal, dan konten lengkap kelas 7–12 belum tersedia dalam sumber ini.
