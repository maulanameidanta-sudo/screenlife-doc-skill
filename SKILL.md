---
name: screenlife-doc-skill
description: Membuat video dokumenter Screenlife / Desktop Documentary yang ceritanya 100% disampaikan lewat simulasi layar komputer/HP. Visual dibangun 100% dari kode lokal (HTML/CSS/JS + Playwright + FFmpeg), naskah dipecah jadi blok TTS pendek, lalu animasi layar dirender sinkron persis dengan durasi suara. Gunakan setiap kali user minta video screenlife, desktop documentary, cerita dari layar HP/komputer, investigasi digital, chat/dokumen/tab yang membuka misteri, atau format sejenis.
---

# Screenlife / Desktop Documentary

Cerita disampaikan **100% dari simulasi layar**: desktop, browser, tab,
folder, chat, dokumen, notifikasi, dan kursor yang bergerak sendiri.
Tidak ada wajah, tidak ada footage kamera, tidak ada gambar AI.

## 1. Format (pilih di awal, kunci sebelum render)

| Format | Resolusi | FPS | Pemakaian |
| --- | --- | --- | --- |
| Shorts / Reels / TikTok | 1080x1920 (9:16) | 30 | Video vertikal pendek |
| Long-form YouTube | 1920x1080 (16:9) | 30 | Video horizontal panjang |

- Tanyakan format hanya jika user belum menyebutkannya; sekali dipilih,
  format dikunci untuk seluruh proyek.
- Di 9:16, jendela aplikasi dibuat memenuhi lebar layar (mode HP /
  jendela bertumpuk), teks minimal ±34 px agar terbaca di HP, dan elemen
  penting dijauhi dari zona aman atas/bawah (judul, caption, tombol UI
  platform).
- Di 16:9, tampilkan desktop penuh: wallpaper gelap polos, ikon folder,
  taskbar/dock, jam, dan jendela yang bisa dibuka berdampingan.

## 2. Engine Visual — 100% Kode Lokal

Stack wajib: **HTML/CSS/JS + Playwright + FFmpeg**. Semua berjalan lokal,
tanpa layanan generate gambar/video.

- **Nol halusinasi teks AI.** Setiap kata di layar berasal dari naskah
  atau file data proyek. Dilarang memakai gambar hasil AI untuk teks,
  logo, screenshot, atau dokumen. Jika butuh logo/ikon, gambar dengan
  CSS/SVG sederhana atau pakai aset yang diberikan user.
