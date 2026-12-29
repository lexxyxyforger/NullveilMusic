# Changelog

All notable releases of **Nullveil Music** will be documented in this file.

## [14.2.1-nullveil.2] — Reborn X (Lyrics Fix, Profile, Live Hub, 6 Player Layouts, ARM64 & ARM32 Splits)

### Fixed
- **Lyrics Loading & Sync Bug:** Fixed empty lyrics across all Nullveil player layouts by explicitly invoking `PlayerViewModel.loadLyrics(...)` and `setLyricsVisible(...)`, honoring per-track `lyricsOffsetMs`, distinguishing synced vs. plain unsynced lyrics (preventing false last-line highlight), showing proper loading state, and adding one-tap **Retry Lyrics**.
- **YouTube Music Account Accessibility & Recovery:** Restored first-class YouTube Music Account controls inside **Profile** and **Settings** (live `AuthManager` status, Sign In, Switch Channel, Token Login, Refresh Session, and Safe Sign-Out with confirmation) plus documented sandbox behavior in `docs/account-recovery.md`.

### Added
- **5-Destination Floating Dock:** Upgraded navigation to **Now**, **Explore**, **Live**, **Vault**, and **Profile** (Settings reachable directly from Profile).
- **Personal Profile System (`NullVeilProfileScreen`):** Local-first display name, `@username`, bio, custom avatar & header artwork, profile accent swatches, real Room-backed Listening Identity & Personality calculator (zero fabricated stats), Top Artists, Recently Played, Favorites, Personal Playlists, and Privacy Controls (Private Profile, Hide Listening Activity, Hide History, Hide Playlists).
- **Live Realtime Hub (`NullVeilLiveScreen` + `NullVeilLiveEngine`):** Event-driven Kotlin Flow realtime center featuring Live Listening Status, Realtime Synchronized Lyrics Stage, MediaSession Live Activity + Up Next Queue Pulse, and opt-in auto-expiring Live Listening Presence with modular `LivePresenceTransport` and Listen Together integration.
- **6th Player Layout (`Cinematic`):** Widescreen framed artwork stage with vignette, editorial metadata, and live lyric ribbon.
- **Vault Expansion:** Added **Most Played** tab, **Listening Timeline** shortcut, and persistent **Collections / Folders**.
- **Separate Signed ARM64 & ARM32 Release APKs:** Opt-in Gradle ABI splits (`-PbuildAbiSplits=true`) producing verified `NullveilMusic-arm64-v8a.apk` and `NullveilMusic-armeabi-v7a.apk` with `.sha256` checksums.
- **Documentation & Tests:** Added `docs/architecture.md`, `docs/performance.md`, `docs/account-recovery.md`, `docs/abi-support.md`, and expanded automated NullVeil unit test suite to **27/27 passing tests**.

### Performance
- Isolated high-frequency 250ms playback position reads inside dedicated progress & lyrics composables so player artwork, blur layers, and transport controls never recompose on playback ticks.

---

## [14.2.1-nullveil.1] — Initial Public Release Candidate

### Added
- Complete **Nullveil Music** application identity (`com.nullveil.music`, adaptive & monochrome icons, dark Void splash screen, English & Indonesian localization).
- **Void & Signal** design system with WCAG >= 4.5:1 dynamic contrast and iPhone-inspired calm minimalist visual hierarchy.
- **Floating Dock** (`Now`, `Explore`, `Vault`) with integrated live mini-player, swipe gestures, and 3 dock styles.
- **Deep Appearance & Personalization Studio:** 6 presets (*Void*, *Glass*, *Minimal*, *Midnight*, *Aurora*, *Daylight*), Dark/AMOLED/Light/System modes, custom colors, corner radius, surface translucency, blur intensity, density, typography style & scale, motion & haptics toggles, home section ordering/visibility, saved custom themes CRUD, and JSON theme export/import.
- **5 Independent Player Layouts:** *Immersive*, *Minimal*, *Full Artwork*, *Compact*, and *Lyrics-Focused*, plus inline synced lyrics and 3 progress bar styles.
- **Signature Modes & Features:** Veil Mode, Queue Timeline (drag/swipe/undo + ETA), Sleep Timer with internal fade-out, Universal Search (Local Vault + Online), Listening Sessions + Custom Sessions, Local Listening Journal, Time Capsule, Vault Pins/Tags/Smart Playlists, Local Audio (`MediaStore`), Driving Layout, Quick Settings Playback Tile, and Versioned JSON Backup/Restore.

### Performance
- Cached radial gradient shaders (`drawWithCache`) across backdrop and Floating Dock.
- Eliminated full-tree theme recompositions during color updates.
- Bounded image decode sizing on scrollable lists and reduced startup splash hold latency.

### Privacy & Architecture
- 100% local-first Android architecture with zero proprietary backend servers, zero ads, and disabled upstream auto-updater.
