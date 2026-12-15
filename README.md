# Palelo ! Stone Age Adventure — Official Releases

<p align="center">
  <img src="assets/hero_promo_1920x1080.jpg" alt="Palelo ! Stone Age Adventure Banner" width="760" />
</p>

**Palelo ! Stone Age Adventure** adalah game *retro arcade platformer* bertema Zaman Batu Nusantara (**Solo Dev: Frans**). Repository ini khusus menyediakan **versi compiled siap pakai** (Portable & Installer Windows x64) tanpa source code.

---

## Download (v2.0.1 — Windows 64-bit)

| Paket | Deskripsi | Ukuran | Download |
|---|---|---:|---|
| **Portable (`x64`)** | Langsung jalan tanpa instalasi (`Palelo ! Stone Age Adventure 2.0.1 Portable.exe`) | ~5.78 MB | [Download Portable](https://github.com/vibrainstudioofficial/palelo-releases/releases/download/v2.0.1/Palelo.Stone.Age.Adventure.2.0.1.Portable.exe) |
| **Setup Installer (`x64`)** | Installer NSIS resmi (Bahasa Indonesia & English) (`Palelo ! Stone Age Adventure Setup 2.0.1.exe`) | ~3.03 MB | [Download Setup](https://github.com/vibrainstudioofficial/palelo-releases/releases/download/v2.0.1/Palelo.Stone.Age.Adventure.Setup.2.0.1.exe) |

Atau buka halaman **[GitHub Releases v2.0.1](https://github.com/vibrainstudioofficial/palelo-releases/releases/tag/v2.0.1)**, atau clone repo ini untuk mendapatkan kedua file `.exe` langsung dari folder root.

---

## Fitur Utama v2.0.0

- **Native Desktop Runtime (Tauri v2 / Rust)**: Ringan (~5.77 MB portable, ~3.03 MB installer) dengan OS WebView2 bawaan Windows, save persistence atomik ber-checksum SHA-256, dan anti-cheat native HMAC-SHA256.
- **Auto-Update & Background Install**: Mengecek rilis terbaru otomatis dari GitHub Releases, mengunduh pembaruan di latar belakang, dan meng-install senyap (`/S` untuk Setup atau hot-swap untuk Portable) saat restart/keluar.
- **UI Prasasti Batu & Title Diorama**: Seluruh kotak dialog & menu memakai bingkai prasasti batu purba bebas terpotong, dengan animasi *Title Screen* Palelo mengejar T-Rex dan terbang memakai Gantole dikejar Pterodactyl.
- **Hi-Res Pixel Art Overhaul**:
  - **T-Rex / Raptor (`112x88`)** lengkap dengan animasi idle breathing & 6 variasi warna bioma.
  - **6 World Boss (`128x128`)** — Alpha T-Rex, Scorpion King, Spore Toad, Frost Mammoth, Magma Golem, dan Celestial Ptero — lengkap dengan 2 fase & *Enrage Mode*.
  - **Burung Gua / Pterodactyl (`84x56`, 4 frame)**, **Stone Armadillo (`64x64`)**, serta **Totem Sakral Nusantara & Api Obor Pixel**.
  - **3 Variasi Batu Masonry & Turf Dinamis** tiap bioma dengan pencahayaan bevel konsisten.
- **50+ Stage Unik & 6 Bioma**: Seeded modular generator dengan gimmick nyata di tiap bioma (es licin, stalaktit jatuh, pasir hisap, geyser lahar/spora, angin updraft, platform bergerak, dinding rahasia, dan totem checkpoint).
- **7 Archetype Musuh & Combat Modern**: Club Parry (pantulkan proyektil `1.85x`), Stunned Shell Bowling, Hit-Stop, serta **Kuil Upgrade Relik Purba** (Gada Lv1–3, Vitality HP, Molotov, Double Jump & Ground Pound).
- **Keyboard & Gamepad Support**: Mendukung Keyboard serta Controller standar (Xbox / DualSense / Switch) melalui Web Gamepad API.

---

## Kontrol Permainan

| Aksi | Keyboard | Gamepad |
|---|---|---|
| Bergerak | `Arrow Left/Right` atau `A / D` | D-Pad / Left Stick |
| Lompat / Double Jump | `Space` / `W` / `Arrow Up` | `A` / `Cross` |
| Pukul Gada / Parry | `Z` / `J` / `Enter` | `X` / `Square` |
| Lempar Molotov | `X` / `K` | `B` / `RB` / `RT` |
| Ground Pound | `Down` / `S` saat di udara | `Down` saat di udara |
| Pause / Restart | `Esc` / `P` / `R` | `Start` / `Select` |

---

## Kebutuhan Sistem

- **OS**: Windows 10 / Windows 11 (64-bit) dengan Microsoft Edge WebView2 Runtime (sudah terpasang secara default di Windows 10/11).
- **RAM**: Minimal 2 GB.
- **Storage**: ±15 MB ruang kosong.

---

## Dukungan & Kontak

- **Pengembang**: Solo Dev — Fran Setiawan
- **Email Support**: `japri@frans.web.id`
- **Website**: https://frans.web.id
- **Detail Perubahan**: Lihat [CHANGELOG.md](CHANGELOG.md)
