# Indoku Client (ReSA-MP)

Plugin resmi untuk pemain **Indoku Roleplay** khusus **ReSA Multiplayer** (PC & Mobile).

> Pastikan launcher **ReSA-MP** sudah terpasang terlebih dahulu: https://resa-mp.com/download

---

## Download

Unduh paket sesuai perangkat di halaman **[Releases](https://github.com/RaihanPrnwd/indoku-client/releases/latest)**:

| Platform | Paket | Status |
|---|---|---|
| **ReSA-MP PC (Windows x64)** | `Indoku-ReSA-PC-v1.1.0.zip` | Siap dipakai |
| **ReSA-MP Android (arm64)** | `Indoku-ReSA-Android-v1.1.0.zip` | Siap dipakai (tanpa root) |
| **ReSA-MP iOS** | — | Terbatas kebijakan code-signing iOS (native library belum bisa di-load tanpa signing Apple) |

---

## Cara Pasang

### ReSA-MP Android (Tanpa Root)
1. Tutup game ReSA sepenuhnya.
2. Buka `Android/data/com.alyn.resamp/files/mods/AL Loader/` (atau lewat menu **Files -> Mod -> AL Loader** di aplikasi ReSA).
3. Salin:
   - `IndokuReSA.so` -> ke folder `lib/`
   - `Indoku.luac` -> ke folder `scripts/`
   *(Hapus `Indoku.lua` versi lama di `scripts/` jika ada.)*
4. Jalankan ReSA dan masuk ke server Indoku Roleplay.

### ReSA-MP PC (Windows)
1. Tutup game ReSA sepenuhnya.
2. Buka folder `mods/AL Loader/` di direktori GTA San Andreas yang dipakai ReSA.
3. Salin:
   - `IndokuReSA.dll` -> ke folder `lib/`
   - `Indoku.luac` -> ke folder `scripts/`
   *(Hapus `Indoku.lua` versi lama di `scripts/` jika ada.)*
4. Jalankan ReSA dan masuk ke server Indoku Roleplay.
