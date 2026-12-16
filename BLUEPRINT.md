# IDE: Diyara Wiki — Wiki Ilmu Pribadi yang Dirawat oleh AI Agent

> **Dokumen ini adalah blueprint, bukan wiki-nya.**
> Cara pakai: buka Antigravity di folder repo wiki, suruh dia baca file ini, lalu kerjakan **Fase 0**.
> Setelah repo jadi, file ini disimpan sebagai `BLUEPRINT.md` di root repo.

---

## 1. Ringkasan ide

Aku mau punya **wiki pribadi** yang isinya ilmu-ilmu yang sudah aku pelajari dan praktekin sendiri — bukan kumpulan link, bukan catatan orang lain. Wiki ini dirawat dengan bantuan **AI agent (Antigravity)**, supaya aku nggak males dan nggak stuck gara-gara lupa alur kerja.

Prinsipnya:

> **Belajar sesuatu → langsung dicatat → dirapikan jadi artikel → dipublish.**
> AI yang ngingetin alurnya, bukan aku yang harus ingat semuanya.

---

## 2. Tujuan (4 poin)

1. **Portfolio / bukti kerja**
   Bisa ditunjukkan ke klien, atasan, atau calon kerja: "ini wiki saya, isinya cara saya kerja dan hal-hal yang sudah saya coba."

2. **Referensi pribadi**
   Kalau lupa perintah, setting, atau langkah, tinggal buka wiki — nggak perlu mulai dari nol.

3. **Bahan konten**
   Artikel wiki bisa diubah jadi script video Shorts, caption Instagram, atau thread Twitter.

4. **Referensi tim / asisten**
   Kalau ada rekan kerja atau AI assistant yang butuh konteks, wiki jadi sumber awal yang sudah teruji.

---

## 3. Prinsip kerja (anti-males & anti-stuck)

Ini bagian terpenting. Tanpa ini, wiki akan jadi proyek yang mangkrak.

- **Satu sesi = satu langkah kecil.**
  Jangan pernah menargetkan "selesaikan wiki". Targetnya: "hari ini satu artikel draft jadi", atau "hari ini satu bagian selesai".

- **`STATUS.md` adalah sumber kebenaran.**
  Setiap sesi dimulai dengan membaca `STATUS.md`, dan diakhiri dengan memperbarui `STATUS.md`.
  Isinya: sedang di mana, langkah terakhir, next action, blocker.

- **Jangan mulai dari nol.**
  Kalau buka project dan lupa alurnya, baca `STATUS.md` → lanjut dari "Next action". Bukan mikir ulang dari awal.

- **Tulis blocker, jangan diem.**
  Kalau stuck lebih dari 10 menit, tulis di `STATUS.md`:
  "Blocker: ... | Sudah dicoba: ... | Butuh: ..."
  Lalu minta bantuan AI / cari referensi. Jangan biarkan project menggantung tanpa catatan.

- **Verifikasi sebelum publish.**
  Artikel yang sudah dipraktekkin sendiri dapat label `status: verified`. Yang masih teori dapat `status: draft`. Jangan campur.

- **Bahasa Indonesia, santai, jelas.**
  Wiki ini untuk diriku sendiri dan orang Indonesia. Nggak perlu bahasa korporat.

---

## 4. Ruang lingkup

### 5 topik inti (fase pertama)

1. **Setup Hermes Agent + 9Router + Telegram (Windows)**
   Pindahkan dari repo lama `panduan-hermes-9router-windows` ke wiki.

2. **Bikin video Shorts pakai AI gratis**
   Alur dari ide → script → voiceover → visual → subtitle → render 9:16.

3. **Cara install Ubuntu**
   Dari bikin bootable USB sampai dual boot dan driver.

4. **Cara install Windows**
   Dari ISO resmi, Rufus, BIOS, partisi, driver, sampai aktivasi legal.

5. **Bikin aplikasi pakai AppSheet + Spreadsheet + Apps Script**
   Contoh: aplikasi inventaris servis/RMA sederhana.

### Yang TIDAK masuk wiki publik

