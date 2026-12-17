# HR Contract Reminder & NIP Hub

Web dashboard untuk monitoring masa berlaku kontrak karyawan (**PKWT**, **PKWTT**, dan **Magang**) serta manajemen penomoran **NIP** di 8 entitas perusahaan, dengan backend **Google Apps Script (JSON API)** dan penyimpanan **Google Sheets**.

## Entitas yang Didukung
- **Semesta** — PT. Jaring Semesta Berdaya (`SMS`)
- **RWE** — PT. RWE Bhinda (`RWE`)
- **Evolve** — PT. Shankara Kreatif Semesta (`EVL`)
- **GOVE** — PT. Ruang Daya Kreasi (`GOV`)
- **Ruang412** — PT. Ruang Berkarya Mulia (`R12`)
- **Elmoo** — PT. Pijar Ilmu Nuswantara (`ELM`)
- **Javas** — PT. Javas Teknologi Integrator (`JVS`)
- **The Tribes** — PT Media Rakyat Jelata (`TRB`)

## Struktur File
- `index.html` — Aplikasi web frontend (single-file) untuk GitHub Pages.
- `Code.gs` — Backend Google Apps Script berbasis JSON API (`doGet` & `doPost`).
- `.github/workflows/deploy-pages.yml` — Workflow otomatis deploy ke GitHub Pages saat push ke branch `main`.

## Cara Deploy & Menghubungkan ke Google Sheets
1. **Deploy Google Apps Script:**
   - Buka proyek Apps Script yang terhubung ke Google Sheets target.
   - Salin isi `Code.gs` ke editor Apps Script.
   - Klik **Deploy > New deployment > Web app**.
   - Atur **Execute as: Me** dan **Who has access: Anyone** (atau sesuai kebijakan akses yang diinginkan), lalu salin URL `/exec`.
2. **Deploy ke GitHub Pages:**
   - Push repository ini ke GitHub (branch `main`).
   - Di repository GitHub, buka **Settings > Pages** dan pilih **Source: GitHub Actions**.
3. **Hubungkan Frontend ke Backend:**
   - Buka halaman GitHub Pages kamu, klik **⚙ Pengaturan**, lalu tempelkan URL Web App Apps Script (`/exec`) dan atur *Lead Time Reminder* (default `90` hari).
   - Klik **↻ Sync dari Sheet** untuk menarik data awal atau **☁ Simpan ke Sheet** untuk mengirim perubahan.
