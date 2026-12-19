# ✨ VELA — Beauty, Made Simple

**Your beauty, in good hands.**

VELA adalah proyek web yang dirancang untuk membantu pengguna menemukan beauty partner pilihan di Semarang. VELA menghadirkan pengalaman eksplorasi layanan kecantikan, melihat portofolio studio, menemukan informasi layanan dan harga, serta melakukan simulasi alur booking.

VELA juga menyediakan formulir Early Access yang terintegrasi dengan Google Sheets melalui Google Apps Script untuk mengumpulkan calon pengguna yang tertarik dengan layanan VELA.

---

## 🌸 Tentang VELA

VELA dibuat dengan konsep platform kecantikan yang menghubungkan pengguna dengan berbagai beauty partner, seperti Makeup Artist (MUA), Hair Studio, Nail Art, dan Salon.

Dengan tampilan yang modern, elegan, dan interaktif, VELA berfokus pada pengalaman pengguna yang sederhana dan nyaman.

## ✨ Fitur

### 🏠 Beranda
- Landing page dengan desain modern dan elegan.
- Informasi singkat mengenai VELA.
- Akses menuju eksplorasi layanan kecantikan.
- Formulir Early Access.

### 🔍 Eksplorasi Layanan
- Menjelajahi beauty partner di Semarang.
- Filter berdasarkan kategori layanan:
  - Makeup Artist (MUA)
  - Nail Art
  - Hair
  - Salon
- Melihat informasi studio dan area layanan.

### 💄 Detail Beauty Partner
- Informasi studio.
- Portofolio hasil pekerjaan.
- Layanan dan harga.
- Ulasan.

### 📅 Booking
- Alur booking layanan.
- Ringkasan booking.
- Informasi booking yang tersimpan pada sisi aplikasi.

### ❤️ Studio Favorit
- Menyimpan studio favorit.
- Melihat daftar studio yang disimpan.

### 📝 Early Access
- Formulir pendaftaran calon pengguna.
- Input nama lengkap, email, nomor WhatsApp, dan layanan yang diminati.
- Persetujuan penggunaan data.
- Integrasi Google Sheets melalui Google Apps Script.

---

## 🛠️ Tech Stack

| Teknologi | Kegunaan |
|---|---|
| React | Membangun antarmuka pengguna |
| TypeScript | Pengembangan JavaScript dengan tipe data |
| Vite | Development server dan build tool |
| Tailwind CSS | Styling dan desain antarmuka |
| Google Sheets | Penyimpanan data pendaftaran Early Access |
| Google Apps Script | Backend untuk menerima data formulir |

---

## 📂 Struktur Proyek

```text
VELA/
├── public/
│   └── favicon.png
├── src/
│   ├── imports/
│   │   └── Images and portfolio assets
│   ├── App.tsx
│   ├── BookingFlow.tsx
│   ├── index.css
│   └── main.tsx
├── google-apps-script/
│   └── Code.gs
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── INTEGRASI_GOOGLE_SHEETS.md
└── README.md
```

---

## 🚀 Getting Started

Ikuti langkah berikut untuk menjalankan VELA di komputer lokal.

### 1. Clone Repository

```bash
git clone https://github.com/USERNAME/NAMA-REPOSITORY.git
```

Ganti `USERNAME` dan `NAMA-REPOSITORY` dengan informasi repository GitHub yang sesuai.

### 2. Masuk ke Folder Proyek

```bash
cd NAMA-REPOSITORY
```

### 3. Install Dependencies

Pastikan Node.js dan npm sudah terinstal, kemudian jalankan:

```bash
npm install
```

### 4. Jalankan Development Server

```bash
npm run dev
```

Vite akan menampilkan alamat lokal, biasanya:

```text
http://localhost:5173
```

Buka alamat tersebut melalui browser untuk melihat aplikasi VELA.

### 5. Build untuk Production

```bash
npm run build
```

Hasil build akan tersedia di folder `dist/`.

Untuk melihat hasil build secara lokal:

```bash
npm run preview
```

---

## 📊 Konfigurasi Google Sheets

VELA menggunakan Google Sheets dan Google Apps Script untuk menyimpan data pendaftaran Early Access.

Jika kamu melakukan clone repository ini dan ingin menggunakan formulir Early Access, hubungkan proyek dengan Google Sheets milikmu sendiri.

### Langkah 1 — Buat Google Spreadsheet

1. Buka [Google Sheets](https://sheets.google.com/).
2. Buat spreadsheet baru.
3. Siapkan kolom sesuai struktur yang digunakan oleh Google Apps Script pada proyek ini.

### Langkah 2 — Siapkan Google Apps Script

1. Buka spreadsheet yang telah dibuat.
2. Pilih **Ekstensi → Apps Script**.
3. Salin kode dari `google-apps-script/Code.gs` ke editor Apps Script.
4. Simpan kode.

### Langkah 3 — Deploy Apps Script

1. Klik **Deploy → New deployment**.
2. Pilih tipe deployment **Web app**.
3. Atur akses sesuai kebutuhan integrasi.
4. Selesaikan proses deployment.
5. Salin URL Web App yang berakhiran `/exec`.

### Langkah 4 — Hubungkan Endpoint ke VELA

Cari URL Google Apps Script yang digunakan oleh formulir Early Access pada kode aplikasi (misalnya di `src/App.tsx`, jika endpoint didefinisikan di sana).

Ganti URL tersebut dengan URL Web App dari Google Apps Script milikmu sendiri.

> **Penting:** Jangan menggunakan endpoint Google Apps Script milik developer asli VELA untuk menyimpan data pendaftaran proyekmu. Pastikan endpoint dan spreadsheet yang digunakan adalah milikmu sendiri.

Untuk panduan lebih lengkap, lihat `INTEGRASI_GOOGLE_SHEETS.md`.

---

## 🌐 Deployment

VELA dapat di-build dan di-deploy ke layanan hosting website statis seperti Netlify.

Langkah umum:

1. Jalankan `npm run build`.
2. Pastikan folder `dist/` berhasil dibuat.
3. Deploy folder `dist/` ke Netlify.
4. Jika menggunakan formulir Early Access, pastikan endpoint Google Apps Script sudah dikonfigurasi dengan benar.

---

## 🗺️ Roadmap

VELA merupakan proyek yang masih dalam tahap pengembangan. Rencana pengembangan selanjutnya dapat mencakup:

- Penyempurnaan pengalaman booking.
- Pengembangan sistem akun pengguna.
- Integrasi backend dan database.
- Pengembangan dashboard beauty partner.
- Pengelolaan jadwal dan ketersediaan layanan.
- Penyempurnaan sistem ulasan.
- Integrasi pembayaran.

---

## 🤝 Kontribusi

Kontribusi, ide, saran, dan laporan bug sangat terbuka.

Jika ingin berkontribusi:

1. Fork repository ini.
2. Buat branch baru.
3. Lakukan perubahan.
4. Commit perubahan.
5. Buat Pull Request.

---

## 👩‍💻 Developer

VELA dikembangkan sebagai proyek independen dengan tujuan menghadirkan pengalaman digital yang lebih praktis dalam menemukan layanan kecantikan.

---

## ⭐ Support

Jika kamu tertarik dengan proyek ini:

- Berikan ⭐ Star pada repository.
- Bagikan proyek kepada orang lain.
- Berikan masukan atau saran pengembangan.

Terima kasih telah mengunjungi repository VELA!

**VELA — Beauty, Made Simple.**
