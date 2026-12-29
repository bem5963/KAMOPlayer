[日本語](./README.md) | **English**

# Sopola ~ Sound Interpolation player ~

**Portable Audio Player for Windows**

> A portable music player that lets you explore both "pristine, unadulterated" playback and "custom-tailored" sound quality with ease.

Sopola is a lightweight, local Windows music player that requires no installation and makes no changes to your system registry.  
It supports **WASAPI Exclusive Mode (bit-perfect playback)** to hear the original audio as intended, while letting you easily experiment with DSP features—such as resampling, word-length reduction, noise shaping, dithering, and limiting—through a simple, mouse-driven interface.

---

## Download & Setup

1. Download the release archive from [Releases](../../releases).
2. Extract it to any folder and run `Sopola.exe` (no installation required).
3. The app is completely self-contained within its folder and does not use the Windows registry.

> **Important Note on Placement**  
> Settings and playlists are saved in the same folder as `Sopola.exe`. Please avoid placing it in restricted directories such as `Program Files`.

The following files are automatically generated in the same folder during use or upon exit:
- `settings.json`: Application settings
- `playlist.txt`: Saved playlist from the previous session (used when session restore is enabled)
- `exclusive_log.txt`: Diagnostic log created if WASAPI Exclusive Mode fails to open

---

## Key Features

- **Lightweight, Portable Design**
  - No installation or registry modifications required; everything stays inside the application folder.
- **Supported Audio Formats**
  - `WAV` / `WAVE` / `FLAC` / `MP3` / `AAC` / `M4A`
- **Audio Output & DSP**
  - **Output:** WASAPI Exclusive Mode (with BitPerfect detection), WASAPI Shared Mode, and DirectSound.
  - **DSP:** Output rate limits, resampling filters (SWR-style, FIR, sinc, interpolation, etc.), word-length reduction / noise shaping, dithering, ReplayGain normalization (FLAC / MP3 / M4A), channel conversion, and a limiter.
  - **Presets & Lock:** Built-in configuration presets and automatic output/DSP locking during playback.
- **Playlists & Local-First Design**
  - Supports up to 500 tracks in `.m3u8` (`#EXTM3U` / `#EXTINF`, relative path support) and `.txt` formats.
  - Track metadata and cover art are read exclusively from local files (no online lookup).
- **Intuitive UI**
  - Dark mode, Japanese/English UI switching, window-edge snapping, mini mode, and minimizing to the system tray.
  - Includes offline local HTML help documentation (`help/index.html`).

---

## Usage & Notes

- **Controls:** Designed for intuitive mouse operation (left-click to select, double-click to play, right-click for the list editing menu). For details, go to **MENU → Help** inside the app.
- **When Changes Apply:** Output and DSP changes take effect on the **next playback after stopping** (locked while playing or paused). Display language, dark mode, and repeat can be changed during playback.
- **Volume in BitPerfect Mode:** Volume is **fixed at 100%** and in-app volume adjustment is disabled (mute remains available). Please lower your amplifier or speaker volume before starting playback.
- **Track Protection:** Tracks that are currently playing or paused cannot be reordered or deleted.

---

## System Requirements

- **OS:** Windows 10 or later
- **CPU / Memory:** Meets the minimum requirements of the OS
- **GPU:** Not used

---

## Rights & Redistribution

- The source code for this application is not publicly available.
- Copyright for the application and all bundled assets (including icons and images) belongs, in principle, to the author.
- Unauthorized reproduction, redistribution, sale, or modification and redistribution are prohibited.
- **Disclaimer:** The author assumes no responsibility for any damages arising from the use of this software. Support and updates are provided at the author's discretion, and specifications may change without prior notice.

---

## Credits & Third-Party Libraries

- **PortAudio** (https://portaudio.com)  
  Copyright (c) 1999–2011 Ross Bencina and Phil Burk  
  Used under the MIT License.

---

## Update History

### 2026.12.29 (Ver 1.2.0)
- Updated the playback engine.
- Optimized filters.

### 2026.12.27 (Ver 1.1.3)
- Added error messages related to audio devices.
- Fixed some display issues for normalization.
- Moved or deleted tracks are now displayed as "Unknown" and skipped during auto-advance.
- Adjusted the playlist limit to support up to 500 files in total.
- Improved filter accuracy.

### 2026.12.27 (Ver 1.1.2)
- Fixed issues with the volume bar.
- Improved mouse interaction within lists.

### 2026.12.27 (Ver 1.1.1)
- Adjusted certain layout elements.
- Improved the visibility of some buttons.

### 2026.12.27 (Ver 1.1.0)
- Renamed to "Sopola."
- Added display language selection (English supported).
- Added window-edge snapping (Windows).
- Prevented multiple instances (brings the existing window to the front).
- Standardized the content and order of displayed items.
- Updated the playback engine.

### 2026.12.26 (Ver 1.0.1)
- Improved the visibility of some buttons.

### 2026.12.25 (Ver 1.0.0)
- Initial release
