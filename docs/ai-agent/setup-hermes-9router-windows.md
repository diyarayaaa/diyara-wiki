---
title: "Setup Hermes Agent + 9Router + Telegram (Windows)"
description: "Panduan langkah demi langkah membangun asisten AI otonom di Windows menggunakan PowerShell, 9Router, dan bot Telegram untuk mengakses file serta terminal PC dari HP."
category: "AI & Otomasi"
tags:
  - hermes
  - 9router
  - telegram
  - windows
  - powershell
  - ai-agent
status: verified
updated: 2026-12-17
difficulty: menengah
---

# Setup Hermes Agent + 9Router + Telegram (Windows)

!!! success "Status: Verified (sudah dipraktekkin langsung)"
    Seluruh langkah dan perintah di artikel ini sudah dicoba langsung di Windows 10/11 menggunakan PowerShell native (tanpa WSL2 atau VPS).

> **Ringkasan:** Panduan langkah demi langkah membangun asisten AI otonom langsung di Windows menggunakan **PowerShell**, mengatur rotasi model gratis maupun hemat biaya lewat **9Router**, dan mengendalikannya penuh dari HP melalui **Telegram** untuk membaca/mengedit file maupun menjalankan perintah di PC.

---

## Tujuan

Setelah mengikuti panduan ini sampai selesai, kamu bisa:

- Menjalankan **Hermes Agent** secara native di Windows (otomatis jalan di background setiap kali login Windows).
- Menghubungkan Hermes ke **bot Telegram pribadi** yang dikunci khusus untuk akunmu sendiri (*allowlist*).
- Menjalankan **9Router** di System Tray Windows untuk menggabungkan beberapa model AI gratis/murah ke dalam satu **Combo** anti-*rate-limit*.
- Mengakses folder, merangkum file, dan menjalankan tugas di PC Windows langsung lewat chat Telegram dari HP.

---

## Kenapa Pakai AI Agent? (vs Chatbot Biasa)

Banyak yang nanya: *"Kenapa repot pasang AI Agent, kenapa nggak langsung buka ChatGPT atau Gemini aja?"*

Singkatnya: **ChatGPT/Gemini biasa itu konsultan** yang cuma kasih jawaban teks di layar, sedangkan **AI Agent (Hermes) adalah asisten yang beneran duduk di depan PC kamu** dan langsung ngerjain tugasnya.

| Aspek | Chatbot Biasa (ChatGPT / Gemini) | AI Agent (Hermes + 9Router) |
|---|---|---|
| **Akses File PC** | Nggak bisa nyentuh file di komputer; kamu harus upload manual satu per satu. | Bisa langsung buka folder Windows, cari dokumen, baca, edit, dan rapikan file di PC dari HP lewat Telegram. |
| **Eksekusi Perintah** | Cuma kasih potongan kode/perintah; kamu sendiri yang copy-paste dan jalanin. | Punya *tools* untuk jalanin perintah PowerShell langsung, bikin script/file, sampai tugas terjadwal otomatis. |
| **Memori & Skill** | Terbatas di dalam sesi/akun cloud penyedia masing-masing. | Menyimpan memori antar-sesi dan *skill* kerja secara lokal di PC kamu, makin lama makin paham proyekmu. |
| **Pilihan Model AI** | Terkunci di satu penyedia saja (OpenAI saja atau Google saja). | Bebas ganti atau gabungkan banyak model (gratis lewat OpenCode Free/NVIDIA maupun berbayar) dalam 1 bot via 9Router. |

!!! tip "Kapan Pakai yang Mana?"
    Kalau cuma mau tanya-jawab cepat atau *brainstorming*, ChatGPT/Gemini biasa sudah cukup. Tapi kalau kamu butuh AI yang bisa **mengakses PC dari jarak jauh dan bekerja langsung di file serta terminal komputermu**, di situlah AI Agent kepakai banget.

---

## Arsitektur & Konsep Kerja

- **Hermes Agent** *(open-source buatan Nous Research)* adalah framework AI agent yang punya memori lokal, kemampuan bikin *skill* sendiri, serta akses langsung ke file dan terminal PowerShell Windows.
- **9Router** adalah proxy lokal *open-source* (`localhost:20128/v1`) yang mengatur dan merotasi request ke berbagai provider AI supaya nggak gampang mentok batas kuota (*rate limit*).

