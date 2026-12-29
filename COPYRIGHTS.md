# Copyright & Attribution

This document separates Nullveil's original contributions from inherited upstream components and third-party libraries in **Nullveil Music**. All components in the combined Android application are distributed under the **GNU General Public License v3.0 (GPL-3.0)** (see [LICENSE](LICENSE)).

---

## Nullveil Music

**Project Maintainer:** Nullveil (Independent Solo Developer)  
**Application Name:** Nullveil Music  
**Application ID:** `com.nullveil.music`

Original Nullveil Music contributions authored under `androidApp/src/main/kotlin/com/metrolist/android/nullveil/` and `androidApp/src/test/kotlin/com/metrolist/android/nullveil/` (26 production Kotlin files, 4 JVM unit test suites, adaptive/monochrome icons, Void splash theme, and Void widget colors):

- **Design System & Theme Engine (`nullveil/theme/`):** `NullVeilTokens.kt`, `SignalColorEngine.kt` (WCAG >= 4.5:1 dynamic contrast), `NullVeilTypography.kt`, `NullVeilIcons.kt`, `VeilPrimitives.kt`, `NullVeilTheme.kt`.
- **Deep Customization & State (`nullveil/state/`):** `NullVeilAppearance.kt` (6 presets, Dark/AMOLED/Light/System theme modes, saved custom themes CRUD, JSON theme serialization), `NullVeilPreferences.kt`, `NullVeilShellActions.kt`.
- **Reconstructed Screens & Shell (`nullveil/dock/`, `nullveil/screens/`):** `NullVeilFloatingDock.kt`, `NullVeilNowScreen.kt`, `NullVeilExploreScreen.kt`, `NullVeilVaultScreen.kt`, `NullVeilAppearanceScreen.kt`, `NullVeilSettingsScreen.kt`, `NullVeilOnboardingScreen.kt`, `NullVeilFeatureSheets.kt`, and the reconstructed `AboutScreen.kt` (with Open Source Licenses viewer).
- **Player & Modes (`nullveil/player/`):** `NullVeilPlayerScreen.kt` (5 selectable layouts: Immersive, Minimal, Full Artwork, Compact, Lyrics-Focused), `VeilModeOverlay.kt`, `DrivingLayoutOverlay.kt`, `QueueTimelineCalculator.kt`, `QueueTimelineSheet.kt`, `NullVeilSleepTimerSheet.kt`.
- **Local-First Platform Features (`nullveil/local/`, `nullveil/backup/`, `nullveil/quicksettings/`):** `LocalAudioRepository.kt` (MediaStore API 26–37), `NullVeilJsonBackup.kt` (schema v1 non-destructive backup/restore), `NullVeilPlaybackTileService.kt`.

---

## Upstream Components

This workspace retains core functional engine components from the upstream **Metrolist** open-source project (`https://github.com/MetrolistGroup/Metrolist`, v14.2.1, root commit `6f7351ca5a83864e4d3fa2632e08341fe3910730`):

- **Copyright Holders:** Metrolist Project (`MetrolistGroup`) and upstream contributors (see Git history and source file copyright headers).
- **License:** GNU General Public License v3.0 (GPL-3.0).
- **Retained Subsystems:**
  - Media3 ExoPlayer playback service (`MusicService`, `PlayerConnection`, `DownloadService`, `AudioCacheManager`, `MetrolistCarAppService`).
  - Room 3 SQLite music database (`MusicDatabase` v73 and exported schemas under `shared/schemas/`).
  - InnerTubeX / YouTube repository (`YouTubeRepository`, `MetrolistPoTokenService`).
  - Shared ViewModels (`HomeViewModel`, `LibraryViewModel`, `SearchViewModel`, `PlayerViewModel`), casting, scrobbling, Listen Together, widgets, and secondary detail screens.
- All original copyright notices, attribution headers, and the verbatim GPL-3.0 `LICENSE` file are preserved without modification.

---

## Third-Party Dependencies

Verified directly from `gradle/libs.versions.toml` and Git submodules:

| Component / Library | License |
| --- | --- |
| **AndroidX Core, Activity, Lifecycle, Navigation 3, WorkManager, Glance, Media3 ExoPlayer, Room 3** | Apache License 2.0 |
| **Jetpack Compose, Compose Multiplatform, Material 3** | Apache License 2.0 |
| **Kotlin, Kotlinx Coroutines, Kotlinx Serialization, Kotlinx Datetime** | Apache License 2.0 |
| **Koin** (Dependency Injection) | Apache License 2.0 |
| **Coil 3** (Image Loading) | Apache License 2.0 |
| **Ktor Client & OkHttp** (Networking) | Apache License 2.0 |
| **MaterialKolor** | MIT License |
| **Timber** (Logging) | Apache License 2.0 |
| **Protobuf Java-Lite** (`metroproto` submodule) | BSD-3-Clause / Upstream License |
| **libopus** (`opusDecoder/src/main/jni/libopus` submodule, v1.6.1) | BSD-3-Clause |
| **Material Symbols & Roboto Typography** | Apache License 2.0 |
| **Noto Serif Typography** | SIL Open Font License 1.1 |

---

## Modifications

Verifiable Nullveil modification history recorded on branch `nullveil-dev` (derived from baseline `main` v14.2.1):

- **2026-12-29** (`a6c8dcbe2`): Phase 0 repository audit, architecture plan, and regression checklist.
- **2026-12-29** (`172e20edc`): Application identity migration to `com.nullveil.music`, `minSdk = 26`, Void adaptive/monochrome icons, Void splash screen, namespaced actions, upstream updater disabled, EN & ID localization.
- **2026-12-29** (`094749a8f`): Void & Signal design tokens, WCAG >= 4.5:1 `SignalColorEngine`, typography, custom icon family, Veil primitives, and theme bridge.
- **2026-12-29** (`1da550710`): Floating Dock, Veil Mode, Queue Timeline, Sleep Timer, Listening Sessions, Vault organization, Local Audio, Driving Layout, Quick Settings Playback Tile, and Versioned JSON Backup/Restore.
- **2026-12-29** (`65b43c30b`, `6b6301165`): Reconstructed Player, Explore, Settings, Onboarding, Custom Sessions, and serverless Android-first local architecture.
- **2026-12-30** (`8dba7b726`, `284b0f36c`): Deep Appearance & Personalization Studio (6 presets, Dark/AMOLED/Light/System, saved themes CRUD, JSON theme export/import), 5 independent Player layouts, independent `NullVeilNowScreen` & `NullVeilVaultScreen`, and Compose/GPU render optimizations.
- **2026-12-30** (`721583a81`, `36010a756`): Full `Nullveil Music` string & About rebrand, `.gitignore` hardening, verified R8 `fossRelease` build, and provenance audit.
- **2026-12-30** (current commit): Cleaned About page with working Open Source Licenses viewer, verified verbatim GPL-3.0 `LICENSE`, structured `COPYRIGHTS.md`, and clean `README.md`.
