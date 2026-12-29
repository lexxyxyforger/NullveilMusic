# Changelog

All notable releases of **Nullveil Music** will be documented in this file.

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