- Catatan recovery akun pribadi (ada data sensitif).
- Latihan WiFi hacking / catatan lab internal.
- Arsip kerja `E:\Alyssa General\` (itu memori kerja, bukan publik).
- Password, token, API key, email pribadi, IP privat yang sensitif.
- File mentah yang belum diverifikasi (taruh di `drafts/`, bukan `docs/`).

---

## 5. Arsitektur

### Stack

- **MkDocs + Material for MkDocs** — static site generator berbasis Python.
  Alasan: search bawaan, sidebar otomatis, dark mode, mobile-friendly, dan hasil akhirnya HTML statis yang bisa di-host gratis di GitHub Pages.
- **Markdown** untuk semua artikel.
- **GitHub** untuk versi & kolaborasi.
- **GitHub Pages** untuk hosting gratis.
- **Antigravity** sebagai "editor + operator" yang menjalankan perintah, menulis draft, dan deploy.

### Struktur repo

```text
diyara-wiki/
├─ AGENTS.md                  # aturan untuk Antigravity (dibaca setiap sesi)
├─ STATUS.md                  # status kerja: sekarang di mana, next action, blocker
├─ BLUEPRINT.md               # dokumen ini
├─ mkdocs.yml                 # konfigurasi wiki
├─ requirements.txt           # mkdocs-material
├─ drafts/                    # catatan mentah, belum dipublish
│  └─ YYYY-MM-DD_slug.md
├─ docs/
│  ├─ index.md                # halaman utama
│  ├─ ai-agent/
│  │  └─ setup-hermes-9router-windows.md
│  ├─ konten/
│  │  └─ video-short-ai-gratis.md
│  ├─ os/
│  │  ├─ install-ubuntu.md
│  │  └─ install-windows.md
│  └─ otomasi/
│     └─ appsheet-spreadsheet-apps-script.md
└─ .github/
   └─ workflows/
      └─ deploy.yml           # auto-deploy ke GitHub Pages
```

### Alur data

```text
Belajar / praktek
      ↓
drafts/YYYY-MM-DD_slug.md   (catatan mentah, boleh berantakan)
      ↓  (dirapikan oleh Antigravity)
docs/<kategori>/<slug>.md   (artikel jadi, ada frontmatter)
      ↓  (mkdocs build --strict)
GitHub Pages                (publish)
      ↓
STATUS.md diperbarui        (next action berikutnya)
```

---

## 6. Peran Antigravity

Antigravity **bukan** yang belajar. Dia yang:

- Menjaga alur: baca `STATUS.md`, ingatkan next action, cegah project mangkrak.
- Menulis draft artikel dari catatan mentah / hasil sesi belajar.
- Merapikan struktur: frontmatter, heading, code block, link internal.
- Menjalankan perintah: `mkdocs serve`, `mkdocs build --strict`, `git commit`, `git push`, `mkdocs gh-deploy`.
- Memeriksa konsistensi: nav di `mkdocs.yml`, link mati, gambar hilang.
- Menjaga aturan keamanan: tidak menyimpan kredensial, tidak menulis data pribadi.

Antigravity **tidak boleh**:

- Menghapus artikel / folder tanpa izin.
- Menulis password, token, API key, atau data pribadi ke file mana pun.
- Mengklaim suatu langkah "berhasil" tanpa bukti output.
- Mengubah topik di luar 5 topik inti tanpa persetujuan.

---

## 7. File kunci

### 7.1 `AGENTS.md` (aturan untuk Antigravity)

Isi lengkapnya ada di file terpisah `AGENTS.md` (siap copy ke repo). Ringkasnya:

- Selalu baca `STATUS.md` dulu sebelum kerja.
- Kerja per langkah kecil; setelah selesai, update `STATUS.md`.
- Bahasa Indonesia, santai, jelas.
- Jangan simpan kredensial.
- Setiap artikel wajib punya frontmatter.
- Sebelum commit: `mkdocs build --strict` harus lulus.
- Commit message: `docs: <judul artikel>` atau `chore: <perubahan>`.
- Kalau ragu, tanya. Jangan berasumsi.

### 7.2 `STATUS.md` (format)

```markdown
# STATUS

## Sekarang
- **Project:** Diyara Wiki
- **Fase:** 1 — Migrasi artikel Hermes
- **Langkah terakhir:** Repo dibuat, MkDocs jalan di lokal
- **Next action:** Pindahkan artikel Hermes ke `docs/ai-agent/setup-hermes-9router-windows.md`
- **Blocker:** —

## Log sesi

### 2026-12-15 20:00
- Bikin repo `diyara-wiki`
- Setup MkDocs Material
- `mkdocs serve` jalan di http://127.0.0.1:8000
- Next: migrasi artikel Hermes
```

### 7.3 Template artikel

Lihat bagian 10.

### 7.4 `mkdocs.yml` (contoh minimal)

```yaml
site_name: Diyara Wiki
site_description: Catatan ilmu, tutorial, dan eksperimen Wandi Aditya Putra
site_author: diyarayaaa
site_url: https://diyarayaaa.github.io/diyara-wiki/

