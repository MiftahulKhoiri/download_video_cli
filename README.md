# YouTube/X Video & Audio Downloader

Script Python3 untuk mengunduh video dan audio dari **YouTube** dan **X (Twitter)** — juga situs lain yang didukung `yt-dlp` (TikTok, Instagram, Facebook, dll, tinggal masukkan URL-nya). Mendukung download satu item maupun banyak sekaligus (termasuk playlist), berbagai format audio, potong durasi, folder penyimpanan bisa dikustomisasi, riwayat otomatis anti-duplikat, verifikasi hasil download, mode interaktif maupun CLI non-interaktif, dan pengaturan yang bisa disimpan.

## ✨ Fitur isi 

**Download**
- Video dari YouTube, X (Twitter), dan situs lain yang didukung `yt-dlp`
- Audio dalam **5 format**: MP3, M4A, OPUS, FLAC, WAV — kualitas bisa dipilih (128/192/256/320 kbps untuk format lossy)
- **Playlist otomatis di-expand** jadi daftar video/audio individual. URL video yang nyempil di playlist (`watch?v=..&list=..`) ditanyakan dulu di menu (unduh semua, atau videonya saja); di mode CLI pakai `--no-playlist`
- **Potong ke rentang waktu tertentu** (mis. cuma ambil menit 1:30–2:45), tanpa unduh video penuh — hasil potongan dicatat & disimpan terpisah dari video penuh/potongan lain (rentang waktu ikut jadi bagian nama file & penanda riwayat), jadi nggak saling dianggap duplikat atau saling menimpa
- Pilih resolusi video sebelum mengunduh (atau otomatis kualitas terbaik / default tersimpan)
- Mode 1 item, banyak (batch, bisa ketik manual atau **import dari file `.txt`**), atau **download paralel**
- **Retry otomatis** kalau gagal — berlaku baik pas ambil info/metadata video maupun pas proses download filenya
- **Subtitle/caption** opsional (manual + auto-generated), bisa multi-bahasa
- **Embed thumbnail + metadata** (judul dll) otomatis ke file audio
- Batas kecepatan download (rate limit) opsional (contoh `2M`, `500K`, `2MB/s`) — di mode paralel, batasnya dibagi rata ke tiap download, jadi totalnya tetap sesuai pengaturan
- Format video diprioritaskan **h264 (video) + m4a (audio)** kalau beberapa format setara kualitasnya tersedia — galeri/pemutar video Android sering nggak bisa memutar VP9/AV1/Opus. Cuma preferensi, bukan paksaan: kalau situsnya cuma punya VP9/AV1, itu yang tetap dipakai

**Keandalan**
- **Verifikasi file hasil download** — deteksi file 0 byte / rusak (pakai `ffprobe` kalau tersedia) sebelum disimpan ke riwayat, jadi file yang gagal nggak dianggap sukses
- **Penyimpanan riwayat & pengaturan tahan crash** — `download.json` dan `config.json` ditulis secara atomic (lewat file sementara + rename), jadi nggak bakal kepotong/rusak walau proses mati mendadak di tengah penulisan (mati listrik, force-close, dll). Kalau file-nya ternyata sudah rusak, disimpan dulu sebagai `*.corrupt-<waktu>` sebelum dibuat ulang — riwayat lama nggak hilang begitu saja
- **Cek ruang disk kosong** sebelum mulai download banyak/paralel — batal otomatis kalau kritis, warning kalau menipis (nggak pernah nge-block nunggu input, aman buat cron)
- **Lock file** — cegah dua proses (mode menu & mode CLI, atau dua CLI/cron sekaligus) jalan bersamaan dan rebutan tulis `download.json`. Dikunci lewat sistem operasi (`flock`), jadi otomatis lepas walau proses crash/di-kill — nggak ada lock "nyangkut"
- **Wake-lock Termux yang akurat di mode paralel** — HP nggak bakal ketiduran duluan di tengah proses walau ada beberapa download paralel yang selesai di waktu berbeda-beda (lock baru dilepas setelah SEMUA proses dalam batch selesai)
- Ctrl+C ditangani rapi — file `.part`/`.ytdl` dan stream perantara (mis. `Judul.f137.mp4` yang belum sempat digabung) milik download yang dibatalkan otomatis dibersihkan (file lain di folder tujuan nggak disentuh). Di mode paralel, antrean langsung dihentikan dan download yang lagi jalan ikut berhenti. Di mode menu, Ctrl+C/error pas download cuma membatalkan download itu dan kembali ke menu
- **Deteksi duplikat sadar file hilang** — kalau file hasil download sebelumnya dihapus manual/dipindah, entrinya nggak dianggap "sudah ada" lagi, jadi boleh diunduh ulang (entri riwayat lama otomatis diperbarui di tempat, bukan nambah duplikat baru)

