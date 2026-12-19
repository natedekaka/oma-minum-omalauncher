# Oma Minum (Omalauncher)

Port/adaptasi **Oma Minum** untuk **Omalauncher** (widget `.owl`), terinspirasi dari repo asli [`natedekaka/oma-minum`](https://github.com/natedekaka/oma-minum) yang ditujukan untuk Omarchy bar (Quickshell).

## Isi repo
- `oma-minum.owl` — widget Omalauncher (home tile + layar detail)
- `preview.png` — preview widget

## Fitur
- Hitung mundur pengingat minum air (berbasis waktu nyata/absolute end time, jadi jeda/sleep tetap diperhitungkan)
- Tombol catat "Sudah minum" (tambah gelas harian + reset timer)
- Tunda 5 menit / mulai-reset timer
- Target gelas harian + progress/status di layar detail
- Counter harian reset otomatis saat ganti hari
- State lokal persisten (`persist`) untuk interval, target, timer, dan jumlah gelas
- Notifikasi saat jatuh tempo / target tercapai
- Notifikasi suara (opsional, lokal): pakai `espeak-ng` jika tersedia

## Instalasi (Omalauncher)
1. Salin `oma-minum.owl` ke `~/.config/omalauncher/widgets/oma-minum.owl`
2. (Opsional, untuk suara) install TTS lokal:
   ```bash
   pacman -S --needed espeak-ng
   ```
3. Jalankan cek:
   ```bash
   owl-check ~/.config/omalauncher/widgets/oma-minum.owl
   ```
4. Tambahkan tile ke `~/.config/omalauncher/home/layout.toml` (contoh):
   ```toml
   { widget = "oma-minum.owl", x = 0, y = 6, w = 6, h = 3 },
   ```

## Cara pakai
- Tap tile **Oma Minum** di Home untuk buka layar detail
- Tekan **Mulai / reset timer**
- Tekan **Sudah minum** untuk mencatat 1 gelas
- Tekan **Tunda 5 menit** untuk menunda
- Toggle **Suara: ON/OFF** di layar detail

## Catatan
- Ini versi Omalauncher (`.owl`), bukan plugin Quickshell/Omarchy bar.
- Repo asli (Omarchy): https://github.com/natedekaka/oma-minum

## Lisensi
MIT (lihat `LICENSE`).
