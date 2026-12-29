# NULLVEIL MUSIC

**Nullveil Music** is an independently developed Android music application focused on delivering a clean, modern, and enjoyable music experience.

> *A quiet, immersive music player where the interface feels alive, fluid, personal, and almost invisible.*

---

## Application Identity

| Field | Details |
| --- | --- |
| **Application Name** | Nullveil Music |
| **Package / Application ID** | `com.nullveil.music` |
| **Developer** | Nullveil (Solo Developer) |
| **Platform** | Android 8.0 (API 26) and higher |
| **Architecture** | Local-first Android app (zero proprietary servers, zero trackers, zero ads) |
| **License** | GNU General Public License v3.0 (GPL-3.0) — built on the open-source Metrolist playback engine |

---

## Features

### Minimalist iPhone-Inspired Interface
- **Floating Dock Navigation:** Unified floating dock with three focused destinations (**Now**, **Explore**, **Vault**) and an integrated live mini-player with swipe gestures and accessible button alternatives.
- **Reconstructed Now, Explore & Vault Screens:** Calm editorial typography, generous spacing, frosted translucent layers, and smooth transitions designed to feel distinct and uncluttered.
- **Veil Mode:** Full-bleed immersive album artwork with live clock, subtle ambient lighting, and minimal controls.
- **Queue Timeline:** Vertical playback rail showing played, current, and upcoming tracks with estimated finish time, drag-to-reorder, swipe-to-remove, and Undo.
- **Sleep Timer:** Configurable countdown, stop-after-current-track, gradual internal fade-out (never alters system volume), pause/resume, and cancel.

### Deep Appearance & Personalization Studio
- **6 Built-In Presets:** *Void*, *Glass*, *Minimal*, *Midnight*, *Aurora*, and *Daylight* (full Dark, AMOLED Black, Light, and System theme support).
- **Live Visual Controls:** Custom Accent, Background, Surface, and Text colors, dynamic album-art accent extraction (WCAG >= 4.5:1 contrast), glow intensity, corner radius, surface translucency, backdrop blur (Android 12+), spacing density, font style & scale, motion intensity, haptics toggle, and 3 Floating Dock styles.
- **5 Independent Player Layouts:** *Immersive*, *Minimal*, *Full Artwork*, *Compact*, and *Lyrics-Focused*, plus artwork size and 3 progress bar styles.
- **Saved Custom Themes:** Save, rename, switch, delete, reset, and export/import readable JSON theme presets.
- **Customizable Now Screen:** Reorder and toggle section visibility on the home screen.

### Local-First Library & Listening Experience
- **Universal Search:** Search across your local Vault (works completely offline) and supported online music catalogs with filters and search history.
- **Listening Sessions & Custom Sessions:** Built-in *Focus*, *Night*, *Commute*, and *Workout* presets plus user-created custom sessions.
- **On-Device Listening Journal & Time Capsule:** Local statistics and resurfaced past favorites calculated strictly on your device.
- **Vault Organization & Local Audio:** Pins, tags, rule-based smart playlists, unified local audio (`MediaStore` API 26–37), and readable JSON backup/restore.
- **Driving Layout, Widgets & Quick Settings Tile:** Oversized driving controls, themed home-screen widgets, and a live Quick Settings playback tile.

---

## Download

Official APK releases are distributed exclusively via **GitHub Releases**:

- **Releases Page:** [https://github.com/lexxyxyforger/NullveilMusic/releases](https://github.com/lexxyxyforger/NullveilMusic/releases)
- Always verify the `SHA256` checksum published alongside each release before installing.

> **Installation Guide:** See [docs/installation.md](docs/installation.md) for step-by-step instructions and checksum verification.

---

## Compatibility

- **Minimum Android Version:** Android 8.0 Oreo (API 26)
- **Target Android Version:** Android 17 / API 37
- **Supported Architectures:** Universal Android APK (ARM64 / ARMv7 / x86_64 via Android platform MediaCodec audio pipeline)

---

## Known Issues & Current Notes

- Audio decoding on Android 8.0+ uses Android's built-in platform `MediaCodec` Opus pipeline when the optional native `libopus` JNI library is not bundled.
- In-app automatic updates are intentionally disabled; download verified updates manually from GitHub Releases.
- Driving Layout is an in-app large-control view and does not claim Android Automotive certification.

---

## Privacy & Security

Nullveil Music is designed around **local-first privacy**:
- Zero proprietary backend servers or cloud tracking.
- Zero advertising SDKs or added analytics trackers.
- Listening history, Time Capsule, Vault tags, and encrypted preferences remain strictly on your device.

See [SECURITY.md](SECURITY.md) for security practices and responsible disclosure instructions.

---

## Development & Release Philosophy

Nullveil Music is developed independently by a solo developer.

Updates are not released on a fixed schedule. Development and releases depend on available time, motivation, and the developer's mood.

Sometimes updates may arrive frequently, and sometimes development may take a break.

Thank you for your patience and support.

---

## License & Attribution

Nullveil Music is built upon the open-source [Metrolist](https://github.com/MetrolistGroup/Metrolist) engine and is licensed under the **GNU General Public License v3.0 (GPL-3.0)**.
- See [LICENSE](LICENSE) for the full GPL-3.0 license text.
- See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for third-party dependencies, upstream copyrights, and Corresponding Source information.

---

## Feedback & Issue Reporting

Found a bug or have a suggestion? Open an issue at:  
[https://github.com/lexxyxyforger/NullveilMusic/issues](https://github.com/lexxyxyforger/NullveilMusic/issues)
