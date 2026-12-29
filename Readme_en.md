[日本語](./README.md) | **English**

# Sopola

**Portable Audio Player for Windows**

> A portable music player that lets you explore both "pristine, unadulterated" playback and "custom-tailored" sound quality with ease[cite: 7].

Sopola is a lightweight, local Windows music player that requires no installation and makes no changes to your system registry[cite: 7, 8].  
It supports **WASAPI Exclusive Mode (bit-perfect playback)** to hear the original audio as intended, while letting you easily experiment with DSP features—such as resampling, word-length reduction, noise shaping, dithering, and limiting—through a simple, mouse-driven interface[cite: 1, 2, 7, 8].

---

## Download & Setup

1. Download the release archive from [Releases](../../releases).
2. Extract it to any folder and run `Sopola.exe` (no installation required)[cite: 7, 8].
3. The app is completely self-contained within its folder and does not use the Windows registry[cite: 7, 8].

> **Important Note on Placement**  
> Settings and playlists are saved in the same folder as `Sopola.exe`. Please avoid placing it in restricted directories such as `Program Files`[cite: 3].

The following files are automatically generated in the same folder during use or upon exit[cite: 2, 7, 8]:
- `settings.json`: Application settings[cite: 7, 8]
- `playlist.txt`: Saved playlist from the previous session (used when session restore is enabled)[cite: 7, 8]
- `exclusive_log.txt`: Diagnostic log created if WASAPI Exclusive Mode fails to open[cite: 2, 3]

---

## Key Features

- **Lightweight, Portable Design**
  - No installation or registry modifications required; everything stays inside the application folder[cite: 7, 8].
- **Supported Audio Formats**
  - `WAV` / `WAVE` / `FLAC` / `MP3` / `AAC` / `M4A`[cite: 4, 7]
- **Audio Output & DSP**
  - **Output:** WASAPI Exclusive Mode (with BitPerfect detection), WASAPI Shared Mode, and DirectSound[cite: 2, 4, 6].
  - **DSP:** Output rate limits, resampling filters (SWR-style, FIR, sinc, interpolation, etc.), word-length reduction / noise shaping, dithering, ReplayGain normalization (FLAC / MP3 / M4A), channel conversion, and a limiter[cite: 1, 4, 6].
  - **Presets & Lock:** Built-in configuration presets and automatic output/DSP locking during playback[cite: 2, 4, 6].
- **Playlists & Local-First Design**
  - Supports up to 500 tracks in `.m3u8` (`#EXTM3U` / `#EXTINF`, relative path support) and `.txt` formats[cite: 4, 5, 7, 8].
  - Track metadata and cover art are read exclusively from local files (no online lookup)[cite: 3, 4, 5].
- **Intuitive UI**
  - Dark mode, Japanese/English UI switching, window-edge snapping, mini mode, and minimizing to the system tray[cite: 4, 5, 7, 8].
  - Includes offline local HTML help documentation (`help/index.html`)[cite: 4, 7, 8].

---

## Usage & Notes

- **Controls:** Designed for intuitive mouse operation (left-click to select, double-click to play, right-click for the list editing menu). For details, go to **MENU → Help** inside the app[cite: 5, 7, 8].
- **When Changes Apply:** Output and DSP changes take effect on the **next playback after stopping** (locked while playing or paused). Display language, dark mode, and repeat can be changed during playback[cite: 2, 6].
- **Volume in BitPerfect Mode:** Volume is **fixed at 100%** and in-app volume adjustment is disabled (mute remains available). Please lower your amplifier or speaker volume before starting playback[cite: 2, 3].
- **Track Protection:** Tracks that are currently playing or paused cannot be reordered or deleted[cite: 3, 5, 7, 8].

---

## System Requirements

- **OS:** Windows 10 or later[cite: 7, 8]
- **CPU / Memory:** Meets the minimum requirements of the OS[cite: 7, 8]
- **GPU:** Not used[cite: 7, 8]

---

## Rights & Redistribution

- The source code for this application is not publicly available[cite: 7, 8].
- Copyright for the application and all bundled assets (including icons and images) belongs, in principle, to the author[cite: 7, 8].
- Unauthorized reproduction, redistribution, sale, or modification and redistribution are prohibited[cite: 7, 8].
- **Disclaimer:** The author assumes no responsibility for any damages arising from the use of this software. Support and updates are provided at the author's discretion, and specifications may change without prior notice[cite: 7, 8].

---

## Credits & Third-Party Libraries

- **PortAudio** (https://portaudio.com)  
  Copyright (c) 1999–2011 Ross Bencina and Phil Burk  
  Used under the MIT License[cite: 7, 8].

---

## Update History

### 2026.12.29 (Ver 1.2.0)
- Updated the playback engine[cite: 8].
- Optimized filters[cite: 8].

### 2026.12.27 (Ver 1.1.3)
- Added error messages related to audio devices[cite: 8].
- Fixed some display issues for normalization[cite: 8].
- Moved or deleted tracks are now displayed as "Unknown" and skipped during auto-advance[cite: 5, 8].
- Adjusted the playlist limit to support up to 500 files in total[cite: 5, 8].
- Improved filter accuracy[cite: 8].

### 2026.12.27 (Ver 1.1.2)
- Fixed issues with the volume bar[cite: 7, 8].
- Improved mouse interaction within lists[cite: 7, 8].

### 2026.12.27 (Ver 1.1.1)
- Adjusted certain layout elements[cite: 7, 8].
- Improved the visibility of some buttons[cite: 7, 8].

### 2026.12.27 (Ver 1.1.0)
- Renamed to "Sopola."[cite: 7, 8]
- Added display language selection (English supported)[cite: 7, 8].
- Added window-edge snapping (Windows)[cite: 7, 8].
- Prevented multiple instances (brings the existing window to the front)[cite: 7, 8].
- Standardized the content and order of displayed items[cite: 7, 8].
- Updated the playback engine[cite: 7, 8].

### 2026.12.26 (Ver 1.0.1)
- Improved the visibility of some buttons[cite: 7, 8].

### 2026.12.25 (Ver 1.0.0)
- Initial release[cite: 7, 8]