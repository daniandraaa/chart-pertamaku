# Dashboard Penjualan Kedai Kopi Senja

Praktikum **Web Visualization** — Deploy Aplikasi Visualisasi Data ke Internet (Vercel · Chart.js).

**Dibuat oleh:** Daniandra Prayudisty Ilham — NIM 103012300052

🔗 Live: https://chart-pertamaku-gray.vercel.app

## Fitur
- 4 grafik Chart.js: Bar (penjualan), Line (pengunjung), Pie (kategori produk), dan Kombinasi bar + line
- Carousel grafik: tombol panah, titik navigasi, geser (swipe), keyboard ← →, dan putar otomatis
- Animasi masuk dengan GSAP + ScrollTrigger, angka berjalan, efek mengetik, dan latar partikel interaktif
- Judul pada setiap grafik lewat `plugins.title`, warna kustom, dan tampilan responsif untuk HP
- `.gitignore` berisi `.env` (bonus keamanan)

## Data
Data yang digunakan adalah **data dummy** (periode Juli – Desember 2026), sesuai instruksi modul untuk mengganti data dengan data sendiri.

## Menjalankan secara lokal
Buka `index.html` di browser, atau gunakan Live Server di VS Code. Chart.js dan GSAP dimuat dari CDN, jadi tidak perlu instalasi.

## Deploy
```bash
vercel --prod
```
