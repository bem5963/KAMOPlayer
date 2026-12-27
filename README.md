　
# Sopola　～ Sound interpolation Player ～

「素のまま」も「こだわりの音質調整」も、肩肘張らずに試せるポータブル音楽プレーヤー

インストール不要・レジストリ不使用のポータブルな音楽プレーヤーです。
WASAPI 出力や各種 DSP（出力レート上限、リサンプリング、語長削減／ノイズシェーピング、ディザ、リミッター等）を備えつつ、マウス中心のシンプルな操作で扱えます。

## ダウンロード・配置
- **Releases** から配布アーカイブをダウンロードし、任意のフォルダに展開して実行してください。
- フォルダ内のファイルのみで動作します（別途インストール不要）。
- アプリ終了時に同フォルダへ `playlist.txt` / `settings.json` が自動生成されます。

## 主な特徴
- **ポータブル構成**：レジストリ不使用。設定や終了時プレイリストを同フォルダで管理
- **対応フォーマット**：WAV / WAVE / FLAC / MP3 / AAC / M4A
- **出力・DSP**：WASAPI 排他／共有モード（BitPerfect 条件あり）、出力レート上限、リサンプリングフィルタ、語長削減／ノイズシェーピング、ディザ、リミッター、チャンネル変換、ノーマライズ
- **プレイリスト**：`.m3u8`（`#EXTM3U` / `#EXTINF`）/ `.txt` 対応
- **UI / 補助**：ミニモード、タスクトレイ格納、ローカル HTML ヘルプ（`help/index.html`）

## 使い方・注意点
- 基本操作はマウス前提です。詳細はアプリ内の **メニュー → ヘルプ** を参照してください。
- 出力レート上限・リサンプリング・語長削減の変更は、停止または次曲再生時に反映されます。
- BitPerfect 有効時はアプリ側の音量操作がバイパスされます。
- 再生中・一時停止中の曲は保護のため移動や削除ができません。

## 動作環境
- OS：Windows 10 以降
- CPU / メモリ / GPU：OS の最低動作条件（GPU を利用した制御は行っていません）

## 権利・再配布について
- ソースコードは公開していません。
- 本アプリおよび同梱のデータ（アイコン・画像素材等）を含む素材類の著作権は作者に帰属します。**無断転載・再配布・販売・改変再配布を禁止します。**
- 免責事項：本ソフトの利用によって生じた損害について、作者は一切の責任を負いません。サポートや更新は任意で行われ、仕様は予告なく変更される場合があります。

## クレジット・サードパーティ
- **PortAudio**（https://portaudio.com）  
  Copyright (c) 1999-2011 Ross Bencina and Phil Burk（MIT License 相当の条項に基づき利用）

## 更新履歴
■更新履歴
2026.12.27(Ver1.1.2)
- 音量バーの処理を修正しました
- リスト上のマウス操作を改善しました。

2026.12.27(Ver1.1.1)
- 一部のレイアウト調整を行いました。
- 一部ボタンの視認性を向上させました。

2026.12.27(Ver1.1.0)
- 名称を「Sopola」に変更しました。
- 表示言語を選択できるようになりました。（英語対応）
- Windowsの画面端に吸着できるようにしました。
- 多重起動を禁止しました。すでに起動している場合は前面表示されます。
- 表示内容・順番を統一しました。
- 再生エンジンの修正

2026.12.26(Ver.1.0.1)
- 一部ボタンの視認性を向上させました。

2026.12.25(V1.0.0)：初リリース

-----------------
　
# Sopola　～ Sound interpolation Player ～


A portable music player that lets you enjoy your music—whether in its original, unadulterated form or with carefully fine-tuned sound—without any complicated setup.

This is a portable music player that requires no installation and does not use the Windows Registry. It offers advanced features like WASAPI output and various DSP options (such as output rate limits, resampling, bit-depth reduction/noise shaping, dithering, and limiters), all while remaining simple to operate primarily via mouse.

## Download and Setup
- Download the distribution archive from the **Releases** section, extract it to a folder of your choice, and run the application.
- The program runs using only the files contained within its folder (no separate installation required).
- Upon exiting the application, `playlist.txt` and `settings.json` files will be automatically generated within the same folder.

## Key Features
- **Portable Design**: Does not use the Windows Registry; all settings and the current playlist are managed within the application's folder.
- **Supported Formats**: WAV / WAVE / FLAC / MP3 / AAC / M4A
- **Output & DSP**: WASAPI Exclusive/Shared modes (supports BitPerfect under specific conditions), output rate limits, resampling filters, bit-depth reduction/noise shaping, dithering, limiters, channel conversion, and normalization.
- **Playlists**: Supports `.m3u8` (`#EXTM3U` / `#EXTINF`) and `.txt` formats.
- **UI & Utilities**: Mini-mode, system tray integration, and local HTML-based help (`help/index.html`).

## Usage and Notes
- The interface is designed primarily for mouse-based operation. For further details, please refer to **Menu → Help** within the application.
- Changes to output rate limits, resampling, or bit-depth reduction settings will take effect when playback is stopped or when the next track begins.
- When "BitPerfect" mode is enabled, the application's internal volume control is bypassed.
- To prevent data issues, files that are currently playing or paused cannot be moved or deleted. ## System Requirements
- OS: Windows 10 or later
- CPU / Memory / GPU : Meets the minimum system requirements for the OS (no GPU-accelerated processing is used)

## Rights and Redistribution
- The source code is not publicly available.
- Copyright for this application and all included assets (such as icons and image files) belongs to the author. **Unauthorized reproduction, redistribution, sale, or modification and redistribution are strictly prohibited.**
- Disclaimer: The author assumes no responsibility for any damages arising from the use of this software. Support and updates are provided at the author's discretion, and specifications are subject to change without notice.

## Credits / Third-Party Components
- **PortAudio** (https://portaudio.com)
Copyright (c) 1999-2011 Ross Bencina and Phil Burk (used under terms equivalent to the MIT License)

## Changelog
Dec 27, 2026 (Ver 1.1.2)
- Fixed issues with the volume bar.
- Improved mouse interaction within lists.

Dec 27, 2026 (Ver 1.1.1)
- Adjusted certain layout elements.
- Improved the visibility of some buttons.
- 
Dec 27, 2026 (Ver. 1.1.0)
- Renamed to "Sopola."
- Added the option to select the display language (English supported).
- Added a feature to snap the window to the edges of the screen (on Windows).
- Prevented multiple instances from running simultaneously; if already running, the existing instance will be brought to the foreground.
- Standardized the content and order of displayed items.
- Updated the playback engine.

Dec 26, 2026 (Ver. 1.0.1)
- Improved the visibility of certain buttons.

Dec 25, 2026 (Ver. 1.0.0)
- Initial release
```[cite: 5, 6, 8, 9, 23]