theme:
  name: material
  language: id
  palette:
    - scheme: default
      primary: indigo
      accent: orange
      toggle:
        icon: material/brightness-7
        name: Mode gelap
    - scheme: slate
      primary: indigo
      accent: orange
      toggle:
        icon: material/brightness-4
        name: Mode terang
  features:
    - navigation.sections
    - navigation.top
    - search.suggest
    - search.highlight
    - content.code.copy

plugins:
  - search

markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.superfences
  - pymdownx.highlight
  - pymdownx.tabbed
  - toc:
      permalink: true

nav:
  - Beranda: index.md
  - AI & Agent:
      - Setup Hermes + 9Router + Telegram: ai-agent/setup-hermes-9router-windows.md
  - Konten:
      - Video Shorts pakai AI Gratis: konten/video-short-ai-gratis.md
  - Sistem Operasi:
      - Install Ubuntu: os/install-ubuntu.md
      - Install Windows: os/install-windows.md
  - Otomasi:
      - AppSheet + Spreadsheet + Apps Script: otomasi/appsheet-spreadsheet-apps-script.md
```

---

## 8. Alur kerja (6 langkah per sesi)

### Langkah 1 — Buka sesi (2 menit)

Prompt ke Antigravity:

> "Baca `AGENTS.md` dan `STATUS.md`. Ringkas: sekarang di mana, next action apa. Jangan kerjakan apa pun sebelum aku bilang lanjut."

### Langkah 2 — Kerjakan satu langkah kecil (15–60 menit)

Prompt:

> "Kerjakan next action di `STATUS.md`: <tulis next action>. Kalau butuh perintah, jalankan dan tunjukkan output aslinya. Kalau gagal, catat error-nya, jangan diem."

### Langkah 3 — Catat hasil belajar (5 menit)

Prompt:

> "Buat draft artikel dari sesi ini di `drafts/YYYY-MM-DD_<slug>.md` pakai template artikel. Isi bagian yang sudah terbukti saja. Tandai yang belum diverifikasi."

### Langkah 4 — Rapikan jadi artikel (10 menit)

Prompt:

> "Pindahkan draft tadi ke `docs/<kategori>/<slug>.md`, lengkapi frontmatter, tambahkan ke nav `mkdocs.yml`, dan jalankan `mkdocs build --strict`. Kalau ada error, perbaiki dulu."

### Langkah 5 — Publish (2 menit)

Prompt:

> "Commit dengan pesan `docs: <judul>`, push ke GitHub, lalu deploy ke GitHub Pages. Tunjukkan URL hasil deploy."

### Langkah 6 — Tutup sesi (2 menit)

Prompt:

> "Update `STATUS.md`: langkah terakhir, next action, blocker (kalau ada). Tulis juga satu baris pelajaran yang aku dapat hari ini."

---

## 9. Prompt siap tempel

### 9.1 Prompt pembuka repo (Fase 0)

```text
Kamu adalah operator repo wiki saya. Baca BLUEPRINT.md dan AGENTS.md.

