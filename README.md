# PIJAR — Sistem Pengaduan & Aspirasi Siswa SMKN 3 Medan

Aplikasi web untuk menyalurkan aspirasi, laporan, dan pengaduan siswa di lingkungan **SMKN 3 Medan** secara terstruktur, transparan, dan mudah ditindaklanjuti oleh pihak sekolah.

> **Demo / Tautan Aplikasi:** [https://pijar-smkn-3-medan.ai.studio/](https://pijar-smkn-3-medan.ai.studio/)

---

## Fitur Utama

* **Pengajuan Pengaduan / Aspirasi:** Siswa dapat mengirimkan laporan atau masukan (misalnya terkait fasilitas, kegiatan belajar, atau lingkungan sekolah) lengkap dengan kategori dan deskripsi.
* **Pelacakan Status Laporan:** Pemantauan status tindak lanjut laporan (misalnya *Menunggu*, *Diproses*, atau *Selesai*) menggunakan kode tiket atau identitas akun sesuai alur aplikasi.
* **Panel Admin / Petugas Sekolah:** Pengelolaan, penyaringan, pembaruan status, dan pemberian tanggapan resmi terhadap laporan yang masuk.
* **Privasi & Keamanan Data:** Pembatasan akses data sensitif agar identitas pelapor dan isi laporan hanya dapat diakses oleh pihak berwenang.

---

## Arsitektur & Teknologi

Sesuaikan bagian berikut dengan stack yang digunakan pada repositori ini:

* **Frontend:** `[Contoh: React / Next.js / Vite / Tailwind CSS]`
* **Backend / API:** `[Contoh: Node.js / Express / Next.js Route Handlers / Serverless]`
* **Database & Auth:** `[Contoh: PostgreSQL / MySQL / Supabase / Firebase]`
* **Deployment:** `[Contoh: AI Studio / Vercel / VPS]`

---

## Struktur Direktori

Sesuaikan struktur folder berikut dengan isi repositori proyek Anda:

```text
.
├── public/             # Aset statis (logo sekolah, ikon, gambar)
├── src/
│   ├── components/     # Komponen UI yang dapat digunakan kembali
│   ├── pages/ atau app/# Halaman / rute aplikasi
│   ├── services/       # Integrasi API atau panggilan database
│   └── utils/          # Fungsi pembantu dan validasi
├── .env.example        # Contoh variabel lingkungan
├── package.json
└── README.md
