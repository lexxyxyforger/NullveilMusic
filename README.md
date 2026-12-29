<p align="center">
  <img src="assets/readme-banner.png" alt="Nullveil Music — Void & Signal Banner" width="100%" />
</p>

<p align="center">
  <img src="assets/nullveil-logo.png" alt="Nullveil Music Logo" width="96" />
</p>

<h1 align="center">NULLVEIL MUSIC</h1>

<p align="center">
  <strong>A quiet, immersive Android music player where the interface feels alive, fluid, personal, and almost invisible.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android%208.0%2B%20(API%2026)-8B6CFF?style=flat-square" alt="Android API 26+" />
  <img src="https://img.shields.io/badge/Language-Kotlin-1E1E28?style=flat-square&logo=kotlin&logoColor=8B6CFF" alt="Kotlin" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-1E1E28?style=flat-square&logo=jetpackcompose&logoColor=8B6CFF" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Audio-Media3%20ExoPlayer-1E1E28?style=flat-square" alt="Media3 ExoPlayer" />
  <img src="https://img.shields.io/badge/Database-Room%203%20SQLite-1E1E28?style=flat-square" alt="Room 3" />
  <img src="https://img.shields.io/badge/License-GPL--3.0-8B6CFF?style=flat-square" alt="GPL-3.0" />
</p>

---

## About the Project

**Nullveil Music** is an independently maintained Android music application built with Kotlin and Jetpack Compose. It pairs a calm, minimalist, iPhone-inspired interface with deep visual personalization, local-first privacy, and reliable background audio playback.

---

## Application Identity

| Field | Value |
| --- | --- |
| **Project Name** | `NullveilMusic` |
| **Application Name** | `Nullveil Music` |
| **Package / Application ID** | `com.nullveil.music` |
| **Developer** | `Nullveil` (Independent Solo Developer) |
| **Platform** | Android 8.0 Oreo (API 26) – Android 17 (API 37) |
| **Architecture** | Android-first, local persistence, zero proprietary backend servers |
| **License** | GNU General Public License v3.0 (GPL-3.0) |

---

## Feature Showcase

- **Void & Signal Visual Identity** — AMOLED-friendly deep charcoal canvas with restrained album-art ambient lighting and guaranteed WCAG 2.1 AA (`>= 4.5:1`) readability.
- **Floating Dock Navigation** — Unified floating dock (**Now**, **Explore**, **Vault**) with integrated live mini-player and gesture + accessible button controls.
- **Deep Appearance & Personalization Studio** — 6 built-in presets, Dark/AMOLED/Light/System theme modes, custom colors, geometry/opacity/blur sliders, fonts, motion/haptics, saved custom themes, and JSON theme export/import.
- **5 Independent Player Layouts** — *Immersive*, *Minimal*, *Full Artwork*, *Compact*, and *Lyrics-Focused*.
- **Signature Listening Modes** — Veil Mode, Queue Timeline, Sleep Timer with internal fade-out, Driving Layout, Listening Sessions + Custom Sessions, On-Device Listening Journal, Time Capsule, Unified Vault + Local Audio, Quick Settings Tile, and Versioned JSON Backup/Restore.

---

## Void & Signal Design Philosophy

| Token | Default Value | Role |
| --- | --- | --- |
| **Background** | `#0B0B0F` | Deep Void canvas (AMOLED `#000000` & Light `#F5F5FA` supported) |
| **Surface** | `#15151C` | Frosted primary container |
| **Raised** | `#1E1E28` | Floating Dock & elevated Veil cards |
| **Accent** | `#8B6CFF` | Signature Signal Violet (or dynamic artwork extraction) |
| **Primary Text** | `#F2F0F7` | High-contrast readable ink |
| **Muted Text** | `#9A97A8` | Secondary metadata ink |

- **Signal:** Cached radial ambient lighting (`drawWithCache`) derived from album artwork with saturation clamping and guaranteed `>= 4.5:1` contrast.
- **Veil:** Translucent layered surfaces with subtle hairline borders and smooth reduced-motion-aware transitions.

---

