# Pixel Art Motion Studio

> Studio produksi animasi pixel art berbasis Claude Code — dari ide hingga MP4.

**Command:** `/pixel-art-motion`  
**Status:** spesifikasi skill tersedia; engine belum terintegrasi atau diuji; setup awal hanya instalasi.  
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
11. [QA saat produksi](#11-qa-saat-produksi)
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

SKILL.md adalah instruksi produksi, bukan engine siap pakai. Kualitas target harus dibuktikan melalui preview dan QA produksi, bukan sekadar instalasi library.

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

`pixel-art-motion` adalah master skill lokal. Instal skill publik yang relevan saja; link berikut merupakan kandidat dari daftar sebelumnya, belum diverifikasi live. Periksa README, lisensi, isi SKILL.md dan provenance sebelum menjalankan installer.

### 3.1 Skill publik dan installer

| Nama | Repository GitHub | Fungsi / prioritas |
|---|---|---|
| Remotion Best Practices | [remotion-dev/skills](https://github.com/remotion-dev/skills) | Produksi video |
| Earshot | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | Audio; cek paket dan skill yang tersedia |
| Real Sound | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | Cek folder skill aktual |
| Real SFX | [Clipwing/skills](https://github.com/Clipwing/skills) | Cek folder skill aktual |
| Foley | [ekcheungAI/foley-skill](https://github.com/ekcheungAI/foley-skill) | SFX; opsional |
| Anthropic Skills | [anthropics/skills](https://github.com/anthropics/skills) | Katalog skill; pilih yang relevan |
| Skills Installer | [vercel-labs/skills](https://github.com/vercel-labs/skills) | Installer, bukan skill animasi |

`openverse-sfx` adalah skill lokal yang perlu dipertahankan; repository asal belum diketahui. [Openverse API](https://api.openverse.org/v1/) bukan repository skill. Reuse `earshot`, `real-sound`, `real-sfx` jika sudah tersedia. Jangan mengasumsikan semua kandidat memiliki folder skill dengan nama yang sama.

### 3.2 Kemampuan custom — belum ada URL terverifikasi

| Nama | Fungsi | Status |
|---|---|---|
| `pixijs-animation` | Animasi PixiJS | Cari padanan publik; jika tidak ada, tunda |
| `cinematic-camera` | Kamera dan komposisi | Cari padanan publik; jika tidak ada, tunda |
| `particle-effects` | Partikel | Cari padanan publik; jika tidak ada, tunda |
| `pixel-art-assets` | Sprite dan aset | Cari padanan publik; jika tidak ada, tunda |
| `pixel-art-textures` | Tekstur dan dithering | Cari padanan publik; jika tidak ada, tunda |
| `pixel-art-lighting` | Shading dan lighting | Cari padanan publik; jika tidak ada, tunda |
| `storyboard-director` | Script dan storyboard | Cari padanan publik; jika tidak ada, tunda |
| `scientific-visualization` | Visualisasi ilmiah | Cari padanan publik; jika tidak ada, tunda |
| `mechanical-animation` | Mekanisme mesin | Cari padanan publik; jika tidak ada, tunda |
| `subtitle-engine` | Subtitle | Cari padanan publik; jika tidak ada, tunda |
| `audio-production` | Audio | Cari padanan publik; jika tidak ada, tunda |
| `visual-quality-assurance` | QA | Cari padanan publik; jika tidak ada, tunda |
| `video-rendering` | Render | Cari padanan publik; jika tidak ada, tunda |
| `procedural-generation` | Aset prosedural | Cari padanan publik; jika tidak ada, tunda |
| `sprite-animation` | Animasi sprite | Cari padanan publik; jika tidak ada, tunda |
| `color-palette-manager` | Palet | Cari padanan publik; jika tidak ada, tunda |
| `scene-composition` | Layering | Cari padanan publik; jika tidak ada, tunda |
| `asset-license-manager` | Lisensi | Cari padanan publik; jika tidak ada, tunda |
| `educational-research` | Riset | Cari padanan publik; jika tidak ada, tunda |

Jangan membuat placeholder, engine, atau skill baru selama instalasi. Kemampuan tersebut dapat diimplementasikan nanti jika dibutuhkan oleh master skill.

## 4. Library dan repository

### 4.1 Software

| Nama | Repository GitHub | Fungsi / prioritas |
|---|---|---|
| Claude Code | [anthropics/claude-code](https://github.com/anthropics/claude-code) | Wajib |
| Git | [git/git](https://github.com/git/git) | Wajib |
| Node.js | [nodejs/node](https://github.com/nodejs/node) | Wajib |
| Python | [python/cpython](https://github.com/python/cpython) | Wajib |
| FFmpeg/ffprobe | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | Wajib |
| uv | [astral-sh/uv](https://github.com/astral-sh/uv) | Pendukung |
| Pixelorama | [Orama-Interactive/Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | Direkomendasikan |
| LibreSprite | [LibreSprite/LibreSprite](https://github.com/LibreSprite/LibreSprite) | Opsional |
| Tiled | [mapeditor/tiled](https://github.com/mapeditor/tiled) | Opsional |
| Blender | [blender/blender](https://github.com/blender/blender) | Fase berikutnya |

Unity: [installer resmi](https://unity.com/download). Unreal Engine: [installer resmi](https://www.unrealengine.com/). Keduanya ditunda bersama Blender untuk fase multi-style; bukan syarat pixel art.

### 4.2 Library

| Nama | Repository GitHub | Fungsi / prioritas |
|---|---|---|
| Remotion | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Timeline/compositing |
| PixiJS | [pixijs/pixijs](https://github.com/pixijs/pixijs) | Visual utama |
| PixiJS Filters | [pixijs/filters](https://github.com/pixijs/filters) | Efek |
| GSAP | [greensock/GSAP](https://github.com/greensock/GSAP) | Easing |
| Three.js | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 2.5D/3D opsional |
| Rough.js | [rough-stuff/rough](https://github.com/rough-stuff/rough) | Sketsa opsional |
| Motion Canvas | [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) | Diagram opsional |
| Manim | [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | Matematika opsional |
| Matter.js | [liabru/matter-js](https://github.com/liabru/matter-js) | Fisika 2D |
| Simplex Noise | [jwagner/simplex-noise.js](https://github.com/jwagner/simplex-noise.js) | Tekstur |
| Sharp | [lovell/sharp](https://github.com/lovell/sharp) | Gambar |
| Pillow | [python-pillow/Pillow](https://github.com/python-pillow/Pillow) | Sprite |
| NumPy | [numpy/numpy](https://github.com/numpy/numpy) | Array |
| OpenCV | [opencv/opencv](https://github.com/opencv/opencv) | Analisis gambar |
| SciPy | [scipy/scipy](https://github.com/scipy/scipy) | Komputasi ilmiah |
| Playwright | [microsoft/playwright](https://github.com/microsoft/playwright) | Capture browser |
| Whisper | [openai/whisper](https://github.com/openai/whisper) | ASR alternatif |
| Faster Whisper | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | ASR utama |
| Librosa | [librosa/librosa](https://github.com/librosa/librosa) | Analisis audio |
| Pydub | [jiaaro/pydub](https://github.com/jiaaro/pydub) | Audio |
| TypeScript | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | Kode |
| Vite | [vitejs/vite](https://github.com/vitejs/vite) | Dev server |
| React | [facebook/react](https://github.com/facebook/react) | Remotion |

Core: PixiJS, TypeScript, Vite, Playwright, Pillow, NumPy dan FFmpeg. Remotion direkomendasikan untuk timeline; pilih satu jalur render. React mengikuti versi Remotion. Library tambahan bersifat opsional; Faster Whisper dapat menggantikan Whisper, tidak perlu keduanya. Periksa [lisensi Remotion](https://www.remotion.dev/docs/license).

### 4.3 MCP servers

| Nama | Repository GitHub | Fungsi / prioritas |
|---|---|---|
| Playwright MCP | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | Direkomendasikan |
| Context7 MCP | [upstash/context7](https://github.com/upstash/context7) | Direkomendasikan |
| Earshot MCP | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | Opsional audio |
| Fetch MCP | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | Opsional |
| Blender MCP | [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) | Fase berikutnya |
| Unity MCP | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) | Fase berikutnya |
| Unreal MCP | [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp) | Fase berikutnya |

MCP bukan library atau Claude Skill. Blender/Unity/Unreal membutuhkan editor dan plugin masing-masing; jangan instal tanpa persetujuan.

### 4.4 Sumber aset online (tidak perlu instalasi)

| Sumber | Kegunaan |
|---|---|
| [Kenney](https://kenney.nl/assets) | Sprite, UI, audio |
| [OpenGameArt](https://opengameart.org/) | Sprite dan musik |
| [itch.io](https://itch.io/game-assets/free/tag-pixel-art) | Pixel art |
| [Poly Haven](https://polyhaven.com/) | PBR/HDRI/3D |
| [ambientCG](https://ambientcg.com/) | Material |
| [NASA](https://images.nasa.gov/) | Sains dan antariksa |
| [Openverse](https://openverse.org/) | Gambar/audio |
| [Freesound](https://freesound.org/) | SFX |
| [Wikimedia Commons](https://commons.wikimedia.org/) | Referensi |
| [Google Fonts](https://fonts.google.com/) | Font |
| [Lospec](https://lospec.com/palette-list) | Palet |
| [Mixkit](https://mixkit.co/) | Audio |
| [Pixabay](https://pixabay.com/) | Media |
| [Natural Earth](https://www.naturalearthdata.com/) | Peta |
| [Smithsonian](https://www.si.edu/openaccess) | Sejarah dan sains |

Periksa lisensi setiap aset, atribusi, hak komersial dan pembatasan merek/privasi. Tidak semua aset gratis untuk monetisasi. Simpan sumber dan lisensi dalam sources.md.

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

Jalur rekomendasi: buka Claude Code di workspace yang kamu izinkan. Salin satu prompt berikut. Ini **installation only**; tidak ada benchmark, contoh video, tes, atau pembuatan engine. Persetujuan instalasi tetap mengikuti pengaturan perangkat.

```text
Install the tools, libraries, existing Claude Skills and MCP servers for my existing /pixel-art-motion skill. Detect OS and existing installations; skip installed items. Read the actual SKILL.md without modifying it. Execute installation directly using official documentation and trusted repositories.

Software: Git, Node.js LTS, npm, Python, pip, uv, FFmpeg/ffprobe, Pixelorama, LibreSprite, Tiled.
JavaScript: Remotion, CLI, Renderer, Player, React/React DOM, PixiJS, PixiJS Filters, GSAP, Three.js, Rough.js, Motion Canvas, Matter.js, simplex-noise, Sharp, TypeScript, Vite, Playwright and Chromium.
Python: Pillow, NumPy, SciPy, OpenCV, Faster Whisper, Librosa, Pydub, Manim. Use a dedicated npm workspace and isolated Python environment; choose compatible versions. Whisper is an alternative, not a duplicate requirement.

Install relevant existing skills from these candidate repositories after inspecting them:
- https://github.com/remotion-dev/skills
- https://github.com/Leonxlnx/earshot
- https://github.com/Leonxlnx/earshot
- https://github.com/Clipwing/skills
- https://github.com/ekcheungAI/foley-skill
- https://github.com/anthropics/skills
Preserve existing pixel-art-motion, openverse-sfx, earshot, real-sound and real-sfx.
Search reputable existing skills for: pixijs-animation, cinematic-camera, particle-effects, pixel-art-assets, pixel-art-textures, pixel-art-lighting, storyboard-director, scientific-visualization, mechanical-animation, subtitle-engine, audio-production, visual-quality-assurance, video-rendering, procedural-generation, sprite-animation, color-palette-manager, scene-composition, asset-license-manager, educational-research. If no trustworthy match exists, report unavailable; do not create placeholder skills or invent URLs.

MCP: https://github.com/microsoft/playwright-mcp, https://github.com/upstash/context7, https://github.com/Leonxlnx/earshot (if supported). Fetch MCP is optional. Defer Blender, Unity, Unreal and their MCP servers until explicitly approved. Online asset sources do not require installation.

Installation only. No tests, benchmarks, sample videos, asset generation, engine implementation or SKILL.md changes. Preserve existing projects and configurations. Inspect third-party scripts before execution; do not bypass security or permissions. Ask before administrator access, credentials, paid services or destructive changes. Report installed, already available, unavailable, skipped and failed items with locations. Stop after installation. I will test later using /pixel-art-motion.
```

## 7. Instalasi manual

Alternatif dari bagian 6, bukan langkah tambahan wajib. Gunakan versi kompatibel dan jangan menimpa instalasi yang sudah berfungsi. Command berikut contoh yang belum diuji live; ikuti dokumentasi repository bila berbeda.

### 7.1 Software dasar

macOS (Homebrew sudah tersedia):

```bash
brew install git node python uv ffmpeg
brew install --cask pixelorama
```

Windows PowerShell:

```powershell
winget install Git.Git
winget install OpenJS.NodeJS.LTS
winget install Python.Python.3.12
winget install Gyan.FFmpeg
winget install astral-sh.uv
```

Linux Debian/Ubuntu: `sudo apt install git ffmpeg python3 python3-venv`; pasang Node LTS dan uv sesuai dokumentasi resmi. Claude Code: [panduan setup](https://code.claude.com/docs/en/setup). Pixelorama, LibreSprite dan Tiled: gunakan halaman Releases repository bagian 4 sesuai OS.

### 7.2 JavaScript (di workspace khusus)

```bash
mkdir pixel-motion-engine
cd pixel-motion-engine
npm init -y
npm install pixi.js remotion @remotion/cli @remotion/renderer @remotion/player react react-dom
npm install pixi-filters gsap three roughjs matter-js simplex-noise sharp
npm install -D typescript vite playwright
npx playwright install chromium
```

Motion Canvas opsional: ikuti [panduan resmi](https://motioncanvas.io/docs/quickstart) untuk project terpisah. Simpan lockfile. Jangan memaksa peer dependency yang konflik; versi paket Remotion harus konsisten. Instalasi ini belum membangun engine.

### 7.3 Python

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pillow numpy scipy opencv-python faster-whisper librosa pydub
```

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install pillow numpy scipy opencv-python faster-whisper librosa pydub
```

Manim opsional: `python -m pip install manim` dalam venv; ikuti [dependensi sistem](https://docs.manim.community/en/stable/installation.html). Model ASR dapat diunduh saat penggunaan pertama.

### 7.4 Skills publik

```bash
npx skills add remotion-dev/skills
```

Pilih Claude Code dan scope yang sesuai. Untuk kandidat audio, unduh ke direktori sementara yang baru:

```bash
git clone https://github.com/Leonxlnx/earshot.git
git clone https://github.com/Clipwing/skills.git clipwing-skills
git clone https://github.com/ekcheungAI/foley-skill.git
```

Baca README masing-masing; salin folder skill aktual beserta file pendukung ke `~/.claude/skills/` (Windows: `$HOME\.claude\skills\`). Jangan menimpa skill lama. Clone saja bukan instalasi skill. Untuk Anthropic Skills gunakan repository bagian 3 dan pilih skill relevan. Untuk Openverse SFX gunakan instalasi lokal yang sudah ada; tidak ada URL asal terverifikasi. Custom skills tanpa padanan ditunda.

### 7.5 MCP

Setelah membaca dokumentasi dan menyetujui sumber paket:

```bash
claude mcp add playwright --scope user -- npx -y @playwright/mcp@latest
claude mcp add context7 --scope user -- npx -y @upstash/context7-mcp
```

Earshot: ikuti README resmi kandidat; jangan mengasumsikan nama executable atau extra package. Fetch MCP opsional mengikuti repository bagian 4. Blender MCP (hanya fase berikutnya): `claude mcp add blender --scope user -- uvx blender-mcp` serta addon Blender sesuai README. Unity dan Unreal MCP mengikuti dokumentasi editor masing-masing. Jangan aktifkan semua MCP tanpa kebutuhan.

### 7.6 Checklist instalasi

- [ ] Claude Code
- [ ] Git
- [ ] Node.js
- [ ] Python
- [ ] FFmpeg/ffprobe
- [ ] uv
- [ ] Pixelorama
- [ ] LibreSprite
- [ ] Tiled
- [ ] Remotion
- [ ] PixiJS
- [ ] PixiJS Filters
- [ ] GSAP
- [ ] Three.js
- [ ] Rough.js
- [ ] Motion Canvas
- [ ] Manim
- [ ] Matter.js
- [ ] Simplex Noise
- [ ] Sharp
- [ ] Pillow
- [ ] NumPy
- [ ] OpenCV
- [ ] SciPy
- [ ] Playwright
- [ ] Whisper
- [ ] Faster Whisper
- [ ] Librosa
- [ ] Pydub
- [ ] TypeScript
- [ ] Vite
- [ ] React
- [ ] Playwright MCP
- [ ] Context7 MCP
- [ ] Earshot MCP
- [ ] Fetch MCP
- [ ] Skill utama dan skill publik relevan
- [ ] Skill custom yang tersedia dicatat; yang tidak tersedia ditunda
- [ ] Lokasi workspace dan venv dicatat
- [ ] Blender/Unity/Unreal dan MCP terkait ditunda atau disetujui terpisah

Stop setelah instalasi. Tidak perlu menjalankan tes atau benchmark sekarang. Gunakan bagian 8 untuk memulai produksi pertama.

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

## 11. QA saat produksi

Bagian ini hanya referensi setelah menjalankan `/pixel-art-motion`, bukan bagian instalasi. Gunakan preview proyek aktual untuk memeriksa kualitas; benchmark terpisah tidak diwajibkan oleh README ini. SKILL.md tetap utuh dan dapat memiliki gate produksi sendiri.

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

Buat folder out terlebih dahulu. Untuk audio gunakan stem final yang sudah disinkronkan; jangan memotong narasi secara diam-diam. H.264 dapat sedikit mengubah warna pixel karena chroma subsampling; simpan master lossless jika dibutuhkan. Render panjang secara chunk/chapter, validasi frame sebelum resume. Video 10 menit pada 30 FPS = 18.000 frame; estimasi waktu dari preview proyek aktual.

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

README v1.1 — pembaruan katalog dependensi dan instalasi saja. README ini mengikuti SKILL.md pixel-art-motion yang tersedia. Remotion dan modul pendukung tambahan merupakan rekomendasi pengembangan, bukan bukti sudah terpasang. Link repository dan perintah instalasi belum diverifikasi live pada saat penyusunan; tidak ada instalasi atau benchmark yang dijalankan. Gunakan laporan Claude untuk mengetahui status aktual. Skill lama tetap dipertahankan.
