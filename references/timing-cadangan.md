# Timing cadangan: alignment naskah ↔ VO lewat deteksi hening (silence alignment)

> Teknik diambil dari `tools/timing.py` milik kit Byte Lab "cartoon-audio-short"
> (dibedah & dinyatakan aman 2026-11-26). Implementasinya sudah disalin ke skill ini
> sebagai `templates/scripts/timing_fallback.py` — file mandiri (hanya stdlib Python +
> ffmpeg/ffprobe dipanggil dengan daftar argumen; tanpa jaringan, tanpa eval, tanpa
> dependensi ke library kit yang hilang).

## Kapan dipakai

Pipeline utama (SKILL.md langkah 3) memakai speech-to-text dengan timestamp kata
(faster-whisper) untuk membuat `words.json`. Pakai jalur cadangan ini hanya kalau:

- faster-whisper/whisper **tidak terpasang** atau modelnya tidak bisa diunduh di mesin
  yang sedang dipakai, **dan**
- teks naskah final tersedia (syarat mutlak — tanpa naskah, jalur ini tidak bisa jalan;
  minta teks finalnya ke user), **atau**
- butuh timing draf cepat untuk keperluan perencanaan shot sebelum timing final dibuat.

Jangan pakai jalur ini menggantikan whisper kalau whisper tersedia — timestamp kata
asli selalu lebih akurat daripada penyebaran per suku kata.

## Cara kerja (yang dilakukan `timing_fallback.py`)

1. **Deteksi segmen bicara:** ffmpeg `silencedetect` (ambang −35 dB, hening minimum
   0,12 dtk) memotong VO menjadi segmen-segmen bicara yang dipisahkan jeda.
2. **Pecah naskah jadi frasa** di tanda baca (`, . ; : ! ?`).
3. **Alignment DP (dynamic programming):** frasa-frasa dicocokkan ke segmen bicara
   dengan mencocokkan jumlah suku kata frasa terhadap durasi segmen (laju bicara global
   dihitung dari total suku kata ÷ total durasi bicara). Fungsi biayanya menghukum:
   - akhir kalimat yang jatuh di **tengah** segmen (pembicara hampir selalu berhenti di
     akhir kalimat), dan
   - jeda panjang yang jatuh di **tengah** satu frasa.
   Satu segmen boleh menampung 1–3 frasa, dan satu kelompok frasa boleh merentang
   1–2 segmen.
4. **Kata di dalam frasa** disebar proporsional menurut jumlah suku kata masing-masing
   kata (kata bersuku kata lebih banyak mendapat waktu lebih lama).
5. Keluaran: `words.json` + `phrases.json` dengan bentuk yang sama seperti jalur
   whisper, plus metadata durasi, jumlah frame @30 fps, dan sumber timing-nya.

## Pemakaian

```bash
python3 templates/scripts/timing_fallback.py <voice.mp3|voice.wav> <script.txt> --out <folder-kerja>
```

Skrip yang sama sebenarnya mencoba whisper dulu bila kebetulan terpasang; jalur
silence-align hanya berjalan bila whisper tidak ada dan naskah diberikan.

## Wajib setelahnya

- **Periksa `phrases.json` dengan mata:** jeda antar-frasa harus jatuh di akhir
  kalimat. Kalau ada frasa yang "mendarat" di jeda yang salah, perbaiki manual —
  sesuai aturan Pipeline utama, timing kata selalu di-hand-fix sebelum dipakai,
  karena semua reaksi visual dipatok 0–3 frame sebelum katanya.
- Timing dari jalur ini adalah **perkiraan per frasa**, bukan per kata terukur;
  perlakukan angka di dalam frasa sebagai draf sampai diverifikasi terhadap audio.