## Appearance & Personalization Studio

Customize Nullveil Music live without editing code:
- **6 Ready-to-Use Presets:** *Void*, *Glass*, *Minimal*, *Midnight*, *Aurora*, and *Daylight*.
- **Theme Modes:** Dark, AMOLED Pure Black, Light, and Follow System.
- **Color Controls:** Custom Accent, Background, Surface, and Text swatches, Dynamic Artwork Accent toggle, Glow Intensity slider, and Ambient Gradient toggle.
- **Interface & Geometry:** Corner Radius (`8–32 dp`), Surface Translucency (`45–100%`), Backdrop Blur (API 31+), Spacing Density (*Compact / Cozy / Airy*), Typography Style (*Editorial / Modern / Mono / System*), Text Scale (`85–125%`), Animation Intensity (*Fluid / Subtle / Off*), Haptic Feedback toggle, and 3 Floating Dock styles (*Capsule / Compact / Edge Glass*).
- **Now Screen Sections:** Reorder sections up/down and toggle visibility individually.
- **Saved Custom Themes:** Save, rename, switch, delete, reset to defaults, and export/import readable theme JSON files.

---

## Floating Dock

Instead of a heavy conventional bottom bar, Nullveil Music anchors navigation in a floating capsule dock:
- Three calm destinations: **Now**, **Explore**, and **Vault**.
- Integrated live mini-player strip with subtle progress glow.
- Swipe upward to open the Full Player, swipe sideways to skip tracks, plus 48dp accessible button alternatives for every action.

---

## Five Independent Player Layouts

Switch player layouts anytime in **Appearance & Personalization**:
1. **Immersive** — Centered floating artwork with ambient Signal glow and frosted utility pill.
2. **Minimal** — Restrained whitespace, hairline border, and distraction-free transport controls.
3. **Full Artwork** — Edge-to-edge full-bleed cover with API 31+ backdrop blur and veiled bottom controls.
4. **Compact** — Split horizontal header with live inline Up Next queue preview underneath.
5. **Lyrics-Focused** — Live synchronized lyrics as the centerpiece with a compact top track banner.

Includes adjustable artwork scale, 3 progress bar styles (*Classic / Minimal Line / Pill*), inline lyrics toggle, and instant access to advanced engine controls.

---

## Veil Mode

A dedicated dark-room listening mode featuring full-bleed veiled artwork, a crisp live clock, restrained ambient lighting, hidden system bars, and accessible minimal controls.

---

## Queue Timeline

A vertical timeline rail displaying **Played**, **Playing Now**, and **Up Next** tracks with estimated finish time (gracefully handling unknown durations), drag-to-reorder, swipe-to-remove with **Undo**, and accessible move/remove buttons.

---

## Sleep Timer

Set quick countdown presets or **Stop after current track**, with gradual internal ExoPlayer volume fade-out (never alters your hardware system volume), pause/resume, and instant cancel.

---

## Driving Layout

Oversized, high-contrast transport controls designed for glanceable in-app use with minimal distraction. *(Note: in-app layout only; does not claim Android Automotive certification.)*

---

## Local Audio

Scan and play local audio files directly via Android `MediaStore` with API 26–32 (`READ_EXTERNAL_STORAGE`) and API 33+ (`READ_MEDIA_AUDIO`) runtime permission handling, unified inside the Vault alongside online tracks.

---

## Vault

Your unified music library organized with frosted segmented filters (**All**, **Liked**, **Playlists**, **Albums**, **Artists**, **Offline**, **Local Audio**), **Pinned items**, **Song Tags**, rule-based **Smart Playlists**, and non-destructive **Versioned JSON Backup & Restore**.

---

## Privacy

- **100% On-Device Personal Data:** Listening Journal, Time Capsule, Vault pins/tags, and saved themes remain strictly on your device.
- **Zero Proprietary Servers:** No self-hosted backend, no cloud tracking, and zero hosting costs.
- **Zero Ads & Zero Added Trackers:** Clean local-first Android design with encrypted local preferences (`AndroidKeyStore` AES-GCM).

---

