# Reaksi TikTok — Efek Kamera Real-Time

Aplikasi desktop berbasis Python untuk memunculkan efek visual interaktif secara real-time di kamera menggunakan **gestur tangan** atau tombol keyboard. Dilengkapi *person segmentation* agar efek tertentu (seperti laser dan kembang api) bisa tampil di **belakang tubuh**, sementara efek lainnya muncul di depan.

Dibangun dengan **OpenCV**, **MediaPipe**, dan **NumPy**.

---

## Fitur Utama

- **Deteksi Gestur Otomatis (hingga 2 orang):** Memicu 8 efek reaksi tanpa menyentuh keyboard.
- **Layering Depan & Belakang Tubuh:** Memisahkan subjek dari latar belakang secara real-time.
- **Pemilihan Kamera Cerdas:** Otomatis memprioritaskan **USB Camera** jika tersedia, lalu fallback ke kamera non-OBS lainnya.
- **Perekaman Video Bersih:** Rekam hasil efek langsung ke `.mp4` di folder `recordings/` tanpa teks HUD.
- **Performa Multi-Thread:** Pengambilan frame kamera, segmentasi, deteksi tangan, dan rendering berjalan di thread terpisah.

---

## Persyaratan Sistem

- **OS:** Windows 10 / 11
- **Python:** 3.10 – 3.12 *(MediaPipe belum mendukung Python 3.14)*
- **Kamera:** Webcam USB, webcam bawaan laptop, atau kamera HP (mis. Iriun / DroidCam)
- **Internet:** Diperlukan saat instalasi paket dan unduhan model MediaPipe pertama kali ke folder `models/`

---

## Instalasi & Menjalankan

Jalankan perintah berikut di PowerShell:

```powershell
# 1. Clone repositori dan masuk ke folder project
git clone https://github.com/aliffikri21/reaksi-tiktok.git
cd reaksi-tiktok

# 2. Buat virtual environment & install dependencies
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 3. Jalankan aplikasi
.\.venv\Scripts\python.exe main.py
```

> **Catatan:** Pastikan kamera tidak sedang digunakan oleh aplikasi lain (Zoom, OBS, browser, atau instance aplikasi lain).

---

## Daftar Efek, Gestur & Tombol

Tahan gestur di depan kamera hingga bar progres di bagian bawah penuh, atau tekan tombol angka `1`–`8` saat jendela **Reactions** aktif.

| Tombol | Efek | Gestur Pemicu | Tahan | Posisi Layer |
| :---: | :--- | :--- | :---: | :--- |
| `1` | **Stormy Rain** | 👎👎 Dua jempol ke bawah | 0,5 dtk | Depan badan |
| `2` | **Love / Hearts** | 🫶 Hati dua tangan (telunjuk & jempol bertemu) | 0,5 dtk | Depan (dekat tangan) |
| `3` | **Laser Light Show** | 🤘🤘 Dua tangan rock | 0,5 dtk | Belakang badan |
| `4` | **Fireworks** | 👍👍 Dua jempol ke atas | 0,5 dtk | Belakang badan |
| `5` | **Balloons** | ✌️ Satu tangan peace | 0,75 dtk | Depan badan |
| `6` | **Confetti** | ✌️✌️ Dua tangan peace | 0,5 dtk | Depan badan |
| `7` | **Like** | 👍 Satu jempol ke atas | 0,75 dtk | Depan (dekat tangan) |
| `8` | **Dislike** | 👎 Satu jempol ke bawah | 0,75 dtk | Depan (dekat tangan) |

- Gestur satu tangan memiliki waktu tahan sedikit lebih lama (`0,75 dtk`) agar tidak salah terpicu saat Anda sedang bersiap melakukan gestur dua tangan.
- Setiap efek memiliki *cooldown* `2,5 dtk` (dapat disesuaikan di `trigger.py`).

### Kontrol Tambahan

- `d` — Tampilkan/sembunyikan info debug (FPS, efek aktif, thumbnail mask, kerangka tangan)
- `s` — Aktifkan/matikan segmentasi tubuh
- `r` — Mulai/berhenti merekam video ke `recordings/*.mp4`
- `q` / `ESC` — Keluar dari aplikasi

---

## Opsi CLI

Secara default, `--camera` bernilai `auto` yang memprioritaskan kamera dengan nama mengandung `usb` terlebih dahulu, lalu kamera non-OBS lainnya. Anda bisa menyesuaikan perilaku aplikasi lewat argumen berikut:

```powershell
.\.venv\Scripts\python.exe main.py --camera 2 --mjpg
```

- `--camera <nilai>` : Pilih kamera berdasarkan indeks (mis. `2`) atau potongan nama (mis. `usb`, `iriun`). Default: `auto`
- `--mjpg` : Gunakan format MJPG untuk webcam USB agar lebih responsif *(jangan gunakan pada kamera virtual seperti Iriun/OBS)*
- `--width <px>` / `--height <px>` : Atur resolusi kamera (default: `1280` × `720`)
- `--fps <angka>` : Target frame rate render (default: `30.0`)
- `--people <1|2>` : Jumlah orang yang dilacak gesturnya (default: `2`, pilih `1` agar lebih ringan)
- `--no-mirror` : Nonaktifkan efek cermin horizontal
- `--no-seg` : Mulai aplikasi tanpa segmentasi tubuh
- `--no-gestures` : Nonaktifkan pelacakan tangan (hanya pakai keyboard)

---

## Preview Efek Tanpa Webcam

Untuk menguji atau memodifikasi tampilan efek tanpa menyalakan kamera:

```powershell
.\.venv\Scripts\python.exe tools\preview.py
```

Skrip ini menghasilkan gambar grid 2×2 di folder `preview_out/` serta laporan waktu render di terminal. Anda juga bisa memfilter efek tertentu, misalnya `--only lasers --times 0.3,1,2,3`.

---

## Struktur Project

```text
reaksi-tiktok/
├── main.py            # Entry point, loop kamera, thread manajemen, HUD, & perekaman
├── gestures.py        # Pelacakan tangan MediaPipe & klasifikasi pose
├── trigger.py         # Logika tahan gestur (hold-to-trigger) & cooldown
├── segmentation.py    # Segmentasi tubuh + smoothing antar-frame
├── compositor.py      # Penggabungan layer background, subjek, & efek
├── models.py          # Pengunduh otomatis model MediaPipe
├── effects/           # Kumpulan modul efek visual & sistem sprite/partikel
└── tools/preview.py   # Tool render offline & benchmark efek
```

---

## Pemecahan Masalah

- **`py -3.12` tidak ditemukan:** Pastikan Python 3.10–3.12 sudah terpasang dan ditambahkan ke PATH, lalu buka ulang PowerShell.
- **`Cannot open camera` / layar hitam:** Kamera sedang dipakai program lain atau salah memilih indeks kamera. Cek daftar `[camera]` yang tercetak di terminal lalu jalankan ulang dengan `--camera <indeks>`.
- **Efek menutupi tubuh (tidak di belakang):** Fitur segmentasi sedang nonaktif. Tekan `s` untuk mengaktifkannya kembali.
- **Warna rusak / frame berulang di kamera virtual:** Hapus flag `--mjpg` jika memakai Iriun, DroidCam, atau OBS.
- **Error `cv2` saat import:** Hindari menginstal `opencv-python` bersamaan dengan `opencv-contrib-python`. Hapus `.venv` dan install ulang menggunakan `requirements.txt`.