```mermaid
flowchart LR
    HP["📱 HP (Telegram)<br/>Kirim perintah & file"] --> Hermes["☤ Hermes Agent<br/>Akses file & PowerShell"]
    Hermes --> Router["🔀 9Router<br/>localhost:20128/v1"]
    Router --> Model["🧠 Model AI<br/>Combo Tier 1 / 2 / 3"]
```

!!! info "Windows Native vs VPS Linux"
    Di video referensi aslinya, Bang David Alfa Sunarna memakai **VPS Ubuntu** supaya bot nyala 24 jam nonstop di cloud. Karena target panduan ini adalah **mengakses file di PC Windows pribadi lewat HP** tanpa ribet setup Linux/WSL2, kita jalankan 100% native di Windows PowerShell. Pastikan PC dalam posisi menyala (tidak *sleep*) saat mau diakses dari luar.

---

## Prasyarat

| Komponen | Kebutuhan Minimum | Catatan |
|---|---|---|
| **Sistem Operasi** | Windows 10 / Windows 11 (64-bit) | Pakai **Windows PowerShell** langsung tanpa WSL2 / VM. Git & Python (`uv`) otomatis dipasang oleh installer Hermes. |
| **Node.js** | Node.js v18+ | Dibutuhkan untuk menjalankan 9Router. Cek di PowerShell dengan `node -v`. |
| **Telegram** | Akun aktif di HP | Untuk membuat bot dan mengontrol PC dari mana saja. |
| **Akun Provider AI** | Opsional di awal | Setup awal bisa langsung pakai mode gratis bawaan, lalu lanjut tambah OpenCode Free / NVIDIA NIM / lainnya di 9Router. |

