# STATUS

## Sekarang
- **Project:** Diyara Wiki
- **Fase:** 1 — Artikel pertama (siap mulai)
- **Langkah terakhir:** Merapikan navigasi & tampilan beranda menjadi 3 kategori sementara (`AI & Otomasi`, `Service PC & Laptop`, `Kreasi Konten`) dengan Grid Cards, lulus `mkdocs build --strict`, dan di-commit ke Git lokal.
- **Next action:** Migrasi artikel Hermes ke `docs/ai-agent/setup-hermes-9router-windows.md` (atau push fondasi Fase 0 ke GitHub jika pemilik ingin online-kan dulu).
- **Blocker:** —

## Log sesi

### 2026-12-17 00:07
- Menyederhanakan navigasi & beranda menjadi **3 kategori pilar**: `AI & Otomasi`, `Service PC & Laptop`, dan `Kreasi Konten`.
- Menyesuaikan frontmatter `category` di 5 artikel placeholder dan memverifikasi semua ikon Material/Octicons ter-render jadi SVG (`mkdocs build --strict` lulus dalam 0.42 detik).
- **Pelajaran hari ini:** `pymdownx.emoji` tidak selalu melempar error di `--strict` kalau kode ikon salah ketik, jadi perlu dicek di HTML hasil build agar tidak ada teks `:material-...:` mentah yang lolos.

### 2026-12-16 23:50
- Menyalin `AGENTS.md`, `BLUEPRINT.md`, dan `STATUS.md` dari `diyara-wiki-starter` ke `E:\Project Wiki\diyara-wiki`.
- Membuat `mkdocs.yml`, `requirements.txt`, `.gitignore`, `.github/workflows/deploy.yml`, `drafts/.gitkeep`, `docs/index.md`, dan 5 placeholder draft artikel lengkap dengan frontmatter.
- Membuat virtual environment `.venv` menggunakan `python3.11` (karena alias `python` Windows Store belum aktif) dan menginstal `mkdocs-material` (v9.8.2).
- Verifikasi `mkdocs build --strict` lulus (0 error/warning) dan `mkdocs serve` merespons HTTP 200 di `http://127.0.0.1:8000`.
- Inisialisasi Git lokal (`branch main`) dan commit awal `chore: bootstrap diyara wiki` (belum push ke GitHub sesuai instruksi).
- **Pelajaran hari ini:** Di Windows ini binary Python tersedia sebagai `python3.11` di `~/.local/bin`; membungkus MkDocs di dalam `.venv` membuat perintah `python` dan `mkdocs` jalan konsisten tanpa bentrok dengan App Execution Alias Windows Store.

### 2026-12-15
- Menyusun ide wiki + alur kerja dengan Antigravity.
- Membuat `BLUEPRINT.md`, `AGENTS.md`, dan `STATUS.md`.
- Next: Fase 0 — buat repo dan setup MkDocs.