- **Tampilan OS dark mode bersih:** latar gelap (#0d1117 s.d. #161b22),
  jendela dengan title bar + tombol minimize/maximize/close, tab browser,
  sidebar folder, gelembung chat, dan dokumen teks yang rapi. Satu gaya
  OS konsisten dari awal sampai akhir video.
- **Kursor bergerak otomatis:** kursor SVG digerakkan dengan easing
  (ease-in-out) menuju target, berhenti sejenak, lalu klik (riak kecil /
  tombol tertekan). Kursor tidak pernah teleport; setiap perpindahan
  terlihat oleh penonton.
- **Efek ketik real-time:** teks muncul huruf demi huruf dengan jeda
  alami (lebih lambat di tanda baca), lengkap dengan caret berkedip.
  Kecepatan ketik disesuaikan agar selesai tepat saat narasi menyebutnya.
- **Aksi layar yang didukung:** buka/tutup tab, buka folder dan file,
  scroll dokumen, buka chat dan membaca pesan masuk, notifikasi pop-up,
  pencarian dengan kata kunci, membuka foto/bukti, dan berpindah aplikasi.
- **Highlight stabilo pada bukti kunci:** saat narasi menyebut bukti
  terpenting, teks/angka kunci disorot stabilo kuning transparan yang
  menyapu dari kiri ke kanan, lalu kamera zoom-in halus ke area itu.
  Satu highlight per momen kunci — jangan menyorot semuanya.
- **Smooth zoom-in:** zoom memakai transform scale + transform-origin di
  titik bukti, durasi 0,6–1,2 detik, easing halus, lalu zoom-out kembali
  sebelum aksi berikutnya. Zoom tidak boleh membuat teks pecah: render
  halaman pada skala lebih besar dari resolusi akhir bila perlu.

### Cara render yang deterministik

1. Bangun halaman simulasi sebagai satu file HTML/CSS/JS lokal dengan
   fungsi `seek(t)` yang menggambar keadaan layar pada waktu `t`
   (posisi kursor, teks terketik, tab aktif, highlight, zoom).
2. Playwright membuka halaman pada viewport sesuai format, lalu untuk
   setiap frame (30 FPS) memanggil `seek(frame / 30)` dan mengambil
   screenshot. Jam virtual ini membuat hasil 100% dapat diulang dan
   sinkron, tidak tergantung kecepatan mesin.
3. Frame digabung FFmpeg menjadi video bisu sementara
   (`temp/screen_mute.mp4`, H.264, yuv420p, 30 FPS).
4. Jangan merekam layar secara real-time (recordVideo) untuk hasil akhir:
   frame bisa drop dan sinkronisasi suara meleset.

## 3. Alur TTS Blok Pendek (dua phase, ada checkpoint)

### Phase 1 — Pecah naskah, lalu STOP

1. Tulis naskah narasi lengkap berdasarkan riset/fakta yang diberikan
   atau diverifikasi. Fakta yang diperdebatkan disebut sebagai
   perdebatan, perkiraan disebut perkiraan.
2. Pecah naskah menjadi **4–5 blok pendek**, masing-masing **10–15 detik**
   bacaan (±25–40 kata Bahasa Indonesia per blok), diberi nama berurutan:

   ```text
   01_hook.wav        <- pembuka: pertanyaan/misteri dalam 3 detik pertama
   02_petunjuk.wav    <- petunjuk pertama yang ditemukan di layar
   03_bukti.wav       <- bukti kunci (momen highlight + zoom)
   04_titik_balik.wav <- titik balik / fakta yang mengubah dugaan
   05_penutup.wav     <- kesimpulan + ajakan komentar
   ```

   Nama blok boleh disesuaikan isi, pola nomor urutnya tetap.
3. Serahkan daftar blok beserta teks persis yang harus dibacakan TTS
   untuk tiap blok, lalu **STOP di checkpoint**. Tunggu user mengirim
   file TTS-nya. Jangan render apa pun sebelum file TTS diterima, dan
   jangan mengganti suara user dengan TTS lain tanpa izin.

### Phase 2 — Ukur durasi, render sinkron

1. Ukur durasi tiap blok TTS dengan `ffprobe`:

   ```bash
   ffprobe -v error -show_entries format=duration -of csv=p=0 01_hook.wav
   ```

2. Susun timeline: blok berikutnya mulai tepat setelah blok sebelumnya
   selesai (jeda antarblok maksimal 0,15 detik bila perlu napas).
   Total durasi video = jumlah durasi semua blok.
3. Jadwalkan aksi layar per blok: setiap aksi (klik, ketik, buka tab,
   highlight, zoom) dipicu pada detik kata yang menyebutnya di dalam
   blok itu, bukan ditebak dari naskah. Animasi layar wajib **100%
   sinkron** dengan suara — bukti disorot saat kata kuncinya diucapkan.
4. Render frame dengan cara deterministik di Bagian 2, lalu lanjut ke
   mixing final (Bagian 5).

## 4. Sistem Sound Effect (SFX)

Paket SFX tinggal di `assets/sfx_pack/`:

| File | Dipakai saat |
| --- | --- |
| `mouse_click.wav` | Kursor mengklik tombol/tab/folder |
| `keyboard_type.wav` | Efek ketik real-time berjalan |
| `notif_pop.wav` | Notifikasi / pesan masuk muncul |
| `whoosh_zoom.wav` | Zoom-in / zoom-out ke bukti |
| `bgm_investigasi.mp3` | Musik latar investigasi (opsional, milik user) |

Selain 4 file utama di atas, `assets/sfx_pack/library/` menyimpan
**seluruh 113 sound effect CC0 1.0** dari repo publik
[kmilo93sd/agent-video-editor](https://github.com/kmilo93sd/agent-video-editor)
(kategori: transition, office, stinger, click, appear, notification,
typing, success, error, impact, ambience), lengkap dengan
`SFX_CATALOG.json` (durasi, kategori, saran pemakaian, asal-usul per
file) dan `SFX_LICENSES.md` (lisensi per file, CC0, tanpa wajib
atribusi). Jika aksi layar butuh suara di luar 4 file utama — misalnya
error buzz, success chime, suara kantor, atau whoosh varian lain —
cari dulu di katalog library ini sebelum generate sintetis.

- **Prioritas 1 — file asli:** selalu pakai file dari `assets/sfx_pack/`
  yang cocok dengan aksi di timeline. SFX diletakkan tepat pada detik
  aksinya terjadi, volume wajar di bawah narasi (klik/ketik pelan,
  notifikasi dan whoosh sedikit lebih terdengar).
- **Prioritas 2 — fallback sintetis:** jika file SFX yang dibutuhkan
  belum tersedia, **generate SFX sintetis lewat Python/NumPy** (klik =
  transien pendek, ketik = rangkaian ketukan, notif = nada pop dua
  tingkat, whoosh = noise dengan sapuan filter) dan simpan ke
  `assets/sfx_pack/` dengan nama yang sama. Render **tidak pernah error
  atau berhenti** hanya karena file SFX hilang.
- BGM bersifat opsional dan tidak disertakan di repo (hak cipta milik
  user). Jika user menyediakan `bgm_investigasi.mp3`, pakai file itu;
  jika tidak ada, video tetap dirender tanpa BGM.

## 5. Mixing Final

Gabungkan video bisu + semua blok TTS + SFX + BGM dengan FFmpeg menjadi
`output/final.mp4`:

- Narasi (blok TTS) adalah suara utama: jangan ditimpa SFX/BGM.
- **BGM diturunkan ke -18 dB** dari level aslinya
  (`volume=-18dB`), fade-in di awal dan fade-out di akhir; bila BGM
  lebih pendek dari video, loop dengan crossfade halus.
- SFX dicampur pada posisi detik aksinya masing-masing
  (`adelay` per SFX, lalu `amix` dengan narasi).
- Keluaran: H.264, yuv420p, 30 FPS, audio AAC 48 kHz stereo,
  `+faststart` agar cepat diputar saat diunggah.

Contoh kerangka perintah (sesuaikan daftar input dan delay):

```bash
ffmpeg -i temp/screen_mute.mp4 \
  -i 01_hook.wav -i 02_petunjuk.wav -i 03_bukti.wav \
  -i 04_titik_balik.wav -i 05_penutup.wav \
  -i assets/sfx_pack/bgm_investigasi.mp3 \
  -filter_complex "[1:a][2:a][3:a][4:a][5:a]concat=n=5:v=0:a=1[voice]; \
    [6:a]volume=-18dB,afade=t=in:d=1,afade=t=out:st=55:d=2[bgm]; \
    [voice][bgm]amix=inputs=2:duration=first:dropout_transition=0[aout]" \
  -map 0:v -map "[aout]" -c:v libx264 -pix_fmt yuv420p -r 30 \
  -c:a aac -ar 48000 -movflags +faststart output/final.mp4
```

## 6. Verifikasi Sebelum Serah Terima (wajib)

Jangan menyatakan selesai sebelum semua ini terbukti dari file hasil:

1. `output/final.mp4` ada, bisa diputar, durasinya sama dengan total
   durasi blok TTS (±0,5 detik):

   ```bash
   ffprobe -v error -show_entries format=duration -of csv=p=0 output/final.mp4
   ```

2. Audio **tidak bisu**: cek level suara, mean volume tidak boleh
   `-inf` dan max volume tidak boleh menyentuh 0 dB (clipping):

   ```bash
   ffmpeg -i output/final.mp4 -af volumedetect -f null -
   ```

3. Ambil beberapa frame contoh (hook, momen highlight, penutup) dan
   periksa visualnya: teks terbaca, tidak terpotong, kursor terlihat,
   highlight tepat di bukti kunci, tidak ada frame hitam kosong.
4. Sinkronisasi dicek pada minimal satu momen kunci: highlight/zoom
   terjadi bersamaan dengan kata yang menyebut bukti itu.
5. Laporkan hasil apa adanya: format, durasi, ukuran file, dan bagian
   mana yang belum teruji (labeli NOT TESTED), jangan mengklaim
   berhasil tanpa bukti file.

## 7. Aturan Keras

- Cerita 100% dari layar; tidak ada wajah manusia, footage, atau gambar
  AI di dalam video.
- Semua teks di layar berasal dari naskah/data; ejaan dicek sebelum
  render, tidak ada teks karangan model.
- Phase 1 selalu berhenti di checkpoint menunggu file TTS user.
- Animasi mengikuti durasi TTS terukur `ffprobe`, bukan sebaliknya.
- SFX hilang = generate sintetis, bukan error, bukan diam.
- BGM selalu -18 dB di bawah narasi dan hanya dari file milik user.
- File hasil render (`*.mp4`, `temp/`, `output/`) tidak ikut di-commit
  ke repo; yang disimpan hanya skill dan paket SFX.
