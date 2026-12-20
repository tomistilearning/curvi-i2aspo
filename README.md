# CURVI — Buku Tamu & Feedback Booth (I2ASPO)

**Kompetisi:** I2ASPO (International Applied Science Project Olympiad) — Social Science  
**Instansi:** SMP NEGERI 5 YOGYAKARTA  
**Judul Penelitian:** CURVI: A Solution for Transactional Independence and Mobility for the Visually Impaired — An Audio-Visual Financial and Navigation Assistant  
**Tim Peneliti:** Omar Farabi Albustomi & Jason Xaviero Bestafa

## Arsitektur
- **Frontend:** Static HTML/CSS/JS tunggal (`index.html`), mobile-first, kontras tinggi (WCAG AA/AAA), ramah screen-reader, di-host melalui **GitHub Pages**.
- **Backend & Penyimpanan:** Pengiriman langsung ke **Native Google Forms** (`formResponse`) yang terhubung ke **Google Sheets** di Google Drive (tahan ribuan kunjungan bersamaan tanpa kuota API manual).
- **Proteksi Klien:** Debounce anti double-submit, `Submission_ID` unik untuk deduplikasi di Sheets, auto-retry exponential backoff, sanitasi formula-injection, dan penyimpanan sementara `localStorage` saat sinyal pameran lemah.

## Cara Deploy ke GitHub Pages
1. Buat repository publik baru bernama `curvi-i2aspo` di GitHub.
2. Upload seluruh file di folder ini (`index.html`, `404.html`, `.nojekyll`, `README.md`) ke branch `main`.
3. Buka **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pilih branch `main` / `/ (root)`, lalu klik **Save**.