**Organisasi & riwayat**
- **Folder penyimpanan hasil download bisa dikustomisasi** — atur lewat menu Pengaturan atau flag `--output-dir`, kosongkan buat pakai folder default `download/`. Kalau folder yang diisi ternyata bermasalah (path salah, storage belum ke-mount, izin ditolak), otomatis fallback ke folder default + kasih peringatan, jadi download nggak gagal total gara-gara satu pengaturan yang keliru
- Riwayat tersimpan di `download/download.json` (selalu di folder internal app, terpisah dari folder penyimpanan hasil di atas), deteksi duplikat pakai **ID video** (bukan cuma judul)
- Dashboard: **total jumlah & ukuran file**, **cari/filter riwayat** by judul, **urutkan** (terbaru/terlama/ukuran/judul), **hapus satu entri atau semua riwayat** (opsional sekalian hapus filenya)
- **Auto-organize folder hasil download**: rata (default), per channel, atau per tanggal upload — dibuat sebagai subfolder di dalam folder penyimpanan yang aktif
- Log aktivitas & error otomatis ke `download/app.log` — berguna kalau dijalanin unattended/cron
- Menu **Tentang** — lihat versi aplikasi, yt-dlp, ffmpeg, dan Python yang lagi kepakai

**Tampilan (TUI)**
- **Mode menu 100% TUI (curses)** — dari animasi pembuka, layar sambutan (logo + cek update yt-dlp), semua menu, sampai proses download: nggak ada lagi bagian yang keluar ke teks biasa atau nunggu "Tekan Enter" di terminal mentah
- **Layar progress download** — tiap item punya baris sendiri: judul, bar %, ukuran, kecepatan, dan sisa waktu. Di **mode paralel semua download yang lagi jalan kelihatan bergerak bersamaan**, plus progres total (berhasil/dilewati/gagal). Pesan peringatan & error (lengkap dengan petunjuk 💡) masuk ke panel **Pesan** di bawah, yang bisa digulir (↑↓) setelah selesai
- **Batalkan dengan aman** — `Esc` 2x atau `Ctrl+C` di layar progress: antrean dihentikan, download yang lagi jalan berhenti, file sementara (termasuk stream video/audio setengah jadi yang belum digabung) dibersihkan, lalu kembali ke menu
- Cek URL/playlist, ambil info video, dan update yt-dlp tampil di kotak dengan spinner; URL yang gagal dirangkum dalam satu kotak pesan
- Warna aksen (hijau = berhasil, merah = gagal, dll) otomatis menyesuaikan tema warna pilihanmu biar selalu kebaca
- Mode CLI (`--url`) **tetap teks biasa** seperti sebelumnya, biar output-nya aman dialihkan ke file/log dari cron atau script
- Tahan **resize terminal** di tengah jalan (mis. keyboard Termux muncul/hilang, nyusutin tinggi layar) — layout dihitung ulang tiap frame, nggak nyangkut pakai ukuran lama yang udah nggak muat
- Perataan & pemotongan teks di menu **sadar lebar tampilan** — judul video berisi emoji atau karakter CJK (Cina/Jepang/Korea) nggak bikin kolom menu geser/berantakan
- Judul panjang dipotong di **tengah** (bukan ujung kanan), jadi tag penting di akhir teks (mis. `[720p]`) tetap kelihatan, bukan ikut kepotong
- Kotak input teks menerima **karakter Unicode apa saja** (huruf beraksen, dll), bukan cuma huruf/angka ASCII

**Kenyamanan & Termux**
- **Splash screen pembuka bisa dimatikan** — lewat Pengaturan > 16 atau flag `--no-intro`, biar aplikasi start ~8 detik lebih cepat
- **Cek & update yt-dlp** — notice otomatis pas start kalau ketinggalan versi + tombol update di menu Pengaturan (yt-dlp yang outdated adalah penyebab paling umum error 403). Hasil cek di-cache 24 jam (nggak nge-hit PyPI tiap kali start) — otomatis basi begitu yt-dlp diupdate; cek manual lewat menu selalu langsung ke PyPI
- Notifikasi Android via Termux:API setelah download selesai
- Opsi **salin otomatis ke `~/storage/downloads`** biar file muncul di Galeri/File Manager Android (independen dari folder penyimpanan kustom — bisa dipakai bareng)
- Tema warna menu bisa disesuaikan (latar & tulisan, 8 pilihan warna terminal standar)
- **Mode CLI non-interaktif** (`--url ...` / `--url-file ...`) buat dipanggil dari script/automation
- Dukungan file cookies buat konten yang butuh login
- **Pesan error yang jelas** — error yt-dlp yang membingungkan (mis. `No video could be found in this tweet`) diberi baris `💡` berisi penyebab & cara mengatasinya, dan error permanen (butuh login, video dihapus, URL salah) nggak di-retry percuma
- Folder `download/` dibuat otomatis jika belum ada

