# EVELYN

**EVELYN** — aplikasi musik & anime (sub Indo) dengan desain hitam-putih liquid glass, chat global, stiker, dan Discord Rich Presence.

Repo ini **hanya berisi installer/aplikasi jadi** — source code tidak dipublikasikan. Semua versi ada di [**Releases**](https://github.com/ransukangantuk/EVELYN/releases/latest).

## Download

| File | Untuk | Keterangan |
|---|---|---|
| `Evelyn_Setup.exe` | 💻 Laptop/PC Windows 10/11 (64-bit) | Installer — klik 2x, next-next, selesai. Ada shortcut desktop + uninstaller. |
| `app-arm64-v8a-release.apk` | 📱 HP Android (2017 ke atas) | **Pilih ini untuk kebanyakan HP** — Snapdragon/Dimensity/MediaTek modern. |
| `app-armeabi-v7a-release.apk` | 📱 HP Android lama (sekitar 2013–2017) | Hanya kalau yang arm64 gagal install ("App tidak kompatibel"). |
| `app-x86_64-release.apk` | 💻 Emulator / Windows Subsystem for Android | Untuk HP asli umumnya tidak perlu. |

> Bingung pilih APK? Ambil **arm64-v8a** dulu — 9 dari 10 HP sekarang ini.

## Instalasi Android

1. Download `app-arm64-v8a-release.apk`.
2. Buka file → kalau muncul "izinkan install dari sumber tidak dikenal", izinkan.
3. Install → login → selesai.

## Login Android ↔ Windows (QR)

Buka EVELYN di HP → **Pengaturan → Scan QR Login** → scan QR yang tampil di EVELYN Windows → konfirmasi di HP. QR berlaku 120 detik dan sekali pakai.

## Discord Rich Presence (Windows)

1. Buka [discord.com/developers/applications](https://discord.com/developers/applications) → **New Application** → beri nama → salin **Application ID** (angka panjang).
2. Di EVELYN Windows: **Pengaturan → Discord Rich Presence** → tempel Application ID.
3. Pastikan aplikasi **Discord desktop** berjalan dan di Discord aktifkan *Display current activity as status message*.
4. Mainkan musik → status *Listening to* muncul di profil Discord-mu. Tonton anime → *Watching*.

## Fitur

- 🎵 Musik streaming (playlist, antrian, shuffle, like, riwayat)
- 📺 Anime & manga Jepang sub Indo (library, cari, bookmark episode)
- 💬 Chat global + stiker + reply berwarna
- 🖥️ Windows: sidebar desktop, player bar ala Spotify, F11 fullscreen
- 🤝 Login lintas perangkat via QR

## Catatan

- Aplikasi membutuhkan server backend EVELYN yang berjalan (sudah termasuk).
- EVELYN dan developer-nya **tidak meng-host file video/audio apa pun**; semua konten berasal dari sumber pihak ketiga yang dapat diakses publik.
