# Nullveil Music — Architecture Overview

**Project:** NullveilMusic  
**Application:** Nullveil Music (`com.nullveil.music`)  
**Maintainer:** Nullveil (Independent Solo Developer)  
**Platform:** Android 8.0+ (API 26+) · Kotlin · Jetpack Compose · Material 3  
**License:** GNU GPL v3.0 (see `LICENSE` and `COPYRIGHTS.md`)

---

## 1. Architectural Strategy

Nullveil Music uses an **Android-first, local-first architecture** with **zero proprietary private backend or self-hosted server requirements**. All personal data—profile, appearance studio presets, saved themes, Vault collections, smart playlists, tags, pins, and listening history—is stored strictly on device.

The codebase cleanly separates **Nullveil-authored product modules** from **retained upstream engine subsystems** (GPL-3.0, documented in `COPYRIGHTS.md`):

### Nullveil Product Layer (`androidApp/src/main/kotlin/com/metrolist/android/nullveil/`)

| Subsystem | Package / Files | Responsibility |
|---|---|---|
| **Void & Signal Design System** | `nullveil/theme/` (`NullVeilTokens.kt`, `NullVeilTheme.kt`, `NullVeilTypography.kt`, `NullVeilIcons.kt`, `SignalColorEngine.kt`, `VeilPrimitives.kt`) | Centralized dark-first/AMOLED/light tokens, custom geometric 1.75dp icon family, contrast-guarded artwork Signal glow (`>= 4.5:1`), frosted Veil surfaces |
| **5-Destination Floating Dock** | `nullveil/dock/NullVeilFloatingDock.kt` | Floating pill/capsule/edge navigation bar (`Now`, `Explore`, `Live`, `Vault`, `Profile`) with integrated live mini-player & gesture + button alternatives |
| **6-Layout Music Player & Lyrics Sync** | `nullveil/player/` (`NullVeilPlayerScreen.kt`, `NullVeilLyricsSyncEngine.kt`, `VeilModeOverlay.kt`, `QueueTimelineSheet.kt`, `NullVeilSleepTimerSheet.kt`, `DrivingLayoutOverlay.kt`) | 6 distinct layouts (`Immersive`, `Minimal`, `Full Artwork`, `Compact`, `Lyrics Focus`, `Cinematic`), offset-aware synced lyrics engine with plain-text fallback, isolated 250ms tick scopes |
| **Personal Profile & Account Recovery** | `nullveil/state/NullVeilProfileState.kt`, `nullveil/screens/NullVeilProfileScreen.kt` | Offline-first personal profile, real Room-backed Listening Identity calculator, privacy controls, and first-class YouTube Music Account & channel session management |
| **Live Realtime Experience** | `nullveil/live/NullVeilLiveEngine.kt`, `nullveil/screens/NullVeilLiveScreen.kt` | Event-driven Kotlin Flow realtime hub: live listening status, synchronized lyrics stage, live MediaSession activity + queue pulse, opt-in auto-expiring presence with pluggable `LivePresenceTransport` |
| **Appearance & Personalization Studio** | `nullveil/state/NullVeilAppearance.kt`, `nullveil/screens/NullVeilAppearanceScreen.kt` | 6 presets (`Void`, `Glass`, `Minimal`, `Midnight`, `Aurora`, `Daylight`), color/radius/opacity/blur/typography/motion/layout controls, saved themes CRUD, JSON export/import |
| **Vault, Local Audio & JSON Backup** | `nullveil/screens/NullVeilVaultScreen.kt`, `nullveil/local/LocalAudioRepository.kt`, `nullveil/backup/NullVeilJsonBackup.kt` | Unified library (All, Most Played, Liked, Playlists, Albums, Artists, Offline, Local MediaStore audio), collections, smart playlists, tags/pins, safe-merge JSON backup |
| **System Surface Integrations** | `nullveil/quicksettings/NullVeilPlaybackTileService.kt` | Android Quick Settings tile + widget/MediaSession integration |

### Retained Upstream Engine Layer (`shared/` & `androidApp/.../playback/`)

| Subsystem | Status | Notes |
|---|---|---|
| Media3 / ExoPlayer Playback Engine & Foreground Service | Retained (GPL-3.0) | Proven background audio playback, audio focus, Bluetooth/headphone controls, lock-screen MediaSession |
| Room Local Database (`MusicDatabase` + DAOs) | Retained (GPL-3.0) | Preserves full schema compatibility & user playlists/history across upgrades |
| InnerTube / YouTube Music Catalog & Auth (`AuthManager`) | Retained (GPL-3.0) | Optional online streaming, WebView cookie login, token login, brand channel switching, encrypted via `AndroidKeyStore` |
| Lyrics Provider Pipeline (`LyricsRepository` + `PlayerViewModel`) | Retained + Fixed UI Wiring | Multi-provider synced/plain lyrics fetching with user timing offset, now properly triggered and synchronized by `NullVeilLyricsSyncEngine` |
| Listen Together (`ListenTogetherScreen` + protobuf) | Retained (GPL-3.0) | Linked directly from Nullveil Live Hub |

---

## 2. Navigation Graph

Top-level destinations registered in Navigation 3 (`Screen.kt`, `NavigationState.kt`, `NullveilMusicApp.kt`):

1. **`Screen.Home` -> Now** (`NullVeilNowScreen`)
2. **`Screen.Search` -> Explore** (`NullVeilExploreScreen`)
3. **`Screen.Live` -> Live** (`NullVeilLiveScreen`)
4. **`Screen.Library` -> Vault** (`NullVeilVaultScreen`)
5. **`Screen.Profile` -> Profile** (`NullVeilProfileScreen`, providing access to **Settings**, **Appearance Studio**, **YouTube Music Account**, and **Privacy Controls**)

Secondary destinations (`Album`, `Artist`, `Playlist`, `History`, `Statistics`, `Settings`, `About`, `Login`, `SwitchChannel`, `TokenLogin`, `ListenTogether`, `BackupRestore`, `Storage`) remain fully reachable with zero broken routes.
