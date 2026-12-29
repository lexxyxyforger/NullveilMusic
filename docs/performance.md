# Nullveil Music — Performance & Optimization Report

**Application:** Nullveil Music (`com.nullveil.music`)  
**Target Devices:** Mid-range & flagship Android 8.0+ (ARM64 & ARM32)

---

## 1. Key Performance Optimizations Implemented

### A. Recomposition Isolation on Playback Ticks (250ms Loop)
- **Previous bottleneck:** `NullVeilPlayerScreen` collected `playerConnection.currentPosition` at the top-level composable, triggering full-screen recomposition (artwork requests, blur layers, transport buttons, and utility pills) every ~250ms during playback.
- **Optimization:** Extracted `IsolatedPlayerProgressSection`, `CinematicActiveLyricRibbon`, `IsolatedSyncedLyricsPanel`, and `IsolatedLiveProgressStrip`. High-frequency position reads are strictly scoped to the progress bar and active lyric list so artwork and transport controls never recompose on playback ticks.

### B. Event-Driven Realtime Hub (Zero Busy Polling)
- `NullVeilLivePresenceController` uses pure `StateFlow` transitions triggered by playback, consent, privacy, and network connectivity events instead of background polling loops.
- `NullVeilLiveScreen`'s session clock runs a lightweight 1Hz coroutine only while the Live screen is composed AND audio is actively playing, automatically suspending when paused or navigated away.

### C. Off-Main-Thread Database & MediaStore Queries
- Profile Listening Identity (`dao.events()`, `dao.likedSongsByRowIdAsc()`, `dao.libraryPlaylistsWithCounts()`), Vault Most Played / Liked queries, Local Audio MediaStore scans, and JSON export/import all execute on `Dispatchers.IO`.
- Event analysis in Profile caps at the latest 400 local events to prevent main-thread or memory spikes on large histories.

### D. Bounded Image Sizing & Blur Guardrails
- Coil 3 `ImageRequest` explicitly constrains decode dimensions (`160px` for Vault rows, `256px` for avatars, `320px` for Live/cards, `800–900px` for full-screen player artwork).
- Hardware `Modifier.blur(...)` is gated to Android 12+ (`API 31+`) and capped at `14.dp` maximum radius, gracefully falling back to clean layered gradients on older or low-RAM devices.

### E. R8 Minification, Resource Shrinking & ABI-Specific APK Splits
- Release builds enable `isMinifyEnabled = true` and `isShrinkResources = true`.
- Separate ABI-targeted Release APKs (`arm64-v8a` and `armeabi-v7a`) eliminate unneeded foreign native libraries (`x86`, `x86_64`, and the non-matching ARM ABI) from each distributed binary.

---

## 2. Verification Notes

- Unit test execution time for the full NullVeil suite (`27 tests` across 7 suites): `< 0.2s` JVM test execution time (`BUILD SUCCESSFUL`).
- Release packaging & ABI native library isolation are verified via `unzip -l`, `aapt2 dump badging`, and `apksigner verify` (see `docs/abi-support.md`).
- Runtime device profiling (cold start / frame timing on physical hardware) is deferred until the user explicitly approves installing the newly built ARM64 Release APK.