## Screenshot Gallery

> Live screenshots captured from Nullveil Music running on Android (stored under `assets/screenshots/` when captured):
> - `assets/screenshots/home.png` — Now screen
> - `assets/screenshots/player.png` — Full Player
> - `assets/screenshots/explore.png` — Explore & Universal Search
> - `assets/screenshots/vault.png` — Unified Vault
> - `assets/screenshots/appearance.png` — Appearance & Personalization Studio
> - `assets/screenshots/settings.png` — Settings Hub

---

## Download

Official signed APKs and `SHA256` checksums are published on **GitHub Releases**:

- **Releases:** [https://github.com/lexxyxyforger/NullveilMusic/releases](https://github.com/lexxyxyforger/NullveilMusic/releases)

---

## Installation Instructions

1. Ensure your device runs **Android 8.0 (API 26)** or higher.
2. Download the latest signed **Nullveil Music** APK and `.sha256` file from [GitHub Releases](https://github.com/lexxyxyforger/NullveilMusic/releases).
3. Verify the checksum:
   ```bash
   sha256sum -c NullveilMusic-Final.apk.sha256
   ```
4. Tap the APK on your Android device, allow installation if prompted, and launch **Nullveil Music**.

See [docs/installation.md](docs/installation.md) for full details.

---

## Technical Architecture

- **UI Layer:** Jetpack Compose + Material 3 + centralized `NullVeilTheme` & `NullVeilDynamicMetrics`.
- **Playback Engine:** Media3 ExoPlayer (`MusicService`, `PlayerConnection`, `DownloadService`, `AudioCacheManager`, `NullveilCarAppService`, `NullveilWidgetManager`, `NullveilPlaybackTileService`).
- **Persistence:** Room 3 SQLite (`MusicDatabase` v73), DataStore + `AndroidKeyStore` encrypted preferences, `NullVeilStore`, `NullVeilJsonBackup`.
- **Online Services (Modular & Client-Side):** InnerTubeX catalog/streaming (`YouTubeRepository`, `NullveilPoTokenService`), multi-provider lyrics, optional scrobblers, casting, and Shazam recognition.

---

## Build from Source

### Prerequisites
- **JDK:** OpenJDK / Temurin **25.0.5.1+** (JVM 21 bytecode target)
- **Android SDK:** Platform `37.2`, CMake `4.1.2` (optional NDK `30.0.16248370` for native `libopus`; pass `-PskipOpusJni=true` to use Android 8.0+ platform `MediaCodec` Opus)
- **Submodules:** `git submodule update --init --recursive`

```bash
# Validate Compose string resources (EN & ID)
python3 scripts/check_compose_resource_escapes.py
python3 scripts/check_translation_mechanics.py

# Run Nullveil JVM unit tests
./gradlew :androidApp:testStandardDebugUnitTest --tests="com.metrolist.android.nullveil.*"

# Assemble R8-minified FOSS Release APK
./gradlew :androidApp:assembleFossRelease

# Assemble Debug APK
./gradlew :androidApp:assembleStandardDebug
```

---

## Developer Statement

Nullveil Music is maintained independently by Nullveil.

Development is handled by a solo developer. Updates do not follow a fixed schedule and depend on available time, motivation, and mood.

Thank you for supporting independent development.

---

## License & Attribution

**Nullveil Music** is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.
- Full verbatim license: [LICENSE](LICENSE)
- Detailed copyright & upstream attribution: [COPYRIGHTS.md](COPYRIGHTS.md)
- In-app notices: **Settings → About Nullveil Music → Open Source Licenses**

---

## Bug Reporting & Contributing

- **Issues & Feature Requests:** [https://github.com/lexxyxyforger/NullveilMusic/issues](https://github.com/lexxyxyforger/NullveilMusic/issues)
- **Guidelines:** See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Security Policy

See [SECURITY.md](SECURITY.md) for privacy guarantees, release checksum verification, and vulnerability reporting.

---

<p align="center">
  <strong>NULLVEIL MUSIC — A QUIET SPACE FOR YOUR MUSIC.</strong>
</p>
