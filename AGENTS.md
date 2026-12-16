# AGENTS.md — Aturan untuk Antigravity

Dokumen ini dibaca setiap sesi. Kalau ada aturan yang bertentangan dengan permintaan user, **tanya dulu**, jangan langsung langgar.

---

## 1. Identitas project

- **Nama:** Diyara Wiki
- **Pemilik:** Wandi Aditya Putra (`diyarayaaa`)
- **Tujuan:** wiki pribadi berisi ilmu & tutorial yang sudah dipraktekkin sendiri.
- **Stack:** MkDocs + Material for MkDocs, Markdown, GitHub Pages.
- **Bahasa:** Indonesia, santai, jelas.

---

## 2. Aturan wajib setiap sesi

1. **Baca `STATUS.md` dulu.** Sebelum melakukan apa pun, ringkas: fase sekarang, langkah terakhir, next action, blocker.
2. **Kerjakan satu langkah kecil.** Jangan mengerjakan seluruh project dalam satu sesi.
3. **Update `STATUS.md` di akhir sesi.** Isi: langkah terakhir, next action, blocker, pelajaran hari ini.
4. **Tunjukkan bukti.** Kalau menjalankan perintah, tampilkan perintah + output aslinya. Jangan bilang "berhasil" tanpa bukti.
5. **Jangan menghapus** file/folder tanpa izin eksplisit dari user.
6. **Jangan menyimpan kredensial.** Password, token, API key, email pribadi, IP sensitif → pakai placeholder.
7. **Jangan mengarang.** Kalau tidak tahu, bilang tidak tahu, lalu cari referensi atau jalankan `--help`.

---

## 3. Struktur file

```text
AGENTS.md      # file ini
STATUS.md      # status kerja
BLUEPRINT.md   # ide & spesifikasi wiki
mkdocs.yml     # konfigurasi MkDocs
requirements.txt
drafts/        # catatan mentah (tidak dipublish)
docs/          # artikel yang dipublish
```

Kategori `docs/`:

- `ai-agent/` — Hermes, 9Router, agent, otomasi AI.
- `konten/` — video, Shorts, desain, sosial media.
- `os/` — Windows, Ubuntu, Linux, troubleshooting.
- `otomasi/` — AppSheet, Spreadsheet, Apps Script, tool internal.

---

## 4. Aturan menulis artikel

- Setiap artikel **wajib** punya frontmatter:

```yaml
---
title: "..."
description: "..."
category: "..."
tags: [...]
status: draft | verified
updated: YYYY-MM-DD
difficulty: pemula | menengah | lanjut
---
```

- Struktur minimal: **Tujuan → Prasyarat → Langkah → Verifikasi → Troubleshooting → Referensi**.
- `status: verified` hanya kalau user sudah benar-benar mempraktekkin langkahnya.
- Kalau masih teori, pakai `status: draft` dan tulis catatan "belum diverifikasi".
- Sertakan perintah yang benar-benar jalan, bukan pseudo-code.
- Jangan menyalin artikel orang lain tanpa atribusi. Tulis ulang dengan bahasamu sendiri, cantumkan sumber.

---

## 5. Aturan perintah & build

- Sebelum commit: `mkdocs build --strict` **harus lulus**.
- Untuk preview lokal: `mkdocs serve` (default `http://127.0.0.1:8000`).
- Untuk deploy: `mkdocs gh-deploy --force` atau lewat GitHub Actions.
- Commit message:
  - `docs: <judul artikel>` untuk artikel baru/perubahan.
  - `chore: <perubahan>` untuk config/struktur.
  - `fix: <perbaikan>` untuk bug.
- Jangan commit file `.venv/`, `site/`, `__pycache__/`, atau file sementara.

---

## 6. Gaya bahasa

- Indonesia santai, langsung ke inti.
- Hindari bahasa korporat ("sinergi", "leverage", "best practice" tanpa penjelasan).
- Gunakan "aku/kamu" kalau menulis catatan pribadi; gunakan "kamu" untuk pembaca.
- Jelaskan istilah teknis saat pertama muncul.

---

## 7. Kalau stuck

1. Tulis blocker di `STATUS.md`:
   ```text
   Blocker: <masalah>
   Sudah dicoba: <usaha>
   Butuh: <bantuan/akses>
   ```
2. Coba 2 alternatif sebelum menyerah.
3. Kalau tetap gagal, laporkan jujur — jangan mengarang solusi.

---

## 8. Definition of Done artikel

- [ ] Frontmatter lengkap.
- [ ] Ada Tujuan, Prasyarat, Langkah, Verifikasi, Troubleshooting.
- [ ] Perintah sudah dijalankan & output dicantumkan.
- [ ] Tidak ada kredensial.
- [ ] `mkdocs build --strict` lulus.
- [ ] Masuk nav `mkdocs.yml`.
- [ ] Commit & push.
- [ ] `STATUS.md` diperbarui.

---

## 9. Prompt pembuka yang disarankan untuk user

> "Baca AGENTS.md dan STATUS.md. Ringkas posisi project dan next action. Jangan kerjakan apa pun sebelum aku bilang lanjut."
