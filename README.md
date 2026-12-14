# PRISM

A local music player and Japanese lyric study app for Android and Windows, with direct local Wi-Fi sync between both.

---

## Features

### Audio & Playback
- Lossless and lossy format support: FLAC, ALAC, WAV, AIFF, OPUS, M4A, MP3, OGG
- Gapless playback, playback speed control, A-B loop, and ReplayGain / LUFS loudness normalization
- Parametric EQ, AutoEQ headphone profiles, and per-device audio profiles (automatically switches EQ and volume limits per headphones/DAC)
- Custom native C++ audio & DSP engine on Android with crossfeed, vocal cut, and direct output routing
- Real-time waveform seekbars (wave & ribbon styles), plus spectrum and oscilloscope visualizers on PC

### Lyrics & Japanese Study
- Synced lyrics with **Original**, **Furigana**, **Kanji** (hides kanji you dont know and removes furigana), **Romaji**, and **English** modes
- Multi-singer line support with per-singer colors, optional tinted lyric text, and a flowing rainbow gradient for "all" singer lines
- Tap any word for instant offline dictionary lookup and sentence breakdown, with optional Gemini AI translation, kanji restoration, and lyric timing
- **Renshuu sync**: two-way kanji sync with mastery filtering, one-tap vocab pushing from lyrics, and per-song kanji coverage percentages
- Built-in tap-to-sync lyric timer, lyric offset controls, and manual lyric editing
- **Karaoke & Duet Mode (Android)**: live vocal cut, upcoming line/singer preview, and optional AI duet splitting for two singers

### Library, Playlists & YouTube
- Fast local folder scanning with MediaStore sync, embedded-first album art, and built-in tag editing
- Favorites, custom playlists, full queue management (reorder, play next, clear upcoming, save queue as playlist)
- YouTube playlist import and offline audio download

### Local Wi-Fi Sync & Listening Stats
- Direct LAN sync between PRISM PC and PRISM Phone using a 6-digit PIN (no cloud or account required)
- Syncs favorites, playlists, known kanji, lyric edits/offsets, and combined listening stats
- One-tap transfer of missing PC tracks straight to your phone
- Combined listening stats across PC and Phone (All Time, 30 Days, 7 Days) with top tracks, artists, albums, hours listened, and shareable PNG stats cards

### Visuals & Extras
- **Android**: dynamic 3D prism and album-art backgrounds with blur/saturation sliders, customizable home screen widgets, and backup/restore
- **Windows PC**: floating mini-player, system tray & global media hotkeys, Discord Rich Presence, and built-in GitHub release checker

---

## Installation

1. Go to **Releases** and download the latest package:
   - **Android**: `PRISM.apk`
   - **Windows**: `PRISM-PC.zip` (extract and run `PRISM.exe`)
2. Point PRISM to your music folder(s).
3. *(Optional)* Add a **Gemini API key** in Settings for AI lyric translation/timing/duet splits, or a **Renshuu API key** for kanji and vocab sync.

---

## Local Wi-Fi Sync Setup

1. Connect your PC and phone to the same Wi-Fi network.
2. Open **Settings > Wi-Fi Sync** on PRISM PC and start the sync server to get a 6-digit PIN.
3. Open **Settings > Wi-Fi Sync** on PRISM Phone, select your PC (or enter its LAN IP), enter the PIN, and tap **Sync**.
