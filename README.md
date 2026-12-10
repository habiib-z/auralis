<div align="center">

<img src="docs/assets/logo.svg" width="110" alt="Auralis logo" />

# Auralis

**A local-first, offline Android music player.**
Private by design. Beautiful by default. English & Persian.

Kotlin · Jetpack Compose · Media3 · Room · Hilt

[![Release](https://img.shields.io/github/v/release/habiib-z/auralis?style=flat-square&color=7C5CFF&label=release)](https://github.com/habiib-z/auralis/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/habiib-z/auralis/android.yml?style=flat-square&label=CI&color=43D98B)](https://github.com/habiib-z/auralis/actions/workflows/android.yml)
[![License](https://img.shields.io/github/license/habiib-z/auralis?style=flat-square&color=32D6E0)](LICENSE)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20%7C%20API%2026%2B-2979FF?style=flat-square&logo=android)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0-9B6BFF?style=flat-square&logo=kotlin)](https://kotlinlang.org)
[![Stars](https://img.shields.io/github/stars/habiib-z/auralis?style=flat-square&color=FF6FB5)](https://github.com/habiib-z/auralis/stargazers)

[Download APK](https://github.com/habiib-z/auralis/releases/latest) · [Releases](https://github.com/habiib-z/auralis/releases) · [Website](https://habiib-z.github.io/auralis/) · [Report Bug](https://github.com/habiib-z/auralis/issues) · [فارسی](README.fa.md)

<img src="docs/assets/banner.png" alt="Auralis banner" width="100%" />

</div>

---

Auralis is a fully offline music player for Android. It scans the music that
already lives on your device and gives it a modern, fluid interface — synced
lyrics, a real equalizer, smart playlists, listening statistics and seven
complete design systems. No account. No analytics. No uploads. Your library
never leaves your phone.

The interface ships in **English and Persian** with full RTL layout, and the
Persian UI is rendered with the bundled **Vazirmatn** typeface — not a
system-font fallback.

## Screenshots

<div align="center">

| Now Playing | Library |
| :---: | :---: |
| <img src="docs/assets/shot-nowplaying.png" width="270" alt="Now Playing screen" /> | <img src="docs/assets/shot-library.png" width="270" alt="Library screen" /> |
| **Lyrics** | **Listening Stats** |
| <img src="docs/assets/shot-lyrics.png" width="270" alt="Lyrics screen" /> | <img src="docs/assets/shot-stats.png" width="270" alt="Stats screen" /> |

<sub>Stylized UI renders that follow Auralis' real design tokens — replace them with your own device screenshots any time.</sub>

</div>

## Features

### Offline by design

No account, no analytics, no background upload. Your library, statistics and
settings never leave the device. The only optional network call is the lyrics
lookup you explicitly enable.

### Seven design systems, switchable live

Every theme is a complete visual identity — its own colors, corner language,
typography and motion personality. Switching repaints the whole app instantly,
no restart:

| Theme | Vibe | Signature accent |
| :--- | :--- | :---: |
| **Aurora** *(default)* | Vivid blue · black & white | follows accent picker |
| **Luxury Gold** | Black marble · champagne · serif | ![D9B45B](https://img.shields.io/badge/D9B45B-D9B45B?style=flat-square) |
| **Scandinavian** | Paper · sage · calm | ![52796F](https://img.shields.io/badge/52796F-52796F?style=flat-square) |
| **Dynamic** | Material You · follows wallpaper | ![6C8DFF](https://img.shields.io/badge/6C8DFF-6C8DFF?style=flat-square) |
| **Soft UI** | Pillowy neumorphic calm | ![7C9AFF](https://img.shields.io/badge/7C9AFF-7C9AFF?style=flat-square) |
| **AMOLED** | Pure black · zero noise | follows accent picker |
| **Experimental** | Deep-space glass · gradients | ![7C3AED](https://img.shields.io/badge/7C3AED-7C3AED?style=flat-square) |

On top of that, pick any accent you like:

`#2979FF` Blue · `#9B6BFF` Purple · `#7C5CFF` Violet · `#32D6E0` Cyan · `#FF6FB5` Pink · `#FF9E7A` Peach · `#43D98B` Green · `#FFA23A` Orange · or a fully custom color.

### Playback engine

- **Media3 / ExoPlayer** foreground service with `mediaPlayback` type
- Media-session controls, lock-screen and notification artwork
- **Quick Settings tile** for play / pause
- **Three home-screen widgets**: compact, medium and large
- Sleep timer and **A–B loop**
- Playback speed, hold-to-seek, waveform seekbar

### Lyrics

- Embedded lyrics: **ID3v2 USLT** and **FLAC Vorbis comments**
- Local **`.lrc`** files, side-car or embedded
- Optional online lookup from **lrclib.net** (explicitly user-enabled)
- Synced line highlighting, translation line, floating lyrics view
- Built-in lyrics editor and share-as-image sheet
- Full **Persian font support**

### Library & organization

- Fast **MediaStore** scanner with folder exclusions and automatic rescan
- Playlists, **smart playlists** with a rule editor, albums, artists, genres, moods
- Folder browser
- **Tag editor** for title / artist / album / artwork
- **Multi-select**: long-press to select many tracks, then play, shuffle, queue,
  add to playlist, favorite, share or delete them all at once
- Fuzzy, accent-insensitive search (works with Persian text too)

### Statistics

- Full listening history
- Per-day listening charts
- **Year-in-review** ("Wrapped") screen

### Audio controls

- **Equalizer** with presets
- Bass & treble boost, channel balance
- Loudness normalization
- Real-time **visualizer** (permission is requested only when you enable it)

### Extras

- **Ringtone cutter** — trim any track into a ringtone
- **Backup & restore** to a single file, optionally encrypted with a
  passphrase (PBKDF2-HMAC-SHA256 + AES-GCM)
- **Drive mode** — a simplified, glanceable player for the car
- App shortcuts, Material You dynamic color, edge-to-edge UI

## Download

Grab the latest APK from the [**Releases**](https://github.com/habiib-z/auralis/releases) page:

| | |
| :--- | :--- |
| Latest release | [v1.0.0](https://github.com/habiib-z/auralis/releases/latest) |
| Min Android | 8.0 (API 26) |
| Target Android | 15 (API 35) |
| APK size | ~4 MB (R8 + resource shrinking) |
| Package | `com.auralis.player` |

> The release APK is signed with the developer's keystore. When installing,
> Android will ask you to allow installs from your browser — this is normal
> for sideloaded apps.

## Build from source

Requirements: **JDK 17** and the **Android SDK** (API 35).

```bash
git clone https://github.com/habiib-z/auralis.git
cd auralis
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew assembleDebug
```

Run the unit test suite and lint:

```bash
./gradlew test lintDebug
```

Every push to `main` runs the GitHub Actions workflow
([`.github/workflows/android.yml`](.github/workflows/android.yml)):
unit tests, lint, then debug + release builds with downloadable artifacts.
Pushing a version tag (`v*`) publishes a GitHub Release automatically.

### Signing a release

Release builds are unsigned unless a keystore is supplied through Gradle
properties or environment variables — the keystore never lives in the repo:

```bash
AURALIS_KEYSTORE=/path/to/keystore.jks
AURALIS_KEYSTORE_PASSWORD=...
AURALIS_KEY_ALIAS=...
AURALIS_KEY_PASSWORD=...
```

## Project structure

```
app/src/main/java/com/auralis/player/
├── core/            # formatters, fuzzy search, text normalization, shortcuts
├── data/
│   ├── artwork/     # artwork loading & palette extraction
│   ├── backup/      # encrypted backup & restore
│   ├── db/          # Room database, DAOs, entities, smart playlists
│   ├── lyrics/      # embedded/local/online lyrics pipeline
│   ├── prefs/       # DataStore settings repository
│   ├── repository/  # music, playlist, stats repositories
│   ├── ringtone/    # ringtone cutter
│   ├── scanner/     # MediaStore scanner
│   └── tags/        # tag editor
├── di/              # Hilt modules
├── domain/model/    # pure domain models (song, album, smart rules…)
├── playback/        # Media3 service, effects, visualizer, A–B loop, sleep timer
├── presentation/    # ViewModels (library, now playing, search, stats…)
├── ui/
│   ├── components/  # waveform seekbar, mini player, fast scroller…
│   ├── i18n/        # English + Persian strings
│   ├── navigation/  # nav graph, destinations
│   ├── screens/     # home, library, playlists, stats, settings, now playing…
│   └── theme/       # 7 design systems, tokens, typography, palettes
└── widget/          # home-screen widgets
```

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Language | Kotlin 2.0.21 (JVM target 17) |
| UI | Jetpack Compose (BOM 2024.09.00), Material 3, window size classes |
| DI | Hilt 2.52 + KSP |
| Data | Room 2.6.1 (exported schemas), DataStore Preferences |
| Playback | Media3 1.4.1 (ExoPlayer + MediaSession) |
| Images | Coil 2.6.0, Palette API |
| Build | Gradle 8.9, R8 + resource shrinking |
| CI | GitHub Actions — test, lint, build, publish |
| i18n | English + Persian (RTL), Vazirmatn typeface bundled |

## Contributing

Contributions are welcome. If you plan a bigger change, open an issue first so
we can talk about the design before the code. Keep the offline-first promise:
no trackers, no analytics, no required network calls.

1. Fork the repository
2. Create your branch: `git checkout -b feature/my-feature`
3. Make your changes and add tests where it makes sense
4. `./gradlew test lintDebug` must pass
5. Open a pull request

## FAQ

**Why no streaming / online music?**
Auralis is deliberately offline-first: it plays the files you already own, with
zero telemetry. That is the whole point.

**Where does the app store my data?**
Only on-device: a local Room database for playlists, history and settings, plus
the media store you already have. Backups are a single file you export yourself.

**Does it use my internet?**
Only if you turn on online lyrics lookup (lrclib.net). Everything else is local.

**Which languages does the UI support?**
English and Persian, with complete RTL layout and Persian-first typography.

## License

Released under the [MIT License](LICENSE) — free to use, modify and ship,
including in your own projects.

## Acknowledgements

- [Jetpack Compose](https://developer.android.com/compose) & [Media3](https://developer.android.com/media/media3) — the modern Android stack
- [lrclib.net](https://lrclib.net) — open lyrics database
- [Vazirmatn](https://github.com/rastikerdar/vazirmatn) — Persian typeface
- Every contributor and stargazer who keeps this project alive

---

<div align="center">

**Auralis** — your music, your device, your rules.

<sub>Built with Kotlin and care. If you like it, a star means a lot.</sub>

</div>
