---
title: "Setup Hermes Agent + 9Router + Telegram (Windows)"
description: "Panduan menjalankan Hermes Agent di Windows yang terhubung ke 9Router dan bot Telegram."
category: "AI & Otomasi"
tags:
  - hermes
  - 9router
  - telegram
  - windows
  - ai-agent
status: draft
updated: 2026-12-16
difficulty: menengah
---

# Setup Hermes Agent + 9Router + Telegram (Windows)

!!! warning "Status: Draft (belum diverifikasi di wiki ini)"
    Artikel ini masih berupa placeholder draft dan belum diverifikasi di repo wiki ini. Konten lengkap akan dimigrasikan dari repo `panduan-hermes-9router-windows` pada Fase 1.

> **Ringkasan:** Panduan langkah demi langkah memasang Hermes Agent di Windows, menyambungkannya ke 9Router untuk manajemen model AI, dan mengontrolnya lewat bot Telegram.

## Tujuan

Setelah mengikuti artikel ini, kamu bisa:

- Menjalankan Hermes Agent di PC Windows.
- Mengatur 9Router sebagai gateway provider model AI di background.
- Menghubungkan Hermes Agent ke bot Telegram pribadi dengan aman.

## Prasyarat

- Windows 10/11 dengan PowerShell.
- Node.js dan Python terpasang.
- Akun Telegram untuk membuat bot lewat `@BotFather`.

## Langkah-langkah

Outline materi yang akan dimigrasikan:

1. Kenapa pakai AI agent & arsitektur kerjanya
2. Persiapan environment Windows (PowerShell, Node.js, Python)
3. Install Hermes Agent
4. Buat & hubungkan bot Telegram (gunakan placeholder `<TELEGRAM_BOT_TOKEN>`)
5. Install 9Router & jalankan di background
6. Setup provider gratis & combo di 9Router
7. Sambungkan Hermes ke endpoint lokal 9Router
8. Uji akses file PC & ganti model

## Verifikasi

Cara memastikan semuanya berhasil (akan dilengkapi saat migrasi):

- [ ] Service 9Router aktif dan merespons request lokal.
- [ ] Bot Telegram membalas pesan tes dari akun pemilik.

## Troubleshooting

| Gejala | Penyebab | Solusi |
|--------|----------|--------|
| *Akan diisi* | *Akan diisi* | *Akan diisi* |

## Referensi

- Repo sumber awal: `https://diyarayaaa.github.io/panduan-hermes-9router-windows/`
