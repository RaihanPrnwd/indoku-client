# Indoku Roleplay — Official Client Packs & Plugin (v1.0.0)

Paket resmi **Indoku Roleplay** (`139.190.96.82:7777`) untuk **PC (SA-MP 0.3.DL)** dan **Mobile (ReSA-MP & James/AML)**.

## Download (`Releases -> v1.0.0`)

| Platform | File | Keterangan |
|---|---|---|
| **PC (Full GTA)** | `Indoku-PC-GTA-Full-v1.0.0.7z.001` (+ part berikutnya) | GTA SA lengkap + SA-MP 0.3.DL + CEF + SampVoice + ASI Loader + Plugin `Indoku.asi` v1.0.0 + `Play_Indoku_RP.bat` |
| **PC (Tanpa GTA)** | `Indoku-PC-SAMP-03DL-Pack-v1.0.0.zip` | SA-MP 0.3.DL + CEF + SampVoice + ASI Loader + Plugin `Indoku.asi` v1.0.0 (ekstrak ke GTA SA bersih 1.0 US) |
| **Mobile (ReSA-MP)** | `Indoku-Mobile-ReSA-v1.0.0.zip` | `IndokuReSA.so` (arm64-v8a) + `Indoku.luac` v1.0.0 |
| **Mobile (James / AML)** | `Indoku-Mobile-James-v1.0.0.zip` | `libIndoku.so` (armeabi-v7a) + `Indoku.ini` v1.0.0 |

## Fitur Utama Plugin Indoku v1.0.0
- **Sinkronisasi Otomatis Seperti 0.3.DL:** Deteksi otomatis mod kendaraan yang **ditambahkan**, **berubah (cek CRC32 + ukuran)**, maupun **dihapus dari server** (auto-delete cache lama secara aman tanpa menyentuh file 0.3.DL native `0x...`).
- **Anti-Stutter & Hemat RAM:** Background download prioritas rendah + retry 3x, pacing maksimal 1 build varian per cooldown & 1 rebuild kendaraan per tick, fast-exit O(1) di hook render.
- **Keamanan:** Verifikasi handshake SHA-256 challenge-response dan pembatasan host resmi Indoku Roleplay.

## Cara Pasang Singkat

### PC — Full GTA
1. Download semua file `.7z.001`, `.7z.002`, dst. ke satu folder.
2. Klik kanan `.7z.001` -> **Extract Here** (7-Zip / WinRAR).
3. Jalankan `Play_Indoku_RP.bat`.

### PC — Tanpa GTA (Sudah Punya GTA SA 1.0 US)
1. Ekstrak `Indoku-PC-SAMP-03DL-Pack-v1.0.0.zip` langsung ke folder GTA San Andreas (replace jika diminta).
2. Jalankan `Play_Indoku_RP.bat` (atau `samp.exe` -> `139.190.96.82:7777`).

### Mobile — ReSA-MP
1. Tutup ReSA-MP, buka `Android/data/com.alyn.resamp/files/mods/AL Loader/` (atau lewat menu Files -> Mod -> AL Loader).
2. Salin `IndokuReSA.so` ke `lib/` dan `Indoku.luac` ke `scripts/`.

### Mobile — James / AML
1. Pastikan AndroidModLoader (AML) terpasang.
2. Salin `libIndoku.so` ke `mods/` dan `Indoku.ini` ke `configs/`.
