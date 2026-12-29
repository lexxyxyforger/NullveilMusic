# Third-Party Notices & License Attribution

**Nullveil Music** is developed by **Nullveil** and incorporates open-source software components. All required copyright notices, licenses, and attributions are preserved intact.

---

## 1. Upstream Engine Foundation (GPL-3.0)

- **Metrolist** (`https://github.com/MetrolistGroup/Metrolist`, v14.2.1)
  - **License:** GNU General Public License v3.0 (GPL-3.0)
  - **Role:** Underlying playback engine (`MusicService`, Media3 ExoPlayer integration), Room 3 SQLite database (`MusicDatabase`), InnerTubeX streaming client, AudioCacheManager, DownloadService, Android Auto, casting, and scrobbling adapters.
  - **Compliance Notice:** Because Nullveil Music builds upon GPL-3.0 licensed Metrolist code, Nullveil Music is distributed under **GPL-3.0** (see [LICENSE](LICENSE)). Any public distribution of compiled binaries must comply with GPL-3.0 Sections 5–6, including providing access to the Corresponding Source code.

---

## 2. Original Nullveil Components

The following user-facing architecture, visual identity, and features were created for Nullveil Music (also licensed under GPL-3.0 as part of the combined work):
- Void & Signal design tokens, dynamic WCAG contrast engine (`SignalColorEngine`), and custom icon set (`NullVeilIcons`).
- Deep Appearance & Personalization Studio (`NullVeilAppearance`, 6 presets, saved themes CRUD, JSON theme serialization).
- Independent Floating Dock, Now, Explore, Vault, Settings, Onboarding, and 5-layout Full Player screens.
- Veil Mode, Queue Timeline calculator & sheet, Sleep Timer sheet, Driving Layout, Local Audio (`MediaStore`) repository, Quick Settings Playback Tile, and Versioned JSON Backup/Restore.

---

## 3. Major Third-Party Dependencies

- **AndroidX / Jetpack Compose / Material 3 / Media3 ExoPlayer / Room 3** — Apache License 2.0
- **Kotlin / Kotlinx Coroutines / Kotlinx Serialization** — Apache License 2.0
- **Koin** — Apache License 2.0
- **Coil 3** — Apache License 2.0
- **Ktor / OkHttp** — Apache License 2.0
- **Material Symbols / System Typography (Roboto — Apache 2.0, Noto Serif — SIL OFL 1.1)**
- **libopus (optional native decoder)** — BSD-3-Clause
