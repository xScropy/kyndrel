<p align="center"><img src="docs/banner.png" alt="Kyndrel: a video and music player that opens what mpv opens, on every screen"></p>

<p align="center">
  <a href="https://github.com/xScropy/kyndrel/releases/latest"><img src="https://img.shields.io/github/v/release/xScropy/kyndrel?style=flat-square&label=release" alt="Latest release"></a>
  <a href="https://github.com/xScropy/kyndrel/releases"><img src="https://img.shields.io/github/downloads/xScropy/kyndrel/total?style=flat-square" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-444?style=flat-square" alt="Platform: Windows, macOS, Linux, Android">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-444?style=flat-square" alt="License: GPL-3.0"></a>
  <a href="https://github.com/xScropy/kyndrel"><img src="https://img.shields.io/github/stars/xScropy/kyndrel?style=flat-square" alt="Stars"></a>
</p>

<p align="center">
  <a href="#install">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#keyboard">Shortcuts</a> ·
  <a href="#build">Build</a> ·
  <a href="README.ar.md">العربية</a>
</p>

# Kyndrel

mpv plays almost anything, but it expects you to like config files. Kyndrel puts its engine, **libmpv**, behind an interface you can use from the first minute, with the same app on your computer and your phone.

## Features

**Watch**
- Plays what mpv plays (MP4, MKV, AVI, WebM, HEVC, AV1, 10-bit, HDR10, HLS, DASH…) with hardware decoding.
- Volume boost up to **500 %**, a 10-band equaliser, night mode and stereo downmix that keeps the dialogue.
- Speed with pitch correction, chapters, A-B loop, frame stepping, zoom and rotate.
- A sleep timer that can stop at the end of the episode.

**Watch together**
- Start a room, send the invite, and play, pause and seeking stay in step for everyone, with a chat.

**Subtitles that just work**
- `Film.en.srt` next to the video loads by itself. Image subtitles (PGS, VobSub) work too.
- Search online, show two languages at once, fix the timing and style them with a live preview.
- Old encodings such as Windows-1256 show correctly.
- Translate to another language through Claude, DeepL or Google.

**A library, not a file dialog**
- Continue watching, recently added, folders with thumbnails, and what is new.
- Songs, albums and artists, with a music player and a mini player.
- Opening an episode queues the rest of its season.

**Everything else**
- Network streams, WebDAV shares, downloads via yt-dlp, and casting to Chromecast and DLNA (beta).
- Picture-in-picture, media keys and the system's media controls.
- Every shortcut can be changed. Lua and JavaScript mpv scripts run as they are.
- English and Arabic, keyboard and screen-reader accessible.

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.png" alt="Home on a computer">
</p>

<p align="center">
  <img src="docs/screenshots/phone-home.png" alt="Home on a phone" width="250">
  <img src="docs/screenshots/phone-videos.png" alt="A folder of videos" width="250">
  <img src="docs/screenshots/phone-music.png" alt="Songs" width="250">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/subtitles-panel.png" alt="Subtitles and audio, over a test clip"><br><sub>Subtitles and audio, over a test clip</sub></td>
    <td width="50%"><img src="docs/screenshots/settings.png" alt="Settings"><br><sub>Settings</sub></td>
  </tr>
</table>

## Install

Download the file for your system from the [latest release](https://github.com/xScropy/kyndrel/releases/latest):

| System | File |
|---|---|
| **Windows** 64-bit | `windows-x64-setup.exe` |
| **macOS** | `macos-universal.dmg` |
| **Debian 12+, Ubuntu 23.04+** | `amd64.deb` |
| **Other Linux** | `x86_64.AppImage` |
| **Android 7+** | `android-arm64-v8a.apk` for most phones, or `android-universal.apk` if unsure |

More detail in [packaging](docs/packaging.md) and [Android](docs/android.md).

## Keyboard

Every shortcut can be changed in Settings › Shortcuts.

| Key | Action | Key | Action |
|---|---|---|---|
| Space | Play / pause | ← / → | Seek by the skip length |
| ↑ / ↓ | Volume | M | Mute |
| F, double-click | Full screen | Esc | Close panel / leave full screen |
| [ / ] | Slower / faster | S | Subtitles & audio |
| N / P | Next / previous in queue | Q | Queue |
| PgDn / PgUp | Next / previous chapter | L | A-B loop |
| . / , | Next / previous frame | I | Picture in picture |
| Ctrl+O | Open file | Ctrl+V | Open pasted path or URL |
| Ctrl+N | Open network stream | Ctrl+E | Effects |
| Ctrl+I | Media info | Ctrl+S | Screenshot |
| Ctrl+, | Settings | Tab | Move between controls |

Mouse: click to play/pause, scroll to change volume, right-click for a menu.
Touch: tap to show the controls, drag sideways to seek.

## Build

Requires Flutter 3.50 (stable).

```sh
flutter pub get
flutter run -d windows            # or -d linux / -d macos / an Android device
flutter run -d linux -- <file>    # open a file on start
flutter run -d linux -- --diagnostics <file>   # decoder stats overlay
```

Linux needs libmpv, SQLite and the desktop toolchain:

```sh
sudo apt install libmpv-dev libsqlite3-dev clang cmake ninja-build pkg-config libgtk-3-dev
```

Android needs the Android SDK and JDK 21; `flutter build apk --release
--split-per-abi` makes one APK per processor type.

Optional API keys (Settings): OpenSubtitles for subtitle search, TMDB for
titles and posters, and Claude or DeepL for subtitle translation.

## Checks

```sh
flutter analyze
flutter test                                   # unit, widget and golden tests
scripts/make_test_media.sh                     # needs ffmpeg, python3-pil
flutter test -t engine --run-skipped test/engine   # against the real libmpv
```

CI runs all of these, builds Windows and macOS, and packages every
platform when `packaging/` changes. More docs:
[performance](docs/performance.md), [test matrix](docs/test-matrix.md),
[accessibility](docs/accessibility.md),
[localisation](docs/localisation.md),
[mpv properties used](docs/mpv-properties.md).

## Troubleshooting

- **Logs.** Settings › About › View log shows the app log, including mpv's
  warnings and errors. The files are `logs/kyndrel.log` (plus
  `kyndrel.1.log`) in the app's data folder:
  - `%APPDATA%\dev.kyndrel\kyndrel` on Windows
  - `~/Library/Containers/dev.kyndrel.kyndrel/Data/Library/Application Support/dev.kyndrel.kyndrel`
    on macOS (the app is sandboxed)
  - `~/.local/share/dev.kyndrel.kyndrel` on Linux
- **Crashes.** After a crash, Kyndrel offers to open a GitHub issue with
  the version, your OS and the end of the log filled in. Nothing is sent
  unless you submit it, and you can turn the offer off in Settings ›
  Advanced.
- **"Can't play this file".** The error screen shows mpv's reason and has
  a button to copy the log.

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/xScropy/kyndrel/issues). For code, open a pull request that does one thing and says how you tested it.

If this is useful to you, a star helps other people find it.

## Licence

Kyndrel is licensed under the **GNU GPL v3.0** (see [LICENSE](LICENSE)).
GPL-3.0 is compatible with both GPL and LGPL builds of libmpv/FFmpeg.
Bundled third-party components and their licences are listed in
[ATTRIBUTION.md](ATTRIBUTION.md).
