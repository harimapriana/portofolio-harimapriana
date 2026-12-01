# Portofolio — Harim Apriana, S.IP.

Website portofolio statis untuk profil **Data & Research Analyst** (Analisis Data SDM, Riset Kuantitatif, dan Otomasi Alur Kerja).

## Teknologi
- **HTML5** & **JavaScript** (single-page interactive showcase)
- **Tailwind CSS** (CDN)
- **Google Fonts** (`Newsreader` & `Plus Jakarta Sans`)
- **Font Awesome 6**

## Struktur Utama
- `index.html` — Halaman utama portofolio
- `foto-profil.jpg`, `foto-kerja-1..3.jpg` — Foto profil & dokumentasi lapangan
- `sertifikat-*.jpg` — Sertifikat kompetensi (SQL, IBM Data Analysis, Microsoft Office, BNSP)
- `demo-*.mp4` — Video demo proyek interaktif
- `assets/` — Logo institusi & mitra kerja
- `.nojekyll` — Menjalankan GitHub Pages sebagai situs statis murni tanpa proses Jekyll

## Menjalankan Secara Lokal
```bash
python -m http.server 8080
```
Lalu buka `http://localhost:8080`.

## Deployment GitHub Pages
1. Pastikan seluruh berkas portofolio sudah di-push ke branch `main`.
2. Buka **Settings → Pages** pada repositori GitHub.
3. Pada **Source**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.

