# screenlife-doc-skill

Skill untuk membuat konten animasi **Screenlife / Desktop Documentary**:
cerita dokumenter yang 100% disampaikan lewat simulasi layar
komputer/HP — kursor yang bergerak sendiri, tab yang dibuka, chat yang
masuk, dokumen yang dibaca, dan bukti kunci yang disorot stabilo lalu
di-zoom.

## Cara kerja singkat

1. **Format dipilih di awal:** Shorts 9:16 (1080x1920) atau long-form
   16:9 (1920x1080), selalu 30 FPS.
2. **Visual 100% kode lokal** (HTML/CSS/JS + Playwright + FFmpeg):
   tampilan OS dark mode bersih, kursor otomatis, efek ketik real-time,
   buka tab/folder/chat/dokumen, highlight stabilo, smooth zoom-in.
   Nol halusinasi teks AI — semua teks di layar berasal dari naskah.
3. **TTS blok pendek:** naskah dipecah jadi 4–5 blok (@ 10–15 detik),
   lalu berhenti di checkpoint menunggu file TTS dari user. Setelah
   file diterima, durasi tiap blok diukur dengan `ffprobe` dan animasi
   layar dirender 100% sinkron dengan suara.
4. **SFX otomatis** dari `assets/sfx_pack/` sesuai aksi (klik, ketik,
   notifikasi, zoom). File SFX yang belum ada digenerate sintetis lewat
   Python/NumPy agar render tidak pernah error.
5. **Mixing final** via FFmpeg: video + blok TTS + SFX + BGM (-18 dB)
   menjadi `output/final.mp4`, lalu diverifikasi bisa diputar dan
   audionya tidak bisu.

Aturan lengkapnya ada di [SKILL.md](SKILL.md).

## Struktur folder

```text
screenlife-doc-skill/
├── README.md
├── .gitignore
├── SKILL.md
└── assets/
    └── sfx_pack/
        ├── mouse_click.wav
        ├── keyboard_type.wav
        ├── notif_pop.wav
        ├── whoosh_zoom.wav
        ├── bgm_investigasi.mp3 (opsional, sediakan sendiri)
        └── library/ (113 SFX CC0 + SFX_CATALOG.json + SFX_LICENSES.md)
```

Empat file SFX `.wav` diambil dari repo publik
[kmilo93sd/agent-video-editor](https://github.com/kmilo93sd/agent-video-editor)
(katalog audio CC0 1.0, tanpa wajib atribusi; kredit dicantumkan sukarela):

| File di repo ini | File asal | Asal-usul |
| --- | --- | --- |
| `mouse_click.wav` | `click-mouse.wav` | Kenney UI Audio (`mouseclick1.ogg`), CC0 |
| `keyboard_type.wav` | `keyboard-typing-3s.wav` | "Keyboard Soundpack #1" oleh unicaegames via OpenGameArt, CC0 |
| `notif_pop.wav` | `notification-1.wav` | Kenney Interface Sounds (`glass_001.ogg`), CC0 |
| `whoosh_zoom.wav` | `whoosh-soft.wav` | Dibuat untuk katalog tersebut, didedikasikan CC0 |

Seluruh 113 sound effect CC0 dari repo asal juga diunduh ke
`assets/sfx_pack/library/` untuk kebutuhan berikutnya, lengkap dengan
`SFX_CATALOG.json` dan `SFX_LICENSES.md`. Lisensi per file tercatat di
kedua file itu (aslinya `LICENSES.md` dan `catalog.json` di repo asal).
Ganti dengan SFX lain kapan saja, nama file tetap sama; bila file hilang,
skill mengenerate pengganti sintetis lewat Python/NumPy.
`bgm_investigasi.mp3` tidak disertakan karena musik latar adalah milik
user — taruh file BGM investigasimu sendiri dengan nama itu di
`assets/sfx_pack/`, dan skill akan memakainya pada level -18 dB.
Tanpa BGM pun render tetap jalan.

## Kebutuhan

- Python 3 + NumPy (fallback SFX sintetis)
- Node.js + Playwright (render frame simulasi layar)
- FFmpeg + ffprobe (mixing dan verifikasi)

Hasil render (`*.mp4`, `temp/`, `output/`) sengaja tidak disimpan di
repo ini.
