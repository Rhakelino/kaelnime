# 🎬 Kaelnime

> Platform Web Streaming Anime Subtitle Indonesia yang cepat, responsif, dan modern.

Dibangun menggunakan arsitektur terbaru **Next.js 15 (App Router)** dengan **Turbopack** untuk pengalaman pengembangan yang super cepat.

## 🚀 Fitur Utama

- **Katalog Anime Lengkap:** Menampilkan daftar anime Ongoing dan Completed.
- **Performa Tinggi:** Memanfaatkan Server-Side Rendering (SSR) dari Next.js.
- **Desain Responsif:** Tampilan optimal di berbagai ukuran layar (Mobile, Tablet, Desktop).
- **UI/UX Modern:** Ditenagai oleh Tailwind CSS v4.

## 🛠️ Teknologi yang Digunakan

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router)
- **UI Library:** [React 19](https://react.dev/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Database ORM:** [Prisma v6](https://www.prisma.io/)
- **Font:** [Geist Font Family](https://vercel.com/font)

## 📦 Prasyarat

Sebelum memulai, pastikan sistem Anda sudah terinstal:
- [Node.js](https://nodejs.org/) (v18.17 atau lebih baru)
- npm / yarn / pnpm

## ⚙️ Konfigurasi Environment

Buat file `.env` di root direktori dan sesuaikan variabel berikut:

```env
# URL API untuk sumber data anime
NEXT_PUBLIC_API_URL=https://www.sankavollerei.com/anime/animasu

# Konfigurasi Database (Ganti dengan URL database Anda yang aktif)
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
```

## 💻 Cara Menjalankan di Lokal

1. **Clone repositori**
   ```bash
   git clone https://github.com/username/kaelnime.git
   cd kaelnime
   ```

2. **Instal dependensi**
   ```bash
   npm install
   ```

3. **Sinkronisasi skema database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

4. **Jalankan server pengembangan**
   ```bash
   npm run dev
   ```
   Buka [http://localhost:3000](http://localhost:3000) di browser Anda.

## 📁 Struktur Folder Utama

```text
kaelnime/
├── prisma/              # Skema database dan konfigurasi Prisma
├── public/              # Aset statis (gambar, ikon)
├── src/
│   └── app/             # Routing Next.js (App Router)
│       ├── components/  # Komponen UI modular (Navbar, Header, dll)
│       ├── libs/        # Fungsi utilitas dan helper API
│       └── ...          # Halaman route (detail, search, watch, dll)
├── .env                 # Variabel lingkungan
├── package.json         # Konfigurasi dependensi npm
└── eslint.config.mjs    # Aturan linter
```

## 📜 Daftar Perintah (Scripts)

- `npm run dev` : Menjalankan server lokal dengan Turbopack.
- `npm run build` : Mem-build aplikasi untuk produksi.
- `npm run start` : Menjalankan aplikasi versi produksi setelah di-build.
- `npm run lint` : Mengecek masalah kode dengan ESLint.

## ☁️ Deployment

Aplikasi ini sangat cocok di-deploy menggunakan [Vercel](https://vercel.com/):
1. Push kode ke GitHub/GitLab/Bitbucket.
2. Import project di dashboard Vercel.
3. Tambahkan environment variables (`DATABASE_URL`, `NEXT_PUBLIC_API_URL`).
4. Klik Deploy.
