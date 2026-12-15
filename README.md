<h1 align="center">Hi, I'm sui 👋</h1>

<p align="center">
  <b>Product-minded software engineer — from signal processing to shipped desktop apps.</b><br>
  I turn my own everyday frustrations into tools that are fast, safe, and pleasant to use.<br>
  📍 Kanagawa, Japan
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/C%23_/_.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C# / .NET 8">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/WebGPU_/_wgpu-005A9C?style=flat-square&logo=webgpu&logoColor=white" alt="WebGPU / wgpu">
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

---

## 🧭 What I bring

- **I ship complete products, not prototypes.** My Windows apps come with downloadable releases (a single exe or zip, no installer or runtime needed), CI builds on GitHub Actions, and docs written for non-engineers.
- **I pick the right tool for the job.** Rust where latency and a GC-free render loop matter, C# / WPF where rich Windows UI matters, the browser where zero-install reach matters — and I write down *why* ([example](https://github.com/sui-sfc/Lucid/blob/main/docs/ARCHITECTURE.md)).
- **I design for safety and trust.** Tools that touch people's files default to dry-run, never overwrite, and keep an undo journal for every operation.
- **I'm comfortable going deep.** STFT, harmonic–percussive source separation, Viterbi decoding, chord and tempo estimation, a 2A03 APU emulator, HDR multi-pass GPU rendering, and on-device ML inference — all implemented and shipped in my own projects.
- **I test what I build.** ~200 automated tests across the Rust and .NET projects (xUnit / `cargo test`), run in CI.
- **I use LLMs pragmatically.** Integrations that auto-detect OpenAI-compatible, Anthropic, and local (Ollama / LM Studio / llama.cpp) endpoints, with graceful offline fallbacks so the app never depends on them.

---

## 🚀 Featured projects

### 🌌 [Lucid](https://github.com/sui-sfc/Lucid) — audio visualizer that *reads ahead*
`Rust` `wgpu / WGSL` `winit` `cpal` `symphonia` `realfft` `LLM`

<a href="https://youtu.be/WdiJ_4d7Z2I"><img src="https://img.youtube.com/vi/WdiJ_4d7Z2I/hqdefault.jpg" width="420" alt="Lucid demo video" align="right"></a>

Most visualizers only react to the FFT of the current frame. Lucid **analyzes the whole song before playback** — tempo, beats, time signature, key, extended chords, modulations, song structure and lyric mood — and compiles a *Visual Score* so it can build tension before the chorus and explode exactly on the downbeat.

- **Music analysis engine** (`lucid-core`, GPU-independent): STFT, HPSS source separation, onset & percussion classification, tempo/beat with double-time correction for fast anisong, key & 7th/sus4/dim chord estimation, common-progression detection, structure segmentation
- **Lyrics → motion**: LRC / enhanced-LRC parser, ~1,000-word offline mood & motif dictionary, per-line emotion and motion that drive 3D wireframe animations
- **Rendering**: wgpu HDR multi-pass pipeline (2-stage pyramid bloom, chromatic aberration, glitch), custom WGSL shaders, GPU-drawn holographic UI, Japanese text via glyphon/cosmic-text
- **Optional LLM storyboarding** that generates free-form 3D shapes from control points via Catmull-Rom splines + symmetry / lathe / radial / extrude modifiers — playback starts instantly and the AI result is hot-swapped in when ready
- Single `.exe`, Rust 2024 edition, 46 tests, Windows CI & tag-driven releases

<br clear="right">

### 📷 [PhotoExplorer](https://github.com/sui-sfc/PhotoExplorer) — EXIF-driven photo organizer
`C#` `.NET 8` `WPF` `SQLite` `xUnit`

Sorts JPEG / HEIC / RAW (CR3, NEF, ARW, RAF, ORF, RW2, DNG…) and video into folder trees from a template like `{yyyy}/{mm}/{camera}`.

- **Dry-run first, no overwrites, full undo journal** — even an interrupted run from days ago can be rolled back with one click
- Hash-based duplicate finder with thumbnails, filterable library (camera / lens / place / rating), statistics dashboard
- Detects SD cards and cameras / phones over **PTP / MTP** and imports only new shots; tray-resident auto-import
- Idempotent by design: point it at the same SD card every time and nothing is duplicated
- Clean Core / UI / Tests split, 69 tests, CI on GitHub Actions

### 🎧 [MusicExplorer](https://github.com/sui-sfc/MusicExplorer) — library manager for audiophiles
`C#` `.NET 8` `WPF` `ATL` `NAudio` `MediaDevices` `SQLite`

The music counterpart to PhotoExplorer, built on the same safety-first architecture but for a much messier domain.

- Reads **DSD (DSF/DFF), hi-res & lossless (FLAC, ALAC, WavPack, APE, TAK…) and lossy** formats with no external tools
- Carries cover art, lyrics (`.lrc` / SYLT → `.lrc` export), CUE sheets, EAC/XLD rip logs and booklets along — and rewrites `FILE` lines inside `.cue` when tracks are renamed
- **DAP sync over MTP** across internal + microSD storage: transfer-state highlighting, capacity simulation & auto-distribution, per-device cover-art optimization, `.m3u8` path rewriting
- Metadata tooling: credits from **MusicBrainz / VocaDB**, name-variant unification, mojibake (Shift-JIS) repair, **EBU R128 ReplayGain**, lyrics from LRCLIB — all previewable and undoable
- 80 tests, CI on GitHub Actions; the largest codebase here (~27k lines)