## 📁 Struktur Proyek

```
project/
├── main.py                    # Menu utama + mode CLI non-interaktif
├── requirements.txt
├── README.md
├── config.json                 # Dibuat otomatis saat pengaturan pertama kali diubah
├── .gitignore                   # download/, config.json, cookies.txt, dll -- nggak ikut ke-commit
├── tests/                       # Uji unit ringan (tanpa jaringan/yt-dlp beneran) -- lihat bagian Testing
├── src/
│   ├── __init__.py
│   ├── tui.py                # Widget menu/input ala raspi-config (curses), tema & warna aksen
│   ├── tui_progress.py       # Layar progress download TUI (single & paralel) + kotak spinner proses singkat
│   ├── tui_startup.py        # Animasi pembuka & layar sambutan (logo, cek update yt-dlp) versi TUI
│   ├── reporter.py           # Lapisan pelapor: mesin download kirim "kejadian", ditampilkan sebagai teks (CLI) atau TUI (menu)
│   ├── dashboard.py          # Tampilan dashboard/riwayat, total ukuran, cari/filter/urutkan, hapus entri
│   ├── download_menu.py      # Alur menu interaktif buat download (pilih resolusi/format/potong durasi, dll)
│   ├── download_core.py      # Mesin download inti: single/batch/paralel/retry/potong durasi/verifikasi
│   ├── media_info.py         # Ambil info video & expand playlist (dengan retry)
│   ├── manager.py            # Kelola download.json (riwayat) + folder tujuan hasil download
│   ├── config.py             # Baca/simpan pengaturan (config.json) + menu Pengaturan
│   ├── loading.py            # Progress bar & spinner versi teks (mode CLI), print thread-safe, format ukuran file
│   ├── updater.py            # Cek & update yt-dlp
│   ├── logger.py             # Logger ke download/app.log
│   ├── lock.py               # Cegah proses ganda jalan bersamaan
│   ├── notify.py             # Notifikasi Android + wake-lock via Termux:API
│   ├── logo.py                 # ASCII logo & animasi intro
│   ├── errors.py             # Terjemahkan error yt-dlp jadi pesan + petunjuk yang jelas
│   ├── paths.py              # Lokasi file internal, dihitung dari folder proyek
│   └── utils.py              # Fungsi kecil bersama (parse rate limit, buang kode ANSI, backup file rusak)
└── download/                    # Folder INTERNAL app, dibuat otomatis
    ├── download.json            # Riwayat download
    ├── app.log                  # Log aktivitas & error
    ├── .lock                    # File lock (dikunci selagi aplikasi jalan)
    ├── update_cache.json         # Cache hasil cek versi yt-dlp (24 jam)
    └── <hasil download>         # Video/audio hasil unduhan -- ADA DI SINI cuma kalau
                                  # "Folder Penyimpanan" di Pengaturan dikosongkan (default)
```

> Kalau **Folder Penyimpanan** (Pengaturan > 10) diisi path lain, video/audio hasil download akan ada di folder itu — sementara `download.json`, `app.log`, dan `.lock` tetap selalu di `download/`.

## 🔧 Persyaratan