!!! tip "Cek & Install Node.js (Kalau Belum Ada)"
    Cek dulu di PowerShell pakai `node -v`. Kalau muncul *not recognized*, install Node.js LTS lewat perintah di bawah (atau unduh dari [nodejs.org](https://nodejs.org)), lalu **tutup dan buka ulang PowerShell**:
    ```powershell
    winget install OpenJS.NodeJS.LTS
    ```

---

## Langkah-langkah

### 1. Install & Quick Setup Hermes Agent (PowerShell)

Kita pasang **Hermes Agent** lebih dulu. Buka **Windows PowerShell** (disarankan *Run as Administrator*), lalu ikuti urutan ini:

1. **Jalankan skrip instalasi resmi:**
   Skrip ini otomatis menyiapkan Git, Python (`uv`), dan perintah `hermes` di Windows kamu:
   ```powershell
   iex (irm https://hermes-agent.nousresearch.com/install.ps1)
   ```
2. **Saat muncul `How do you want to power Hermes?`:**
   Tekan **Enter** untuk memilih default **`1. Free, start now — no account, no API key`**. Ini bikin Hermes langsung aktif tanpa API key dulu (nanti di Langkah 5 baru kita arahkan ke 9Router).
3. **Saat muncul `Help improve Hermes?`:**
   Tekan **Enter** untuk memilih default **`2. No thanks`** supaya telemetri tidak dikirim ke server luar.
4. **Saat muncul `Run Hermes in the background at login? [Y/n]`:**
   Ketik `y` lalu tekan **Enter**. Windows akan otomatis membuat *Scheduled Task* (`Hermes_Gateway`) supaya Hermes langsung jalan di background setiap kali kamu login Windows.

??? example "Lihat contoh output lengkap PowerShell (Langkah 1)"
    ```text
    PS C:\Windows\system32> iex (irm https://hermes-agent.nousresearch.com/install.ps1)

    +---------------------------------------------------------+
    |             * Hermes Agent Installer                    |
    +---------------------------------------------------------+
    |  An open source AI agent by Nous Research.              |
    +---------------------------------------------------------+

    -> installing git 2.56.1+1 (win32-x64)
    [OK] prerequisites ok (git)
    -> Installing the latest stable release (v1.0.4); -Channel main follows every commit
    [OK] Hermes Agent cloned
    -> downloading uv 0.13.5 (win32-x64)
    [OK] bootstrap Python ready; PM prepares the dependency environment
    [OK] dependencies installed
    [OK] config prepared in C:\Users\<NAMA_USER>\AppData\Local\hermes
    [OK] app products and hermes command ready
    [OK] hermes command installed at C:\Users\<NAMA_USER>\AppData\Local\hermes\bin

      How do you want to power Hermes?
      (●)  1. Free, start now — no account, no API key
      Choice [default 1]: 1

    ✓ Free tier ready: nous/welcome. No account or API key needed.
    ✓ Hermes is ready. Model: nous/welcome (free)

      Help improve Hermes?
      (●)  2. No thanks
      Choice [default 2]:
    ✓ Shared metrics off.

    Run Hermes in the background at login? [Y/n]: y
    ✓ Created Scheduled Task 'Hermes_Gateway'
    ℹ Gateway auto-start installed for Windows login.
    ✓ Gateway started via direct spawn (PID: 1508)
    [OK] Hermes Agent install complete. Run: hermes
    ```

---

### 2. Hubungkan ke Bot Telegram

Setelah kembali ke prompt PowerShell, sambungkan Hermes ke Telegram supaya bisa dikontrol dari HP:

1. **Jalankan setup gateway:**
   ```powershell
   hermes setup gateway
   ```
2. **Pilih Telegram:**
   Pada daftar platform, ketik `21` lalu tekan **Enter** sampai muncul centang `[✓] 21. ✈️ Telegram`, kemudian tekan **Enter** sekali lagi untuk konfirmasi.
3. **Pilih metode Automatic:**
   Tekan **Enter** pada pilihan **`[1] Automatic (recommended)`** — kamu nggak perlu copy-paste token bot manual.
4. **Scan QR Code dari HP:**
   Scan QR code yang tampil di PowerShell (atau buka link `https://t.me/NousHostedHermesBot?start=pair_<KODE>`). Di dalam chat **NousHostedHermesBot**:
   - Tekan **Start** → ketuk tombol **Create bot**, lalu tentukan nama dan username bot kamu (contoh: `@asisten_pc_bot`).
   - Setelah bot jadi, ketuk tombol **Connect this bot**.
5. **Kunci izin khusus untuk akun Telegram kamu (*Allowlist*):**
   Kembali ke jendela PowerShell sampai muncul `✓ Bot created successfully!` dan User ID Telegram kamu terdeteksi otomatis:
   - *Allow this Telegram account to use the bot?* → tekan **Enter** (**`1. Yes`**).
   - *Additional allowed user IDs (optional):* → langsung tekan **Enter** (biarkan kosong).
   - *Use your user ID as the home channel?* → tekan **Enter** (**`1. Yes`**) supaya hasil tugas terjadwal/notifikasi dikirim ke DM kamu.
   - *Restart the gateway to pick up changes?* → tekan **Enter** (**`1. Yes`**) sampai muncul `✓ Messaging Platforms (Gateway) configuration complete!`.

!!! danger "Peringatan Keamanan Akses PC"
    Pastikan **hanya Telegram User ID milikmu sendiri** yang masuk ke dalam *allowlist*, dan **jangan pernah** memasukkan bot ini ke grup publik! Karena berjalan di PC pribadi, siapa pun yang diizinkan chat ke bot ini punya akses membaca file dan menjalankan perintah di komputermu.

??? example "Lihat contoh output lengkap PowerShell (Langkah 2)"
    ```text
    PS C:\Windows\system32> hermes setup gateway

    ◆ Messaging Platforms
      Toggle # (or Enter to confirm): 21
      [✓] 21. ✈️ Telegram  (not configured)
      Toggle # (or Enter to confirm):

    ◆ Telegram
      How would you like to create your Telegram bot?
        [1] Automatic (recommended)
        [2] Manual
    Choice [1/2] [1]:

      Contacting Hermes Telegram onboarding service...
      ✓ Pairing created
      Link: https://t.me/NousHostedHermesBot?start=pair_<KODE_PAIRING>

      ✓ Bot created successfully!
    ✓ Telegram token saved
    ✓ Detected your Telegram user ID: <TELEGRAM_USER_ID>

      Allow this Telegram account to use the bot?
      Choice [default 1]:
    Additional allowed user IDs (comma-separated, optional):
    ✓ Telegram allowlist configured - only listed users can use the bot

      Use your user ID (<TELEGRAM_USER_ID>) as the home channel?
      Choice [default 1]:
    ✓ Telegram home channel set

      Restart the gateway to pick up changes?
      Choice [default 1]:
    ✓ Gateway stopped (drained cleanly)
    ✓ Gateway started via direct spawn
    ✓ Messaging Platforms (Gateway) configuration complete!
    ```

**Cek cepat koneksi Telegram:** Buka bot barumu di Telegram lalu tekan **Start** (`/start`). Kalau muncul balasan `♻️ Gateway online — Hermes is back and ready.`, berarti jembatan **Telegram ↔ PC Windows** sudah tersambung! *(Kalau saat ini kamu kirim chat biasa dan muncul `Something went wrong`, itu wajar karena model 9Router belum kita pasang — lanjut ke Langkah 3).*

---

### 3. Install 9Router & Jalankan di Background

Sekarang kita pasang **9Router** sebagai gerbang model AI supaya bisa memakai model gratis (*Tier 3*) maupun model berbayar murah tanpa terikat satu provider.

1. **Izinkan eksekusi skrip PowerShell untuk user saat ini** (supaya perintah `npm` tidak kena blokir *running scripts is disabled*):
   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
   Ketik `Y` lalu tekan **Enter** jika diminta konfirmasi.

2. **Install 9Router:**

    === "npm (Install Permanen — Disarankan)"

        ```powershell
        npm install -g 9router
        ```
        Jika muncul peringatan `npm warn allow-scripts`, izinkan postinstall script 9Router lalu jalankan ulang:
        ```powershell
        npm config set allow-scripts=9router --location=user
        npm install -g 9router
        ```

    === "npx (Tanpa Install Global)"

        ```powershell
        npx 9router
        ```

3. **Jalankan 9Router & sembunyikan ke System Tray:**
   ```powershell
   9router
   ```
   Saat muncul menu `Choose Interface`, geser panah bawah ke **`Hide to Tray (Background)`** lalu tekan **Enter**. Ikon 9Router akan aktif di System Tray Windows (dekat jam kanan bawah) dan jendela PowerShell boleh ditutup.

4. **Buka Dashboard Web 9Router & ganti password default:**
   - Buka browser ke `http://localhost:20128`
   - Login awal memakai password bawaan aplikasi: `123456`
   - Segera masuk ke menu **Settings → Security**, buat password baru kamu sendiri (`<PASSWORD_BARU>`), lalu klik **Set Password**.

??? example "Lihat contoh output PowerShell (Langkah 3)"
    ```text
    PS C:\Windows\system32> 9router

    ========================================
      Choose Interface (v0.6.2)
      🚀 Server: http://localhost:20128
    ========================================

        Web UI (Open in Browser)
        Terminal UI (Interactive CLI)
    > Hide to Tray (Background)
        Exit

    ⏳ Starting background process... (tray icon will appear in ~3s)
    🔔 9Router is now running in background (PID: 6236)
       Server: http://localhost:20128

    💡 You can close this terminal. Right-click tray icon to quit.
    ```

---

### 4. Setup Provider Gratis & Buat Combo di 9Router

Di dalam dashboard `http://localhost:20128`, siapkan API key lokal, provider gratis, dan paket **Combo**:

1. **Buat API Key lokal khusus Hermes (`Endpoint & Key`):**
   - Klik menu **Endpoint & Key** di sidebar kiri → klik **Create API Key**.
   - **Key Name:** isi `Hermes Agent` (atau `hermes`).
   - **Usage limit:** biarkan kosong (*No usage limit*).
   - **Expires:** pilih **`Never`** supaya bot Telegram nggak tiba-tiba mati gara-gara key kedaluwarsa.
   - Klik **Copy** pada API Key lokal yang baru dibuat (`<9ROUTER_LOCAL_KEY>`).

2. **Cek & tambah provider gratis (`Providers`):**
   - Buka menu **Providers** → scroll ke bagian **Free Tier Providers**.
   - Kartu **OpenCode Free** secara bawaan sudah hijau (**Ready**) dan langsung bisa dipakai tanpa daftar akun.
   - *(Opsional tapi disarankan)* Tambahkan provider gratis lain sebagai cadangan — misalnya **NVIDIA NIM** (gratis untuk akun developer) atau **OpenRouter Free** — supaya kalau satu server sibuk, masih ada cadangan.

3. **Gabungkan model ke dalam satu Combo (`Combo & Vision Adapter`):**
   - Buka menu **Combo & Vision Adapter** → klik **+ Create Combo**.
   - Beri nama tanpa spasi, misalnya `hermes-free-combo`.
   - Masukkan 2–3 model gratis pilihanmu (dari OpenCode Free / NVIDIA NIM / OpenRouter Free), lalu klik **Save**.
   - Pilih strategi rotasi pada kartu combo tersebut:
     - **Fallback** *(disarankan)*: Pakai model urutan pertama terus, baru otomatis lompat ke model kedua/ketiga kalau model pertama kena limit atau error.
     - **Round Robin**: Memutar model secara bergiliran di setiap chat.

---

### 5. Sambungkan Hermes ke 9Router

Sekarang kita arahkan otak Hermes Agent ke endpoint lokal 9Router dan Combo tadi:

1. **Buka wizard konfigurasi Hermes di PowerShell:**
   ```powershell
   hermes setup
   ```
2. **Pilih Inference Provider kustom:**
   Ketik angka **`33`** (`custom (direct API)`) lalu tekan **Enter**.
3. **Masukkan URL & API Key lokal 9Router:**
   - Pada `API base URL`, masukkan:
     ```text
     http://localhost:20128/v1
     ```
   - Pada `API key [optional]`, paste `<9ROUTER_LOCAL_KEY>` yang kamu salin di Langkah 4.1 lalu tekan **Enter**.
4. **Pilih mode & model Combo:**
   - *Select API compatibility mode:* tekan **Enter** (**`1. Auto-detect`**).
   - *Select model:* pilih nomor urut `hermes-free-combo` (biasanya muncul paling atas di nomor **`1`**) lalu tekan **Enter**.
5. **Konfirmasi sisa pengaturan wizard:**
   - *Context length in tokens:* tekan **Enter** (biarkan *auto-detect*).
   - *Display name:* tekan **Enter** (`Local (localhost:20128)`).
   - *Select reasoning effort:* tekan **Enter** (`3. medium`).
   - *Terminal Backend:* tekan **Enter** (`7. Keep current (local)`).
   - *Messaging Platforms:* pastikan `[✓] 21. Telegram (configured)` tetap tercentang → tekan **Enter** → pilih **`No`** saat ditanya *Reconfigure Telegram?*.
   - *Restart the gateway to pick up changes?* → pilih **`1. Yes`** supaya bot Telegram langsung ganti ke model 9Router.
   - *Hermes Tool Configuration:* ketik **`6`** (`Done`) lalu tekan **Enter** sampai muncul `✓ Setup Complete!`.

!!! tip "Kalau Terlewat Restart Gateway"
    Kalau di akhir wizard kamu nggak sengaja pilih `No` waktu ditanya restart gateway, cukup jalankan perintah ini di PowerShell:
    ```powershell
    hermes gateway restart
    ```

??? example "Lihat contoh output PowerShell (Langkah 5)"
    ```text
    PS C:\Windows\system32> hermes setup

    ◆ Inference Provider
      Choice [default 1]: 33

    Custom OpenAI-compatible endpoint configuration:
    API base URL [e.g. https://api.example.com/v1]: http://localhost:20128/v1
    API key [optional]: ***********************************
    Verified endpoint via http://localhost:20128/v1/models (1000 model(s) visible)

    Select API compatibility mode:
    Choice [1-4, Enter to keep current/detected]:
      API mode: auto-detect
      Available models:
        1. hermes-free-combo
        ...
      Select model [1-1000] or type name: 1
      Context length auto-detected: 262.1K tokens
    Default model set to: hermes-free-combo (via http://localhost:20128/v1)

    ◆ Messaging Platforms
      [✓] 21. ✈️ Telegram  (configured)
      Reconfigure Telegram? → No
      Restart the gateway to pick up changes? → 1. Yes
    ✓ Gateway stopped (drained cleanly)
    ✓ Gateway started via direct spawn

    ◆ Hermes Tool Configuration
      Choice [default 1]: 6
    ✓ Setup Complete!
    ```

---

### 6. Uji Akses File PC & Tips Memilih Tier Model

Buka kembali chat bot Telegram kamu dari HP, lalu kirim beberapa prompt tes berikut:

1. **Cek model aktif:**
   ```text
   Sekarang kamu pakai model apa?
   ```
   Hermes akan menjawab bahwa sesi berjalan memakai `hermes-free-combo` lewat provider kustom.

2. **Tes baca folder & rangkum file di PC Windows:**
   ```text
   Cek direktori kerja saat ini dan tampilkan daftar folder di Desktop
   ```
   atau:
   ```text
   Baca file catatan.txt di Desktop dan buatkan ringkasannya dalam 5 poin.
   ```

3. **Matikan Sleep otomatis Windows saat dicolok listrik:**
   Buka **Settings → System → Power & battery** di Windows, lalu ubah *Put my device to sleep after* menjadi **Never** (saat *Plugged in*), supaya PC nggak tidur waktu mau kamu akses dari luar rumah.

!!! info "Catatan Pemilihan Model di 9Router (Tier 1 / 2 / 3)"
    Pemilihan tier model sangat berpengaruh ke kecepatan respons dan ketepatan eksekusi tool:

    - **Tier 3 (Gratis — OpenCode Free, NVIDIA NIM, OpenRouter Free):** Cocok banget buat belajar, eksperimen, dan tugas ringan (baca/ringkas file PC). Kelemahannya: respons kadang agak lambat kalau antrean server gratis sedang ramai.
    - **Tier 2 (Berbayar Hemat — GLM, MiniMax, Kimi):** Biaya bulanan jauh lebih murah dibanding langganan AI barat, tapi jauh lebih cepat dan stabil dibanding tier gratis.
    - **Tier 1 (Subscription Pro — Claude, Codex, Gemini, Copilot):** Pilihan paling ngebut dan akurat kalau dipakai untuk coding kompleks atau kerjaan produksi harian.

---

## Verifikasi

Pastikan semua poin di bawah ini sudah terpenuhi sebelum menganggap setup selesai:

- [x] Ikon **9Router** berjalan di System Tray Windows dan `http://localhost:20128` bisa dibuka.
- [x] Password default dashboard 9Router (`123456`) sudah diganti ke password baru.
- [x] Perintah `hermes gateway status` di PowerShell menunjukkan gateway sedang *running*.
- [x] *Allowlist* Telegram hanya berisi User ID pribadi kamu.
- [x] Chat ke bot Telegram dari HP berhasil dijawab memakai model Combo dari 9Router dan bisa menampilkan daftar file/folder di PC.

---

## Troubleshooting

| Gejala / Masalah | Penyebab Umum | Solusi Cepat |
|---|---|---|
| Error `running scripts is disabled on this system` di PowerShell | Windows membatasi eksekusi skrip PowerShell secara default. | Jalankan `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` di PowerShell, ketik `Y`, lalu ulangi perintahnya. |
| Bot Telegram tidak membalas setelah pindah ke 9Router | 9Router belum jalan di background, atau gateway Hermes belum di-restart. | Pastikan 9Router aktif di System Tray (`http://localhost:20128` bisa diakses), lalu jalankan `hermes gateway restart`. |
| Muncul error `HTTP 400: Model is unavailable` di Telegram | Model gratis yang aktif di dalam Combo sedang penuh/down di server penyedianya. | Buka menu **Combo & Vision Adapter** di `http://localhost:20128`, tambahkan 2–3 model gratis cadangan dengan mode **Fallback**, lalu klik **Save** (tidak perlu restart Hermes). |
| Gagal login Web UI 9Router dengan password awal `123456` | Bug hash password awal pada rilis tertentu 9Router. | Cek issue/dokumentasi GitHub 9Router untuk *one-liner* reset password di database SQLite lokal (`~/.9router`), login ulang, lalu ganti password di menu **Settings**. |
| Respons bot terasa lambat atau menggantung | Salah satu provider gratis di dalam Combo sedang antre panjang atau timeout. | Cek menu **Usage** di dashboard 9Router untuk melihat model mana yang lambat/gagal, lalu hapus atau geser urutannya ke bawah di dalam Combo. |

---

## Referensi

- **Video Tutorial Asli (Inspirasi & Arsitektur Dasar):** [David Alfa Sunarna — TUTORIAL PASANG AI AGENT MURAH MERIAH (HERMES AGENT + 9ROUTER)](https://youtu.be/HVGQULc853Y) *(terima kasih banyak untuk Bang David Alfa Sunarna yang sudah membagikan alur arsitektur ini secara terbuka!)*.
- **Dokumentasi awal versi standalone HTML:** [diyarayaaa/panduan-hermes-9router-windows](https://github.com/diyarayaaa/panduan-hermes-9router-windows).
- **Hermes Agent (Nous Research):** `https://hermes-agent.nousresearch.com/`
- **9Router (npm):** `https://www.npmjs.com/package/9router`
