# Pixel Art Motion Studio

> Studio produksi animasi pixel art berbasis Claude Code — dari ide hingga MP4.

**Command:** `/pixel-art-motion`  
**Status:** spesifikasi skill tersedia; engine dan benchmark perlu dibangun serta diuji pada perangkat pengguna.  
**Cakupan:** pixel art saja, bukan multi-style.

## Daftar isi

1. [Tentang skill](#1-tentang-skill)
2. [Arsitektur dan workflow](#2-arsitektur-dan-workflow)
3. [Skills pendukung](#3-skills-pendukung)
4. [Library dan repository](#4-library-dan-repository)
5. [Instalasi skill utama](#5-instalasi-skill-utama)
6. [Setup otomatis melalui Claude](#6-setup-otomatis-melalui-claude)
7. [Instalasi manual](#7-instalasi-manual)
8. [Cara menggunakan](#8-cara-menggunakan)
9. [Standar visual dan produksi](#9-standar-visual-dan-produksi)
10. [Struktur project](#10-struktur-project)
11. [Benchmark dan QA](#11-benchmark-dan-qa)
12. [Troubleshooting](#12-troubleshooting)

## 1. Tentang skill

Pixel Art Motion Studio adalah master skill untuk membuat video edukasi orisinal dengan pixel art 8-bit, 16-bit, atau high-detail 32-bit-inspired. Cocok untuk sains, biologi, kesehatan (ilustrasi non-grafis), mekanisme benda sehari-hari, teknologi, sejarah, alam, hewan dan What If.

Fitur yang ditetapkan dalam SKILL.md:

- Intake interaktif, dalam kelompok maksimal empat pertanyaan; tidak mengulang jawaban yang sudah diberikan.
- Sepuluh ide jika belum memiliki konsep, riset, script, shot list bertimestamp dan art direction.
- Sprite, tekstur, shading, parallax, partikel, kamera dan transisi.
- Voiceover sendiri, TTS yang tersedia dan diizinkan, teks penjelasan, atau visual saja.
- Subtitle opsional: Indonesia, Inggris, bilingual atau bahasa lain; burned-in, SRT, atau keduanya.
- Musik/SFX opsional; video silent tetap silent.
- Shorts 9:16, YouTube 16:9, square 1:1; default 1080p 30 FPS, opsi 1440p/4K/60 FPS.
- Preview, persetujuan, rendering, pemeriksaan visual dan ekspor MP4.

SKILL.md adalah instruksi produksi, bukan engine siap pakai. Kualitas target harus dibuktikan melalui benchmark, bukan sekadar instalasi library.

## 2. Arsitektur dan workflow

```mermaid
flowchart TD
 A[Interactive intake] --> B[Ide dan riset]
 B --> C[Script dan shots]
 C --> D[Art direction dan storyboard]
 D --> E[Asset pixel art]
 E --> F[PixiJS deterministic scenes]
 F --> G[Animatic dan preview]
 G --> H[Audio dan subtitle]
 H --> I[Remotion opsional atau Playwright]
 I --> J[FFmpeg dan QA]
 J --> K[MP4]
```

PixiJS menangani visual; Playwright dapat menangkap frame PNG. Remotion adalah pilihan compositing/timeline yang direkomendasikan bila integrasinya terbukti stabil, bukan syarat mutlak dari SKILL.md. FFmpeg menangani encoding. Gunakan satu jalur render yang teruji; jangan menjalankan dua engine timeline yang saling bertentangan. Canvas 2D adalah fallback jika WebGL gagal, dengan keterbatasan dilaporkan.

## 3. Skills pendukung

| Skill / kemampuan | Status dan fungsi |
|---|---|
| pixel-art-motion | Skill utama milik pengguna; SKILL.md tersedia |
| remotion-best-practices | Skill dari ekosistem Remotion; cek nama aktual di [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| openverse-sfx, earshot, real-sound, real-sfx | Skill audio yang pernah digunakan pengguna; audit instalasi lokal dan asal repository sebelum reuse |
| pixel-art-assets, pixel-art-textures, pixel-art-lighting | Modul/skill custom yang direncanakan; sprite, tekstur, shading |
| pixijs-animation, cinematic-camera, particle-effects | Modul custom; scene, kamera dan efek |
| storyboard-director, scientific-visualization, mechanical-animation | Modul custom; shot planning dan akurasi edukatif |
| subtitle-engine, audio-production | Modul custom; timing dan audio |
| visual-quality-assurance, video-rendering | Modul custom; preview, render dan pengujian |

Nama custom di atas bukan repository publik yang sudah terbukti ada. Buat hanya jika diperlukan; modul biasa di dalam project juga cukup. Jangan mengarang URL GitHub. Untuk skill audio lokal, baca frontmatter dan README masing-masing, cek provenance Git jika tersedia; bila tidak diketahui, catat sebagai unknown dan jangan mengunduh pengganti sembarangan.

## 4. Library dan repository

### Core

| Tool | Fungsi | Repository |
|---|---|---|
| PixiJS | Sprite, layer, mask, render texture | [pixijs/pixijs](https://github.com/pixijs/pixijs) |
| TypeScript | Kode engine | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) |
| Vite | Dev server | [vitejs/vite](https://github.com/vitejs/vite) |
| Playwright | Browser dan frame capture | [microsoft/playwright](https://github.com/microsoft/playwright) |
| FFmpeg/ffprobe | Encoding dan inspeksi media | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) |
| Pillow | Sprite, atlas, image processing | [python-pillow/Pillow](https://github.com/python-pillow/Pillow) |
| NumPy | Operasi array/pixel | [numpy/numpy](https://github.com/numpy/numpy) |

### Tambahan sesuai kebutuhan

| Tool | Fungsi | Repository |
|---|---|---|
| Remotion | Timeline, compositing, subtitle | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) |
| PixiJS Filters | Efek visual | [pixijs/filters](https://github.com/pixijs/filters) |
| GSAP | Easing dan animasi | [greensock/GSAP](https://github.com/greensock/GSAP) |
| Simplex Noise | Tekstur prosedural | [jwagner/simplex-noise.js](https://github.com/jwagner/simplex-noise.js) |
| Sharp | Pengolahan gambar | [lovell/sharp](https://github.com/lovell/sharp) |
| Matter.js | Fisika 2D | [liabru/matter-js](https://github.com/liabru/matter-js) |
| Faster Whisper | Transkripsi/timestamp | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| Pixelorama | Editor sprite | [Orama-Interactive/Pixelorama](https://github.com/Orama-Interactive/Pixelorama) |
| LibreSprite | Alternatif editor | [LibreSprite/LibreSprite](https://github.com/LibreSprite/LibreSprite) |
| Tiled | Tilemap | [mapeditor/tiled](https://github.com/mapeditor/tiled) |
| Motion Canvas | Diagram berbasis kode | [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) |
| Rough.js | Ilustrasi sketsa, hanya jika sesuai style | [rough-stuff/rough](https://github.com/rough-stuff/rough) |

Prasyarat: [Git](https://git-scm.com/), [Node.js](https://nodejs.org/) LTS yang kompatibel, [Python](https://www.python.org/), npm; [uv](https://github.com/astral-sh/uv) opsional. Tidak perlu Blender, Unity atau Unreal.

Sumber aset: [Openverse](https://openverse.org/), [Kenney](https://kenney.nl/assets), [Freesound](https://freesound.org/). Periksa lisensi per aset, atribusi, dan izin komersial. Periksa juga [lisensi Remotion](https://www.remotion.dev/docs/license) sebelum penggunaan komersial. URL dan contoh command dalam README ini belum diuji live; gunakan dokumentasi resmi untuk versi aktual.

## 5. Instalasi skill utama

Simpan SKILL.md yang disediakan ke folder berikut. README ini tidak menggantikan SKILL.md.

macOS/Linux (jalankan dari folder yang berisi SKILL.md):

```bash
mkdir -p ~/.claude/skills/pixel-art-motion
# Jika target sudah ada, backup dan bandingkan terlebih dahulu.
cp -i SKILL.md ~/.claude/skills/pixel-art-motion/SKILL.md
```

Windows PowerShell:

```powershell
$dest = "$HOME\.claude\skills\pixel-art-motion"
New-Item -ItemType Directory -Force $dest
if (!(Test-Path "$dest\SKILL.md")) { Copy-Item .\SKILL.md "$dest\SKILL.md" }
```

Struktur: `~/.claude/skills/pixel-art-motion/SKILL.md`. Untuk project-specific skill gunakan `.claude/skills/pixel-art-motion/SKILL.md` di root project. Buka kembali Claude Code jika command belum terdeteksi. Dokumentasi: https://code.claude.com/docs/en/skills

## 6. Setup otomatis melalui Claude

Ini jalur yang direkomendasikan. Buka Claude Code di workspace baru yang kamu izinkan untuk project engine. Salin prompt berikut sekali saja. Setujui instalasi yang diperlukan setelah memeriksa rencana Claude; jangan menonaktifkan permission.

```text
Act as a senior pixel-art technical artist, TypeScript engineer and video pipeline architect. Set up my existing /pixel-art-motion skill end to end. Execute commands, not just instructions. Read the actual SKILL.md first and preserve its intake, modes and approval gates.

PHASE 00 — Audit OS, architecture, GPU, RAM, disk, Node/npm, Python, FFmpeg, browsers, existing skills and projects. Record actual versions and blockers in ENVIRONMENT_AUDIT.md. Reuse working tools. Ask approval before installations and configuration changes as required by the skill. Back up affected files.

PHASE 01 — Install missing Git, compatible Node LTS, Python, FFmpeg/ffprobe, project-local TypeScript, Vite, PixiJS, Playwright/Chromium, and isolated Python Pillow/NumPy. Use official docs and package managers. Pin versions and lockfiles. Verify each dependency. Never bypass TLS or permissions.

PHASE 02 — Evaluate Remotion and its official skills (https://github.com/remotion-dev/skills), PixiJS Filters, GSAP, simplex-noise, sharp and Matter.js. Install compatible useful components only. Verify PixiJS frame capture and, if chosen, Remotion integration. Optional Pixelorama, LibreSprite, Tiled, Motion Canvas and Rough.js only when justified. Do not install Blender, Unity or Unreal.

PHASE 03 — Inspect existing openverse-sfx, earshot, real-sound and real-sfx skills. Reuse verified local installations; never invent repository URLs. Set up faster-whisper if narration timing is needed. Support uploaded voice, authorized TTS, text-only and visual-only modes, optional music/SFX and multilingual SRT/burned-in captions. No mandatory paid APIs.

PHASE 04 — Create reusable modules for pixel assets, texture/shading/lighting, scene registry, camera, parallax, particles, transitions, annotations, subtitle, audio and QA. Create supporting Claude skills only if useful; these are custom capabilities, not assumed public repos. Integrate without replacing the master skill or unrelated projects.

PHASE 05 — Implement deterministic renderFrame(frameIndex), seeded randomness, asset/font readiness, nearest-neighbor sampling, logical pixel canvas, integer upscale, sprite metadata, PNG capture, resumable rendering and FFmpeg MP4 export. Prefer one tested rendering path. Use clean educational diagrams and benign mechanisms. Build detailed original assets, not a pixel filter over generic shapes.

PHASE 06 — Implement the full intake-to-delivery workflow from SKILL.md. Ask missing choices in small batches, confirm brief, create project.json, script.md, shots.md/json, art_direction.md, assets.md, sources.md and production_status.md. Preserve storyboard and preview approval gates unless explicitly opted out.

PHASE 07 — Render five original 5–10 second benchmarks: benign gear mechanism, plant cell, layered environment with parallax, narration plus subtitles, and visual-only silent animation. Inspect contact sheets and actual motion samples. Verify pixel grid, texture, lighting, frame timing, audio/subtitles, resolution, duration and encoding. Fix failures. Then test a 30-second project before long-form.

PHASE 08 — Deliver INSTALLATION_REPORT.md, DEPENDENCY_MANIFEST.md, ENGINE_ARCHITECTURE.md, BENCHMARK_REPORT.md, KNOWN_ISSUES.md and USER_GUIDE.md. Mark PASS/FAIL/NOT TESTED with evidence and actual output paths. Confirm command discovery, preserve old skills and explain how to invoke /pixel-art-motion.

Continue automatically through safe approved steps. Stop for credentials, administrator approval, paid services, destructive changes or unresolved blockers. Do not claim completion without actual tests. Do not install redundant tools or fabricate repositories. Start with PHASE 00.
```

## 7. Instalasi manual

Alternatif jika setup otomatis gagal. Jangan menjalankan kedua jalur sekaligus. Periksa versi yang sudah terpasang terlebih dahulu.

### 7.1 Prasyarat

macOS dengan Homebrew yang sudah tersedia:

```bash
brew install git node python ffmpeg
```

Windows: gunakan installer resmi Git, Node LTS, Python dan FFmpeg dari link bagian 4; tambahkan executable ke PATH sesuai dokumentasi. Linux Debian/Ubuntu: `sudo apt install git ffmpeg python3 python3-venv` dan pasang Node LTS yang kompatibel melalui petunjuk resmi Node.js. Versi distro dapat terlalu lama.

```bash
git --version
node --version
npm --version
python3 --version
ffmpeg -version
ffprobe -version
```

Pada Windows gunakan `py --version` jika `python3` tidak tersedia.

### 7.2 Project JavaScript baru

```bash
mkdir pixel-motion-engine
cd pixel-motion-engine
npm init -y
npm install pixi.js
npm install -D typescript vite playwright
npx playwright install chromium
```

Jika dibutuhkan dan kompatibel:

```bash
npm install pixi-filters gsap simplex-noise sharp matter-js
```

Jangan install semuanya hanya untuk mengejar jumlah dependency. Simpan package-lock.json; gunakan `npm ci` untuk reproduksi setelah lockfile tersedia.

### 7.3 Remotion dan skill resmi

Jika memilih Remotion, scaffold project terpisah dari direktori induk atau integrasikan ke project yang sudah ada setelah audit:

```bash
npx create-video@latest
```

Ikuti pilihan template dan dokumentasi https://www.remotion.dev/docs/. Gunakan versi paket Remotion yang konsisten. Untuk skill resmi, periksa repository dan installer sebelum menjalankan:

```bash
npx skills add remotion-dev/skills
```

Pilih Claude Code dan scope yang sesuai jika installer menawarkan pilihan. Verifikasi folder dan SKILL.md yang benar-benar dibuat; jangan mengasumsikan nama slash command. Jika installer berubah, gunakan README resmi repository.

### 7.4 Python dan ASR

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pillow numpy
# Opsional jika membutuhkan transkripsi:
python -m pip install faster-whisper
```

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install pillow numpy
# Opsional:
.\.venv\Scripts\python.exe -m pip install faster-whisper
```

Model ASR mungkin perlu diunduh saat pertama digunakan. Gunakan CPU jika GPU backend tidak kompatibel. Periksa hasil transkripsi bahasa Indonesia secara manual.

### 7.5 Editor pixel art dan modul custom

Unduh Pixelorama dari halaman [Releases](https://github.com/Orama-Interactive/Pixelorama/releases), pilih OS yang sesuai. Editor ini opsional dan tidak otomatis menjadi Claude Skill. Untuk LibreSprite/Tiled ikuti Releases repository masing-masing jika diperlukan.

Untuk skill custom, minta Claude membuat implementasi dan SKILL.md dengan frontmatter `name` dan `description` yang valid di folder skill masing-masing. Jangan hanya membuat folder kosong. Untuk skill audio yang sudah ada, audit file lokal dan ikuti README sumber aslinya; URL asli belum diketahui dalam dokumentasi ini.

### 7.6 Verifikasi dasar

```bash
npm ls --depth=0
npx playwright --version
python -c "import PIL, numpy; print(PIL.__version__, numpy.__version__)"
ffmpeg -version
```

Gunakan interpreter venv pada Windows. Tes ini hanya memeriksa instalasi, bukan kualitas engine. Lanjutkan benchmark di bagian 11 atau gunakan prompt setup otomatis untuk fase implementasi.

## 8. Cara menggunakan

Buka Claude Code di workspace video, jalankan:

```text
/pixel-art-motion
```

Claude akan bertanya bertahap:

| Tahap | Pilihan |
|---|---|
| Titik awal | Belum ada ide / sudah ada ide / script / voiceover / resume project |
| Kategori | Kesehatan, biologi, mesin, sains, teknologi, alam, sejarah, hewan, What If, custom |
| Audiens dan durasi | Anak/remaja/umum sesuai topik; 15–60 detik, 1–5 menit, 8–15 menit, custom |
| Platform | Shorts/Reels/TikTok 9:16, YouTube 16:9, square |
| Penyampaian | Voiceover, teks penjelasan, visual-only, kombinasi |
| Voiceover | Upload rekaman, TTS eksternal, TTS lokal yang diizinkan, tanpa narasi |
| Bahasa | Indonesia, Inggris, bahasa lain |
| Subtitle | Tidak, SRT, burned-in, keduanya; bahasa dan gaya independen |
| Visual | 8-bit, 16-bit, high-detail 32-bit-inspired, referensi |
| Audio | Musik/SFX, salah satu, narasi saja, silent |
| Output | Resolusi, FPS, budget render, approval gates |

Jika belum punya ide, pilih kategori dan audiens; Claude menawarkan sepuluh ide dengan hook, payoff, tiga momen visual, tingkat kesulitan dan sumber fakta. Pilih nomor. Konfirmasi brief sebelum produksi.

### Contoh A — mencari ide

```text
/pixel-art-motion
Saya belum punya ide. Berikan 10 ide tentang cara kerja benda sehari-hari untuk Shorts 30–45 detik. Utamakan visual pixel art detail dan fakta terverifikasi. Jangan buat script sampai saya memilih ide.
```

### Contoh B — sudah punya ide

```text
/pixel-art-motion
Buat video 30 detik tentang bagaimana lebah membantu penyerbukan. Format 9:16, pixel art 16-bit detail, voiceover Indonesia yang akan saya upload, subtitle Inggris minimalis, musik lembut dan SFX. Buat script.md dan shots.md dengan label dan timer per shot. Tunggu persetujuan storyboard dan preview sebelum final render.
```

### Contoh C — tanpa suara narasi

```text
/pixel-art-motion
Jelaskan cara kerja jam mekanis dalam 45 detik dengan pixel art. Tanpa voiceover, gunakan teks penjelasan Indonesia yang singkat, bukan subtitle narasi. SFX saja, 1080x1920 30 FPS.
```

### Contoh D — visual saja

```text
/pixel-art-motion
Buat animasi siklus air 30 detik, tanpa voiceover, tanpa teks, tanpa subtitle dan tanpa audio. Gunakan visual cause-and-effect yang jelas dan pixel art berlapis.
```

### Contoh E — long-form

```text
/pixel-art-motion
Saya ingin video YouTube 10 menit tentang bagaimana ekosistem hutan bekerja. Format 16:9, narasi Indonesia, subtitle opsional Inggris. Buat struktur bab, estimasi render dan satu preview bab sebelum produksi penuh.
```

Jika menggunakan TTS eksternal, Claude memberikan script bersih; buat audio di layanan pilihanmu lalu upload file dan script final. Timing mengikuti audio asli. Jangan memaksa TTS atau subtitle jika tidak dipilih.

## 9. Standar visual dan produksi

Urutan aset: referensi → silhouette/blockout → palet → base color → pixel clusters → shadow/highlight → tekstur selektif → layer → sprite animation → review. Gunakan dithering seperlunya, cahaya konsisten, siluet jelas, material yang dapat dibedakan, foreground/midground/background. Jangan menambah noise acak ke setiap permukaan; warna datar boleh untuk keterbacaan diagram.

| Output | Logical canvas contoh | Scale |
|---|---|---|
| 1080×1920 | 270×480 | 4× |
| 1920×1080 | 480×270 | 4× |
| 1080×1920 detail lebih halus | 360×640 | 3× |
| 3840×2160 | 640×360 | 6× |

Gunakan nearest-neighbor dan integer scaling, hindari atlas bleeding dan alpha fringe. Teks boleh dirender pada resolusi output jika disetujui. Animasi mengikuti frame absolut; gunakan seeded randomness, pixel snapping, anticipation/follow-through dan gerakan kamera yang bermakna. Jangan menggunakan ticker wall-clock untuk render offline.

Audio: pertahankan timing voiceover asli. Musik sekitar -12 sampai -18 dB relatif terhadap narasi sebagai titik awal; ukur dan sesuaikan. Target umum -14 LUFS dan true peak maksimal -1 dBTP jika terukur. Jangan menambahkan track yang ditolak pengguna. Subtitle perlu timing, terjemahan, safe area dan font yang mendukung bahasa pilihan.

## 10. Struktur project

```text
project/
  project.json
  script.md
  shots.md
  shots.json
  art_direction.md
  assets.md
  sources.md
  production_status.md
  assets/
    sprites/
    backgrounds/
    textures/
    effects/
    audio/
  src/
    scenes/
    engine/
    assets/
  tools/
  previews/
  renders/
  out/
```

Contoh shots.md (30 FPS):

| ID | Timer | Narasi | Visual | Kamera | SFX |
|---|---|---|---|---|---|
| S01 | 00:00–00:04 | Bagaimana bunga menghasilkan biji? | Bunga dan lebah | Push-in | Ambience |
| S02 | 00:04–00:10 | Lebah membawa serbuk sari. | Diagram perpindahan serbuk sari | Macro | Soft cue |

Contoh satu record shots.json (bukan schema engine final):

```json
{"id":"S01","startFrame":0,"endFrameExclusive":120,"scene":"flower_intro","narration":"Bagaimana bunga menghasilkan biji?","text":"","camera":{"type":"push-in"},"cues":[],"assetIds":["flower","bee"]}
```

Shot harus berurutan tanpa gap/overlap; timing provisional diganti dengan timing voiceover aktual. Untuk video tanpa narasi gunakan durasi shot yang disetujui.

## 11. Benchmark dan QA

Sebelum video panjang, buat lima tes 5–10 detik: mekanisme roda gigi, sel tumbuhan, lingkungan parallax, narasi+subtitle, visual-only silent. Setelah lulus, uji video 30 detik.

- [ ] Engine dapat memuat aset dan render frame deterministik.
- [ ] Pixel grid tajam, tekstur dan shading konsisten, tidak ada clipping.
- [ ] Gerakan dan transisi diperiksa melalui preview nyata.
- [ ] Fakta dan lisensi aset tercatat.
- [ ] Timing audio/subtitle benar, tanpa clipping.
- [ ] Resolusi, FPS, durasi, stream dan frame count diperiksa ffprobe.
- [ ] Tidak ada frame hitam/rusak atau freeze yang tidak disengaja.
- [ ] Contact sheet dan preview disetujui sesuai pilihan pengguna.
- [ ] MP4 aktual tersedia dan dapat diputar.

Contoh encode video silent dari frame PNG 270×480 bernama f000000.png dan seterusnya:

```bash
ffmpeg -framerate 30 -i renders/f%06d.png -vf scale=1080:1920:flags=neighbor -c:v libx264 -crf 17 -pix_fmt yuv420p -movflags +faststart out/video.mp4
ffprobe -v error -show_streams -show_format out/video.mp4
```

Buat folder out terlebih dahulu. Untuk audio gunakan stem final yang sudah disinkronkan; jangan memotong narasi secara diam-diam. H.264 dapat sedikit mengubah warna pixel karena chroma subsampling; simpan master lossless jika dibutuhkan. Render panjang secara chunk/chapter, validasi frame sebelum resume. Video 10 menit pada 30 FPS = 18.000 frame; estimasi waktu dari benchmark perangkat nyata.

Deliverables: MP4, preview/contact sheet, script, shots, sources, SRT jika diminta, QA report. Laporkan PASS/FAIL/NOT TESTED; jangan menyatakan production-ready jika belum teruji.

## 12. Troubleshooting

| Masalah | Tindakan |
|---|---|
| Slash command tidak muncul | Cek lokasi SKILL.md, frontmatter, nama folder; buka ulang Claude Code |
| npm dependency conflict | Periksa peer dependencies dan versi resmi; jangan pakai force sembarangan |
| WebGL gagal | Tes browser/GPU; gunakan Canvas 2D fallback bila perlu dan laporkan perbedaan |
| Pixel blur | Cek nearest-neighbor, integer scale, atlas padding dan CSS scaling |
| Frame tidak konsisten | Hilangkan wall-clock animation; gunakan frame index dan seed |
| Whisper lambat | Gunakan model lebih ringan atau CPU; cek timing secara manual |
| Render terlalu lama | Benchmark, kurangi logical resolution secara terukur, render per chunk |
| Audio tidak sinkron | Ukur durasi ffprobe dan align ulang shots ke audio asli |
| Permission atau registry gagal | Minta persetujuan atau gunakan jalur resmi; jangan bypass TLS/sandbox |
| Skill audio tidak ditemukan | Audit sumber lokal; gunakan audio orisinal/berlisensi atau mode silent |

## Status dokumentasi

README ini mengikuti SKILL.md pixel-art-motion yang tersedia. Remotion dan modul pendukung tambahan merupakan rekomendasi pengembangan, bukan bukti sudah terpasang. Link repository dan perintah instalasi belum diverifikasi live pada saat penyusunan; tidak ada instalasi atau benchmark yang dijalankan. Gunakan laporan Claude untuk mengetahui status aktual. Skill lama tetap dipertahankan.