- Python 3.9 atau lebih baru (batas minimumnya mengikuti versi yt-dlp yang terpasang — cek dokumentasi yt-dlp terbaru kalau ragu)
- Linux, macOS, atau Termux (Android). Windows: pakai WSL — modul `curses` tidak tersedia di Windows biasa
- Paket Python `mutagen` (ikut terpasang lewat `requirements.txt`) — dipakai yt-dlp buat embed thumbnail ke file OPUS/FLAC
- [ffmpeg](https://ffmpeg.org/) (untuk menggabungkan video+audio, convert format audio, embed thumbnail/metadata, dan verifikasi file hasil download via `ffprobe`)
- (Opsional, Termux saja) `termux-api` untuk notifikasi Android & wake-lock, dan `termux-setup-storage` untuk fitur salin ke shared storage

## 📦 Instalasi

1. Clone atau salin proyek ini ke komputer/perangkat Anda.

2. (Opsional tapi disarankan) Buat virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate    # Linux/Mac
   ```

3. Install dependency Python:
   ```bash
   pip install -r requirements.txt
   ```

4. Install ffmpeg (wajib, tidak bisa lewat pip — paketnya juga menyertakan `ffprobe` yang dipakai buat verifikasi file):

   | Sistem | Perintah |
   |---|---|
   | Ubuntu/Debian | `sudo apt install ffmpeg` |
   | macOS (Homebrew) | `brew install ffmpeg` |
   | Termux (Android) | `pkg install ffmpeg` |

5. Verifikasi ffmpeg & ffprobe terinstall:
   ```bash
   ffmpeg -version && ffprobe -version
   ```

6. (Opsional, Termux) Aktifkan notifikasi & wake-lock selesai-download:
   ```bash
   pkg install termux-api
   ```
   Lalu install juga app **Termux:API** dari F-Droid/Play Store. Kalau tidak diinstall, fitur ini otomatis di-skip tanpa error.

7. (Opsional, Termux) Aktifkan fitur salin ke folder Download Android:
   ```bash
   termux-setup-storage
   ```
   Izinkan akses storage saat diminta. Ini bikin folder `~/storage/downloads` tersedia (dipakai kalau opsi "Salin ke storage Termux" di Pengaturan diaktifkan).

## 🚀 Cara Menjalankan

Bisa dijalankan dari folder mana pun (mis. `python3 ~/download_video_cli/main.py`, termasuk dari cron) — `config.json`, `download/`, riwayat, lock, dan log selalu dibaca/ditulis di folder proyek, bukan di folder tempat kamu berada. Jangan menjalankan file yang ada di dalam `src/` secara langsung:

```bash
python3 main.py
```

Pas start, aplikasi otomatis:
1. Ambil lock (`download/.lock`) — kalau ada proses lain (menu/CLI) yang masih jalan, aplikasi langsung keluar dengan pesan, nggak lanjut.
2. Tampilkan animasi pembuka (tombol apa saja = lewati; bisa dimatikan permanen), lalu layar sambutan: logo, hasil cek versi yt-dlp (aman kalau offline), peringatan kalau ffmpeg nggak ada, dan pemberitahuan lain (mis. pengaturan yang direset). `Enter` = masuk menu, `q` = keluar.

Mode menu butuh terminal interaktif. Kalau dijalankan tanpa terminal (dari pipe/cron), aplikasi keluar rapi dengan petunjuk buat pakai mode CLI (`--url`).

**Tombol di layar progress download:** `Esc` 2x atau `Ctrl+C` = batalkan · setelah selesai: `↑↓`/`PgUp`/`PgDn` = gulir pesan, `Enter`/`Esc` = kembali ke menu.

## 🖥️ Menu Utama

```
1. Dashboard
2. Download video
3. Pengaturan
4. Tentang
0. Keluar
```

### 1. Dashboard
Menampilkan daftar semua video/audio yang pernah diunduh (judul, resolusi/format, file, URL), plus **total jumlah item & ukuran disk** di bagian atas. Dari sini juga bisa:
- **Cari/filter** riwayat berdasarkan judul (nomor entri yang ditampilkan tetap nomor asli, jadi hapus tetap akurat walau lagi difilter)
- **Urutkan** riwayat: terbaru/terlama dulu, ukuran terbesar/terkecil, atau judul A-Z/Z-A
- **Hapus satu entri** (opsional sekalian hapus file fisiknya)
- **Hapus semua riwayat** (opsional sekalian hapus semua file)

### 2. Download video
```
1. Download video (1)
2. Download video (banyak)
3. Download audio (1)
4. Download audio (banyak)
```
- Semua opsi otomatis mendukung playlist (URL playlist akan di-expand jadi daftar video/audio).
- Opsi "audio" menawarkan pilihan format (MP3/M4A/OPUS/FLAC/WAV) dan kualitas (khusus format lossy).
- Opsi "1 item" (video maupun audio) menawarkan pemotongan ke rentang waktu tertentu (waktu selesai harus lebih besar dari waktu mulai, kalau salah otomatis diabaikan dan unduh sampai akhir).
- Opsi "banyak" menawarkan sumber URL: ketik manual atau import dari file `.txt` (satu URL per baris, baris berawalan `#` diabaikan). Otomatis cek ruang disk kosong sebelum mulai.
- Kalau punya resolusi/format/kualitas default di Pengaturan, akan dipakai otomatis (dengan opsi override manual kalau nggak tersedia untuk video tersebut).
- Setiap file yang selesai diunduh diverifikasi dulu (bukan 0 byte / rusak) sebelum dicatat ke riwayat.

### 3. Pengaturan
```
 1. Resolusi default         (kosongkan = selalu tanya tiap download)
 2. Format audio default     (mp3/m4a/opus/flac/wav)
 3. Kualitas audio default   (128/192/256/320 kbps, cuma berlaku format lossy)
 4. Embed thumbnail/metadata (aktif/nonaktif)
 5. Subtitle default         (kode bahasa, misal id,en — kosongkan = nonaktif)
 6. Jumlah download paralel  (1 = berurutan/default, aman buat koneksi lambat; maks 8)
 7. Jumlah percobaan ulang   (retry otomatis, berlaku buat ambil info & proses download; maks 10)
 8. File cookies             (path ke cookies.txt, buat konten yang butuh login)
 9. Notifikasi Termux        (aktif/nonaktif)
10. Folder penyimpanan hasil (path folder tujuan video/audio; kosongkan = folder default download/)
11. Susun folder hasil       (none/channel/date — subfolder di dalam folder penyimpanan di atas)
12. Salin ke storage Termux  (aktif/nonaktif, butuh termux-setup-storage)
13. Batas kecepatan unduh    (misal 2M, 500K; kosongkan = tanpa batas)
14. Warna latar belakang     (8 pilihan warna terminal standar)
15. Warna tulisan            (8 pilihan warna terminal standar, nggak boleh sama dengan latar)
16. Animasi pembuka (splash) (aktif/nonaktif -- matikan biar start lebih cepat, sama seperti `--no-intro`)
17. Cek & update yt-dlp      (cek versi + update langsung dari menu, selalu live ke PyPI)
```
Semua pengaturan disimpan di `config.json` dan langsung dipakai di download berikutnya.

### 4. Tentang
Menampilkan versi aplikasi, versi yt-dlp & ffmpeg yang terpasang (atau "tidak terdeteksi/tidak ditemukan" kalau belum ada), dan versi Python yang lagi dipakai — berguna buat troubleshooting.

### 0. Keluar
Menutup program (lock otomatis dilepas). Ctrl+C di menu juga keluar dengan rapi (bukan traceback error). Ctrl+C atau error pas proses download berlangsung cuma membatalkan download itu dan kembali ke menu.

## 📂 Folder Penyimpanan Hasil Download

Secara default, semua hasil download (video/audio) masuk ke folder `download/` di root proyek — sama seperti sebelumnya. Lewat Pengaturan > 10 (atau flag `--output-dir` di mode CLI), folder tujuan ini bisa diganti ke path lain, misal folder khusus di kartu SD, folder Download Android, atau lokasi manapun yang bisa ditulisi.

- **Kosongkan** pengaturan ini kapan saja buat balik ke folder default.
- Kalau path yang diisi ternyata **gagal dibuat/ditulisi** (typo, storage belum ke-mount, izin ditolak, dll), aplikasi otomatis **fallback ke folder default** + menampilkan peringatan yang menyebutkan alasannya — download tetap lanjut, nggak dibatalkan gara-gara satu pengaturan yang keliru.
- Path relatif dihitung dari folder proyek (tempat `main.py`), bukan dari folder tempat program dijalankan; path dengan `~` (mis. `~/storage/downloads/YouTube`) otomatis di-expand ke home directory.
- File internal app (`download.json`, `app.log`, `.lock`) **tidak ikut pindah** — selalu tetap di `download/` supaya riwayat & lock konsisten terlepas dari ke mana file hasil download diarahkan.
- Independen dari opsi "Salin ke storage Termux" (Pengaturan > 12) — keduanya bisa dipakai bareng kalau mau file ada di dua tempat sekaligus.

## ⚡ Mode CLI (non-interaktif)

Berguna buat dipanggil dari script, cron, atau shortcut. Kalau `--url` atau `--url-file` diberikan, program langsung jalan tanpa masuk ke menu interaktif. Sama seperti mode menu, otomatis pakai lock file dan cek ruang disk — keduanya nggak pernah nge-block nunggu input, jadi aman buat dijadwalkan lewat cron.

```bash
# Download 1 video, resolusi 720p
python3 main.py --url "https://www.youtube.com/watch?v=xxxxxxx" --res 720

# Download beberapa video/playlist sekaligus, paralel 3, retry 2x
python3 main.py --url "URL_1" --url "URL_2_PLAYLIST" --parallel 3 --retry 2

# Download daftar URL dari file
python3 main.py --url-file daftar_url.txt --parallel 2

# Download sebagai audio FLAC (lossless)
python3 main.py --url "URL" --audio --audio-format flac

# Download sebagai MP3 kualitas 320kbps
python3 main.py --url "URL" --audio --audio-format mp3 --quality 320

# Download dengan subtitle Indonesia & Inggris
python3 main.py --url "URL" --sub id,en

# Batas kecepatan 2MB/s, pakai file cookies
python3 main.py --url "URL" --cookies cookies.txt --rate-limit 2M

# Simpan ke folder kustom, bukan folder default download/
python3 main.py --url "URL" --output-dir ~/storage/downloads/YouTube

# Video yang nyempil di playlist: cuma videonya, bukan seluruh playlist
python3 main.py --url "https://www.youtube.com/watch?v=xxxxxxx&list=PLxxxx" --no-playlist
```

`--no-intro` cuma relevan buat mode menu (tanpa `--url`/`--url-file`) -- mode CLI di atas nggak pernah menampilkan splash screen sama sekali:

```bash
python3 main.py --no-intro
```

Semua flag opsional selain `--url`/`--url-file`; kalau tidak diisi, nilai dari `config.json` (menu Pengaturan) yang dipakai sebagai default. Tanpa `--res`, resolusi default dari Pengaturan yang dipakai (kalau kosong: kualitas terbaik). Mode CLI tidak menawarkan potong durasi atau import subfolder interaktif — untuk itu pakai mode menu.

**Kode keluar** (buat script/cron):

| Kode | Arti |
|---|---|
| `0` | Semua beres (yang dilewati karena duplikat dianggap beres) |
| `1` | Ada unduhan/URL yang gagal, atau tidak ada URL yang bisa diproses |
| `2` | Argumen salah (mis. `--quality 999`, `--rate-limit cepat`, `--parallel 0` atau `--parallel 99`) |
| `3` | Ada proses download_video_cli lain yang sedang jalan |
| `130` | Dibatalkan (Ctrl+C) |

Satu URL yang bermasalah tidak menggagalkan URL lain — sisanya tetap diproses, dan kode keluar tetap `1`.

## 📄 Format `download.json`

```json
[
  {
    "id": "xxxxxxx",
    "title": "Judul Video",
    "filename": "download/Judul Video.mp4",
    "url": "https://www.youtube.com/watch?v=xxxxxxx",
    "resolution": "720p",
    "downloaded_at": "2026-09-25T14:30:00+07:00"
  },
  {
    "id": "yyyyyyy",
    "title": "Judul Audio",
    "filename": "download/Judul Audio.flac",
    "url": "https://www.youtube.com/watch?v=yyyyyyy",
    "resolution": "flac"
  },
  {
    "id": "zzzzzzz",
    "title": "Judul Video",
    "filename": "download/Judul Video [01.30-02.45].mp4",
    "url": "https://www.youtube.com/watch?v=zzzzzzz",
    "resolution": "720p [01:30-02:45]"
  }
]
```
- `id` adalah ID video dari platform asal (dipakai buat deteksi duplikat yang lebih akurat daripada judul saja). Entri lama tetap kompatibel (field `id`-nya `null`, fallback ke pencocokan judul).
- `resolution` untuk audio berisi `"{format}-{kualitas}kbps"` (mis. `"mp3-192kbps"`) untuk format lossy, atau cuma nama formatnya (mis. `"flac"`) untuk format lossless — supaya kualitas/format berbeda nggak dianggap duplikat.
- Kalau hasilnya dipotong durasinya, rentang waktu (mis. `[01:30-02:45]`) ikut ditambahkan ke `resolution` dan ke `filename` — supaya video/audio penuh dan potongannya (atau potongan dengan rentang beda) tetap dianggap item yang berbeda, bukan duplikat.
- `filename` mengikuti folder penyimpanan yang aktif saat itu diunduh (`download/` kalau default, atau path kustom kalau diatur lewat Pengaturan > 10 / `--output-dir`). Unduhan baru dicatat dengan path lengkap; entri versi lama yang relatif (`download/...`) tetap terbaca dan dihitung dari folder proyek.
- Cuma file yang **lolos verifikasi** (bukan 0 byte / rusak) yang dicatat di sini.
- `downloaded_at` mencatat waktu unduhan (dipakai juga sebagai cadangan pengurutan "Terbaru/Terlama dulu" di dashboard kalau filenya sudah nggak ada di disk). Entri lama sebelum field ini ada tetap kompatibel (dianggap kosong).
- Kalau file hasil unduhan suatu entri **dihapus manual dari disk**, entri itu nggak lagi dianggap duplikat — mengunduh ulang video/resolusi yang sama akan memperbarui entri ini di tempat (bukan menambah baris baru), dan dashboard menandainya dengan ⚠️ sebelum diunduh ulang.

## 📱 Fitur Khusus Termux

| Fitur | Perintah setup |
|---|---|
| Notifikasi & wake-lock selesai-download | `pkg install termux-api` + install app Termux:API |
| Salin hasil ke Galeri/File Manager Android | `termux-setup-storage`, lalu aktifkan di Pengaturan > 12 |

Kedua fitur ini opsional dan otomatis di-skip diam-diam kalau perintah/izinnya belum ada — tidak bikin aplikasi error di sistem non-Termux.

## 📝 Log

Aktivitas (mulai/selesai unduhan, retry, verifikasi gagal, error) dicatat ke `download/app.log` dengan timestamp. File ini murni buat keperluan lacak/debug (terutama kalau dijalanin unattended lewat cron) — tidak pernah ditampilkan ke layar. Diputar otomatis: maksimal ~1 MB per file, dengan 3 file cadangan (`app.log.1` dst).

## 🔒 Lock File

Sebelum jalan, aplikasi mengunci file `download/.lock` lewat sistem operasi (`flock`), dan kunci itu otomatis lepas saat aplikasi keluar — termasuk kalau prosesnya crash, di-kill, atau HP restart. Jadi tidak ada lock yang "nyangkut", dan tidak perlu menghapus apa pun secara manual. Kalau dijalankan lagi selagi ada proses lain yang masih aktif, aplikasi langsung keluar dengan pesan peringatan (kode keluar `3` di mode CLI) — mencegah dua proses rebutan baca-tulis `download.json` (misal nggak sengaja jalanin mode menu selagi cron mode CLI lagi jalan). File `.lock` sendiri tetap ada di disk (isinya PID terakhir, cuma informasi) — itu normal.

Di sistem tanpa `flock`, aplikasi memakai cara cadangan: file `.lock` dibuat eksklusif berisi PID, dan dianggap basi (diambil alih otomatis) kalau PID-nya sudah tidak jalan.

## ⚠️ Catatan & Batasan

- Video dari X/Twitter (dan platform lain) harus berasal dari post **publik**, kecuali sudah pakai file cookies buat akun yang login.
- Deteksi duplikat memakai **ID video** kalau tersedia, fallback ke judul (case-insensitive) kalau tidak.
- Ketersediaan resolusi/subtitle/format tergantung pada apa yang disediakan platform untuk video tersebut.
- Embed thumbnail tidak berlaku untuk format WAV (keterbatasan format, bukan bug). Untuk OPUS/FLAC butuh paket `mutagen`; kalau belum terpasang, thumbnail dilewati (audionya tetap diunduh).
- Dua video berjudul sama tidak saling menimpa: video berikutnya diberi ` [ID video]` di nama file. Nama file juga dipangkas maksimal 120 karakter (di luar ekstensi) supaya tidak kena "File name too long".
- File yang gagal verifikasi otomatis disingkirkan (0 byte dihapus, yang rusak diganti nama `.corrupt`) supaya unduh ulang tidak dilewati yt-dlp sebagai "sudah ada".
- Mode paralel mengunduh beberapa video sekaligus — pertimbangkan kecepatan koneksi, jangan set terlalu tinggi di jaringan yang lambat/terbatas (misal seluler). Dibatasi maksimal 8 sekaligus (baik lewat Pengaturan maupun `--parallel`) buat jaga-jaga dari OOM/overheat di HP/Pi. Di mode menu, layar progress TUI menampilkan semua download paralel sekaligus (satu baris per item). Di mode CLI, progress bar realtime otomatis nonaktif di mode ini (diganti log ringkas per video) biar output beberapa thread nggak tumpang tindih.
- Preferensi h264/m4a cuma tie-breaker di antara format yang KUALITASNYA setara — bukan filter/paksaan, dan nggak menjamin hasil selalu bisa diputar di semua pemutar video.
- Potong durasi & pemilihan subfolder interaktif cuma tersedia buat download 1 item (bukan mode banyak/playlist/CLI).
- Verifikasi file pakai `ffprobe` kalau tersedia; kalau tidak, cuma dicek ukurannya (bukan 0 byte) — jadi validasinya nggak sedalam kalau `ffprobe` ada.
- Cek ruang disk kosong nggak memprediksi ukuran unduhan; cuma warning/batal berdasarkan sisa ruang saat itu, bukan estimasi total kebutuhan.
- Folder penyimpanan kustom yang gagal diakses otomatis fallback ke folder default (lihat bagian [Folder Penyimpanan Hasil Download](#-folder-penyimpanan-hasil-download)) — cek pesan peringatannya buat tahu alasannya.
- Gunakan sesuai dengan [Ketentuan Layanan](https://www.youtube.com/t/terms) platform terkait dan hanya untuk konten yang Anda punya hak untuk mengunduhnya.

## 🧪 Testing

Uji unit ringan buat logika yang nggak butuh jaringan/yt-dlp beneran (parsing, path, riwayat/duplikat, validasi pengaturan, lebar tampilan TUI, dll). Bukan pengganti uji manual pakai yt-dlp asli (lihat Troubleshooting di bawah), tapi jaring pengaman cepat sebelum push perubahan:

```bash
python3 -m unittest discover -s tests -v
```

## 🛠️ Troubleshooting

| Masalah | Solusi |
|---|---|
| `ModuleNotFoundError: No module named 'src'` | Jalankan `python3 main.py` dari folder root, bukan dari dalam `src/` |
| `HTTP Error 403: Forbidden` pas download | yt-dlp ketinggalan versi — update lewat menu Pengaturan > 16, atau manual: `pip install -U yt-dlp` |
| Error saat merge video+audio / convert audio / embed thumbnail | Pastikan `ffmpeg` sudah terinstall dan ada di PATH |
| Video tidak bisa diunduh | Pastikan link bersifat publik, atau pakai file cookies (Pengaturan > 8) buat konten privat. Baca juga baris `💡` di bawah pesan error — isinya penyebab & solusi spesifik |
| X/Twitter: `No video could be found in this tweet` | Tweet-nya disembunyikan dari pengguna yang belum login (biasanya konten sensitif/dibatasi umur, akun diproteksi, atau tweet dihapus). Ekspor cookies dari browser yang sudah login ke x.com (format Netscape) lalu pakai `--cookies cookies.txt` / Pengaturan > 8. Kalau masih gagal: aktifkan "Tampilkan media sensitif" di setelan akun X, atau ekspor ulang cookies |
| Folder penyimpanan custom nggak kepake, balik ke `download/` | Folder itu gagal dibuat/ditulisi (path salah, storage belum ke-mount, izin ditolak) — cek pesan peringatannya, perbaiki path/izin lewat Pengaturan > 10 |
| Notifikasi/wake-lock Termux tidak berfungsi | Pastikan `pkg install termux-api` sudah dijalankan DAN app Termux:API sudah diinstall dari F-Droid/Play Store |
| File tidak muncul di `~/storage/downloads` | Jalankan `termux-setup-storage` dulu, izinkan akses storage, baru aktifkan opsi di Pengaturan > 12 |
| Mode CLI paralel nggak ada progress bar | Ini normal — di mode CLI, mode paralel sengaja memakai log ringkas per video biar output beberapa thread tidak tumpang tindih. Mau lihat progress tiap download? Pakai mode menu (layar progress TUI) |
| Mode menu keluar dengan pesan "butuh terminal interaktif" | Mode menu (curses) nggak bisa jalan dari pipe/cron/tanpa keyboard. Buat otomatisasi pakai mode CLI: `python3 main.py --url URL` |
| Tampilan TUI kepotong / "Layar terlalu kecil" | Perbesar jendela terminal (minimal ~30x8). Di Termux, sembunyikan keyboard atau perkecil font (pinch) |
| `pip install --upgrade yt-dlp` gagal dari menu Pengaturan | Beberapa sistem butuh izin tambahan — coba manual: `pip install -U yt-dlp --break-system-packages` (Termux/Debian modern) |
| "Ada proses lain yang masih jalan" padahal nggak ada | Cek dulu `pgrep -f main.py` — mungkin ada menu/cron yang benar-benar masih jalan. Lock lepas otomatis kalau prosesnya mati; kalau tetap yakin nggak ada, `rm download/.lock` lalu jalankan lagi |
| Muncul pesan riwayat/pengaturan "rusak" | File lama diselamatkan otomatis sebagai `download.json.corrupt-<waktu>` / `config.json.corrupt-<waktu>` — bisa dibuka manual buat menyelamatkan isinya |
| "gagal diverifikasi" terus padahal filenya kelihatan normal | Cek `ffprobe -version` — kalau error, reinstall/update ffmpeg. File yang gagal verifikasi nggak masuk riwayat, aman diunduh ulang |

## 📜 Lisensi

Bebas digunakan dan dimodifikasi untuk keperluan pribadi.
