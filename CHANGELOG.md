# Changelog — Palelo ! Stone Age Adventure

## v2.0.5 (2026-12-15)
- **Native Rust Leaderboard Client (`submit_leaderboard_native` & `fetch_leaderboard_native`)**: Pengiriman dan pengambilan data leaderboard global sekarang dieksekusi langsung melalui HTTP Rust native (`ureq` + HMAC-SHA256) ke `https://score.frans.web.id` (bebas dari kendala CORS/TLS WebView2 maupun efek obfuskasi JS).
- **Perbaikan Modal Profil & Simpan High Score**: Mencegah double-submit saat menekan `Enter`/`Spasi`, otomatis membaca high score tersimpan dari save data saat membuka Papan Skor, dan memberi info toast yang jelas bila skor masih 0.

## v2.0.4 (2026-12-15)
- **Perbaikan Penuh Leaderboard Global (`score.frans.web.id`)**:
  - Otomatis mengirim skor ke server setiap kali menyelesaikan **Stage Clear** (`1-1`, `1-2`, dst.) maupun **Game Over** jika pemain sudah mengisi Nama & Email.
  - Memperbaiki *stale* `pendingStage` & *timeout* jaringan (diperpanjang ke 6–8 detik) agar skor tetap terkirim pada koneksi lambat.
  - Penyesuaian batas kewajaran skor kumulatif per World di backend D1 (`score.frans.web.id`) dan deduplikasi *best score* per email.

## v2.0.3 (2026-12-15)
- **Splash Screen Sinematik 3-Babak (10 Detik)**: Intro layar lebar ber-letterbox dengan *camera push-in*, berkas cahaya matahari menembus hutan, siluet pterodactyl terbang, api unggun tebing, jatuhnya prasasti judul berdebu & bergetar, koreografi lari masuk → joget bareng → pukulan `BONK!` ber-efek *hit-stop flash* & gelombang kejut, serta bar loading di letterbox bawah.
- **Logo Batu Zaman Batu `PALELO !` (`440×124`)**: Papan batu pasir purba bergerigi dengan mahkota paku batu, balok kayu bertulang berikat tali rami silang (`X`), ukiran petroglif gua, lumut/sulur hutan, dan huruf monolith batu bertakik baut ukiran.
- **Mewarisi Forced Auto-Update System**: Mengunci permainan jika tersedia versi lebih baru dan menginstal update di background secara otomatis.

## v2.0.1 (2026-12-15)
- **Hi-Res Boot Splash (10 Detik + Indikator Loading Lengkap)**: Layar splash tampil 10 detik menggunakan sprite hi-res (`64x64` Palelo & `112x88` T-Rex detail) dengan papan batu berukir **`PALELO !`** berbaut, progress bar berkilau + persentase (`1%–100%`), ikon loading berputar, dan teks tahapan `LOADING: ...`, serta pengaman input agar menu di belakang tidak terpicu saat loading berjalan.
- **Fast Boot + Animasi Loading Palelo & T-Rex**: Lazy-cache sprite berat (`128x128` Bosses & bioma lain) + optimasi bundle (`~840 KB`) + animasi boot instan langsung di `index.html` (Palelo joget bareng & `BONK!` T-Rex).
- **Informasi Solo Dev**: Pembaruan layar Tentang Game ke **Solo Dev : Fran Setiawan** (`japri@frans.web.id`, `https://frans.web.id`).
- **Auto-Update Wajib (Mandatory Lockout & Hardened Installer)**: Jika versi lebih baru tersedia, game langsung mengunci akses bermain ke layar Prasasti Batu **`⚠ UPDATE WAJIB DIPERLUKAN`**, mengunduh otomatis segera setelah game dibuka, memverifikasi ukuran penuh file `.exe`, mengganti binary secara aman (`Move-Item` + `Copy-Item` fallback), serta otomatis install & restart (dengan fallback `[R]` ulang & `[B]` buka halaman rilis).

## v2.0.0 (2026-12-15)

### Desktop Runtime, Auto-Update & UI Sederhana
- Migrasi penuh dari Electron ke **Tauri v2 (Rust Native)** — ukuran ~3.03 MB (`Setup`) dan ~5.77 MB (`Portable`).
- **Auto-Update & Silent Background Install** di Rust (`updater.rs`): cek rilis GitHub otomatis di latar belakang, download progresif ke cache lokal, dan instalasi senyap otomatis (`/S` untuk Setup atau atomic swap untuk Portable) via `[U]` / Pengaturan / saat keluar game.
- **Penyederhanaan Menu & UI Prasasti Batu**: Hapus panel kontrol bawah dari `index.html`, tata ulang seluruh dialog/modal (Profil, Pause, Pilih Stage, Pengaturan, Papan Skor, Kuil Relik, Gacha, Stage Clear, Game Over, dan Toast) menggunakan bingkai **Prasasti Batu Purba** anti-overflow, tambahkan animasi **Title Screen 2-Babak** (Palelo mengejar T-Rex & terbang memakai Gantole dikejar Pterodactyl), perbarui credit *About Game* ke **Solo Dev : Frans**, serta ringkas HUD dalam game.
- Penandatanganan skor leaderboard anti-cheat HMAC-SHA256 langsung di binary Rust native.
- Atomic file save persistence dengan integritas SHA-256 + sinkronisasi `localStorage`.
- Deterministic **60Hz Fixed Timestep Physics** (`1/60s` accumulator) dan efek *Hit-Stop* saat tumbukan/parry.
- Dukungan penuh **Web Gamepad API** (Xbox / PlayStation / Switch Controller).

### Visual & Hi-Res Pixel Art Overhaul
- Upgrade seluruh sprite T-Rex/Raptor ke **`112x88`** + animasi *idle breathing* & archetype overlays (`Armored`, `Sprinter`, `Spitter`).
- Upgrade seluruh **6 World Boss** (`Alpha T-Rex`, `Scorpion King`, `Spore Toad`, `Frost Mammoth`, `Magma Golem`, `Celestial Ptero`) ke buffer **`128x128`** hi-res dengan outline `1px` dan mode *Enrage*.
- Upgrade **Burung Gua / Pterodactyl (`84x56`, 4 frame kepakan)** dan **Stone Armadillo (`64x64`, 4 frame rotasi)**.
- Upgrade **Totem Sakral Dayak (`64x96` & `64x112`)** dan **Api Obor Pixel (`48x48`, 4 frame)**, serta 3 variasi batu masonry + rumput dinamis di semua bioma.
- Optimasi latar parallax ke progressive `960x540` mozjpeg.

### Gameplay, Leveling & Enemy AI
- Generator level modular (*seeded chunk generator*) di 6 bioma dengan gimmick nyata (`ICE_SLIP`, stalaktit jatuh, pasir hisap, geyser lahar/spora, updraft angin, dinding retak berharta karun, dan checkpoint).
- **7 Archetype AI Musuh** (`PATROL`, `SPRINTER`, `FLYER`, `SPITTER`, `ARMORED`, `AMBUSHER`, `ROLLER`) dengan mekanik **Club Parry** & **Shell Bowling**.
- **Kuil Upgrade Relik Purba** menggunakan Fosil Emas untuk membuka Gada Lv1–3, Vitality HP, Molotov, Double Jump, dan Ground Pound.