Tugas Fase 0:
1. Buat repo Git lokal `diyara-wiki` sesuai struktur di BLUEPRINT.md.
2. Buat `mkdocs.yml`, `requirements.txt`, `docs/index.md`, dan folder kategori.
3. Buat `STATUS.md` dari template di BLUEPRINT.md.
4. Jalankan `python -m pip install -r requirements.txt`, lalu `mkdocs serve` dan pastikan tidak error.
5. Tunjukkan output `mkdocs build --strict` dan URL lokal.
6. Jangan push ke GitHub dulu sampai aku cek.
```

### 9.2 Prompt "aku lupa alurnya"

```text
Aku baru buka project ini dan lupa sudah sampai mana.
Baca STATUS.md, lalu jawab:
- Project ini sedang di fase apa?
- Apa langkah terakhir yang sudah selesai?
- Apa next action-nya?
- Apa blocker yang tercatat?
Setelah itu tunggu instruksiku.
```

### 9.3 Prompt "lanjutkan"

```text
Lanjutkan dari next action di STATUS.md. Kerjakan satu langkah kecil saja.
Tunjukkan perintah yang kamu jalankan dan output aslinya.
Setelah selesai, update STATUS.md.
```

### 9.4 Prompt "ubah sesi belajar jadi artikel"

```text
Dari catatan sesi ini, buat artikel wiki di docs/<kategori>/<slug>.md.
Gunakan template artikel. Aturan:
- Hanya tulis yang sudah aku praktekin; tandai yang masih teori.
- Sertakan perintah yang benar-benar jalan dan output ringkasnya.
- Tambahkan bagian "Kesalahan yang sempat terjadi" kalau ada.
- Update nav mkdocs.yml dan jalankan mkdocs build --strict.
```

### 9.5 Prompt "cek wiki"

```text
Periksa wiki:
- Semua link internal valid?
- Semua gambar ada?
- Semua artikel punya frontmatter lengkap?
- Ada yang statusnya draft tapi sudah masuk nav?
Jalankan mkdocs build --strict dan laporkan hasilnya.
```

---

## 10. Template artikel

```markdown
---
title: "Judul Artikel"
description: "Satu kalimat: artikel ini membahas apa."
category: "AI & Agent"       # AI & Agent | Konten | Sistem Operasi | Otomasi
tags:
  - hermes
  - windows
  - telegram
status: draft                # draft | verified
updated: 2026-12-15
difficulty: pemula           # pemula | menengah | lanjut
---

# Judul Artikel

> **Ringkasan:** 2–3 kalimat tentang apa yang akan dipelajari dan hasil akhirnya.

## Tujuan

Setelah mengikuti artikel ini, kamu bisa:
- ...
- ...

## Prasyarat

- ...
- ...

## Langkah-langkah

### 1. ...

Penjelasan singkat.

```bash
# perintah
```

Output yang diharapkan:

```text
...
```

### 2. ...

## Verifikasi

Cara memastikan semuanya berhasil:
- ...
- ...

## Kesalahan yang sempat terjadi

| Gejala | Penyebab | Solusi |
|--------|----------|--------|
| ... | ... | ... |

## Catatan pribadi

- Hal yang aku pelajari hari ini:
- Hal yang masih perlu dicoba:
- Referensi:

## Referensi

- ...
```

---

## 11. Rencana 5 artikel

### Artikel 1 — Setup Hermes Agent + 9Router + Telegram (Windows)

Status: **hampir siap** — tinggal migrasi dari repo lama.

Outline:
- Kenapa pakai AI agent
- Arsitektur & konsep kerja
- Prasyarat: Windows, PowerShell, Node.js, Python
- Install Hermes Agent
- Hubungkan ke bot Telegram
- Install 9Router & jalankan di background
- Setup provider OpenCode Free & combo
- Sambungkan Hermes ke 9Router
- Uji akses file PC & pilih model
- Troubleshooting umum

Sumber: `https://diyarayaaa.github.io/panduan-hermes-9router-windows/`

### Artikel 2 — Bikin Video Shorts pakai AI Gratis

Status: **draft** — perlu praktek & screenshot.

Outline:
- Pilih niche & format 9:16
- Alur produksi: ide → script → voiceover → visual → subtitle → render
- Tools gratis: Remotion, TTS gratis, stock footage, Canva/CapCut
- Struktur script Shorts (hook 3 detik, isi, CTA)
- Bikin subtitle karaoke
- Render 1080×1920
- Checklist kualitas sebelum upload
- Contoh workflow yang sudah terbukti

### Artikel 3 — Cara Install Ubuntu

Status: **draft** — perlu praktek di VM/laptop.

Outline:
- Persiapan: ISO resmi, USB, backup
- Bikin bootable USB (Ventoy/Rufus)
- Masuk BIOS/UEFI, atur boot order
- Secure Boot: kapan perlu dimatikan
- Partisi: dual boot vs full install
- Proses install
- Post-install: update, driver WiFi, codec
- Troubleshooting umum

### Artikel 4 — Cara Install Windows

Status: **draft** — perlu praktek.

Outline:
- Persiapan: ISO resmi, USB 8 GB+
- Bikin bootable USB (Rufus/Media Creation Tool)
- Masuk BIOS/UEFI
- Partisi & format
- Proses install
- Install driver & update
- Aktivasi legal
- Troubleshooting umum

### Artikel 5 — Bikin Aplikasi pakai AppSheet + Spreadsheet + Apps Script

Status: **draft** — perlu contoh nyata.