### 🎮 [FC Music Player](https://github.com/sui-sfc/FC-music-player) — any song, rendered as 8-bit NES audio in real time
`JavaScript` `Web Audio / AudioWorklet` `ONNX Runtime Web (WebGPU)` `Node.js`

Feeds ordinary music (files, mic, or a shared browser tab) through an analysis driver that writes real `$4000–$400F` registers to a **from-scratch 2A03 APU emulator**.

- Vocal tracking via stereo mid extraction + harmonic salience, smoothed with a **look-ahead Viterbi** decoder; real pitch bends written to the 11-bit period register
- Chord recognition (36 chords) with sequence-level decoding, tempo estimation by autocorrelation, and scene detection (verse / chorus) that changes the arrangement
- Optional on-device AI — **Demucs** (source separation), **RMVPE** (pitch), **Basic Pitch** (notes) — on ONNX Runtime with WebGPU acceleration
- All DSP runs inside an AudioWorklet so it never stutters in a background tab

### 🐕 [AwakeDog](https://github.com/sui-sfc/AwakeDog) — keep the PC awake only when it matters
`Rust` `Win32 API (windows-sys)`

A tray utility that prevents sleep only while chosen apps (Blender, OBS, ffmpeg…) are running, and posts heartbeat notifications to a Discord webhook.
Written directly against Win32 — no UI framework, tiny binary, SHA-256 checksums published with every release.

**Also:** [kabu-view](https://github.com/sui-sfc/kabu-view) — an offline-capable PWA stock tracker (target-share math, budget simulation, Service Worker caching).

---

## 🛠 Tech stack

| Area | Tools |
|---|---|
| **Languages** | Rust · C# · JavaScript · Python · SQL |
| **Desktop / UI** | WPF (.NET 8, WPF-UI) · winit · Win32 API · PWA |
| **Graphics** | wgpu / WebGPU · WGSL shaders · HDR post-processing |
| **Audio / DSP** | symphonia · cpal (WASAPI) · Web Audio / AudioWorklet · FFT / STFT · HPSS · Viterbi · NAudio |
| **ML / AI** | ONNX Runtime (Web / Node, WebGPU) · Demucs · RMVPE · Basic Pitch · CUDA / CuPy · LLM APIs (OpenAI-compatible, Anthropic, Ollama) |
| **Data** | SQLite · JSON journaling · MusicBrainz / VocaDB / LRCLIB APIs |
| **Delivery** | GitHub Actions CI · tag-driven releases · cross-compilation (Linux → Windows) · xUnit · `cargo test` |

## 🔍 How I work

1. **Start from a real pain point** — mine, or the user's — and write the README before the code.
2. **Make destructive actions reversible.** Preview, confirm, journal, undo.
3. **Document decisions, not just usage.** Architecture notes explain trade-offs and rejected alternatives.
4. **Measure by ear and eye.** For audio and visuals, I A/B-test parameters and record which ones won and why.
5. **Ship it.** CI builds, release artifacts, and docs a non-developer can follow.

## ⚡ Off the clock

- 📷 Photography — Sony α7R V, RICOH GR IIIx, Leica M2 / M3 (the reason PhotoExplorer exists)
- 🎵 Anisong live shows & hi-res audio (the reason MusicExplorer, Lucid and FC Music Player exist)
- ⌚ Mechanical watches · ⛳ Left-handed golf

---

<details>
<summary><b>🇯🇵 日本語での自己紹介</b></summary>

神奈川在住のソフトウェアエンジニアです。自分の困りごとを起点に、**設計・実装・テスト・CI・リリース・ドキュメントまで一人で完結させて**ツールを作っています。

- **Lucid**（Rust / wgpu）: 曲全体を事前解析し、サビ前の「溜め」やサビ頭の「爆発」を先読みで演出するオーディオビジュアライザー。音楽解析エンジンから HDR 描画、LLM 連携まで自作
- **PhotoExplorer / MusicExplorer**（C# / .NET 8 / WPF）: 写真・音楽ライブラリを EXIF やタグで安全に自動整理。DRY_RUN・上書き禁止・全操作 Undo を徹底
- **FC Music Player**（JavaScript / Web Audio / ONNX Runtime Web）: 普通の曲をファミコン音源にリアルタイム変換。2A03 APU エミュレーターと信号処理を自前実装
- **AwakeDog**（Rust / Win32）: 指定アプリ起動中だけスリープを防止し Discord に通知する常駐ツール

「なぜその技術を選んだか」を設計ドキュメントに残し、テストと CI で品質を担保するスタイルで開発しています。

</details>

## 📊 Stats

<p>
  <a href="https://github.com/sui-sfc/github-readme-stats"><img height="165" src="https://github-readme-stats.vercel.app/api?username=sui-sfc&theme=vue-dark&show_icons=true&hide_border=true" alt="sui's GitHub stats"></a>
  <a href="https://github.com/sui-sfc/github-readme-stats"><img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sui-sfc&theme=vue-dark&layout=compact&hide_border=true" alt="Top languages"></a>
</p>
