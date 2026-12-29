# Installing Nullveil Music

## Requirements

- **Android 8.0 (API 26)** or newer.
- ~70 MB of free storage space (plus space for offline music downloads/cache if used).

---

## Step-by-Step Installation

1. Open the official **Releases** page:  
   `https://github.com/lexxyxyforger/NullveilMusic/releases`
2. Download the latest signed **Nullveil Music** APK and its accompanying `.sha256` checksum file.
3. *(Recommended)* Verify the SHA256 checksum on your computer or phone:
   ```bash
   sha256sum -c Nullveil-Music-Final.apk.sha256
   ```
4. Tap the downloaded APK on your Android device.
5. If prompted by Android, enable **Install unknown apps** for your browser or file manager.
6. Confirm **Install** and launch **Nullveil Music**.

---

## Updating Without Losing Data

If you already have an earlier signed release of **Nullveil Music** (`com.nullveil.music`) signed with the same developer keystore, simply install the newer APK directly over the existing installation—your Vault, playlists, listening history, and custom themes will be preserved.

*(Note: Debug builds use `com.nullveil.music.debug` and can be installed side-by-side with release builds without conflict.)*

---

## Permissions Explained

- **Notifications (Android 13+):** Required to display active playback controls on the notification shade and lock screen.
- **Read Media Audio / Storage (Optional):** Requested only if you choose to browse and play local audio files stored on your device.
- **Network / Wi-Fi:** Used for optional online music discovery, streaming, lyrics, and user-enabled integrations.