Outline:
- Konsep: Spreadsheet sebagai database
- Struktur tabel: barang, servis, pelanggan, transaksi
- Bikin app di AppSheet dari Sheet
- Tampilan & form
- Otomasi dengan Apps Script: kirim email, update status, webhook
- Contoh app: inventaris servis/RMA
- Deploy & share ke pengguna
- Limitasi versi gratis

---

## 12. Roadmap

### Fase 0 — Fondasi (1 sesi)

- [ ] Buat repo `diyara-wiki`
- [ ] Setup MkDocs Material
- [ ] `mkdocs serve` jalan
- [ ] `STATUS.md` awal
- [ ] `AGENTS.md` ada

### Fase 1 — Artikel pertama (1–2 sesi)

- [ ] Migrasi artikel Hermes ke `docs/ai-agent/`
- [ ] Tambah nav
- [ ] `mkdocs build --strict` lulus
- [ ] Push ke GitHub
- [ ] Deploy GitHub Pages

### Fase 2 — Artikel 2 & 3 (2–4 sesi)

- [ ] Video Shorts AI gratis
- [ ] Install Ubuntu
- [ ] Keduanya status `verified` (sudah dipraktekkin)

### Fase 3 — Artikel 4 & 5 (2–4 sesi)

- [ ] Install Windows
- [ ] AppSheet + Spreadsheet + Apps Script

### Fase 4 — Polish (1 sesi)

- [ ] Custom domain (kalau jadi beli `diyarawiki.cc`)
- [ ] Halaman "Tentang"
- [ ] Link dari repo lama ke wiki baru
- [ ] Cek mobile & dark mode

---

## 13. Definition of Done

Sebuah artikel dianggap selesai kalau:

- [ ] Punya frontmatter lengkap (title, description, category, tags, status, updated, difficulty).
- [ ] Ada bagian Tujuan, Prasyarat, Langkah, Verifikasi, Troubleshooting.
- [ ] Perintah yang ditulis sudah dijalankan sendiri dan output-nya dicantumkan.
- [ ] Tidak ada password/token/data pribadi.
- [ ] `mkdocs build --strict` lulus.
- [ ] Sudah masuk nav `mkdocs.yml`.
- [ ] Sudah di-commit & push.
- [ ] `STATUS.md` diperbarui.

---

## 14. Aturan keamanan

- **Jangan pernah** menyimpan password, token, API key, atau kredensial di repo.
- Gunakan placeholder: `<TOKEN>`, `<EMAIL>`, `<IP-PC>`, `<PASSWORD>`.
- Jangan menulis IP publik / port terbuka yang bisa disalahgunakan.
- Jangan menulis data pelanggan (nama, alamat, nomor HP) — anonimkan.
- Kalau perlu contoh kredensial, pakai nilai palsu yang jelas: `contoh-token-123`.
- File `drafts/` boleh berantakan, tapi tetap jangan menyimpan kredensial.

---

## 15. Ukuran keberhasilan

- Dalam 2 minggu: minimal **2 artikel** publish.
- Dalam 1 bulan: minimal **5 artikel** (sesuai scope).
- Setiap sesi belajar meninggalkan **jejak** di `STATUS.md` dan `drafts/`.
- Aku bisa buka wiki dari HP dan menemukan jawaban dalam < 1 menit.
- Aku nggak pernah lagi nanya "project ini sampai mana?" ke diri sendiri.

---

## 16. Ide lanjutan (belum sekarang)

- **Pencarian semantic** — cari pakai kalimat, bukan cuma kata kunci.
- **Versioning** — simpan versi lama artikel.
- **Komentar** — pakai Giscus (GitHub Discussions).
- **Newsletter** — kirim artikel baru via email.
- **Analytics ringan** — lihat artikel paling dibaca.
- **Custom domain** — `diyarawiki.cc`.
- **Auto-post ke sosial media** — artikel baru → thread Twitter / caption Instagram.

---

## 17. Cara memulai hari ini

1. Buka Antigravity.
2. Buat folder `E:\Project Wiki\diyara-wiki` (atau di mana pun kamu mau).
3. Copy file `AGENTS.md` ke folder itu.
4. Copy file ini ke folder itu dengan nama `BLUEPRINT.md`.
5. Paste **Prompt 9.1** ke Antigravity.
6. Setelah selesai, jalankan `mkdocs serve` dan buka `http://127.0.0.1:8000`.
7. Kalau sudah OK, baru push ke GitHub.

---

*Dibuat oleh Alyssa untuk Diya — 2026-12-15.*
