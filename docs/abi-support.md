# Nullveil Music — Multi-ABI Support Guide (ARM64 & ARM32)

**Application:** Nullveil Music (`com.nullveil.music`)  
**Minimum Android Version:** Android 8.0 (API 26)

---

## 1. Which APK Should You Download?

Nullveil Music publishes two dedicated, signed Release APKs tailored to real Android hardware architectures:

| Release Artifact | Target Architecture | Recommended For |
|---|---|---|
| `NullveilMusic-arm64-v8a.apk` | **64-bit ARM (`arm64-v8a`)** | Almost all modern Android smartphones & tablets (2017–present, Android 8.0–16+) |
| `NullveilMusic-armeabi-v7a.apk` | **32-bit ARM (`armeabi-v7a`)** | Legacy 32-bit Android devices or older entry-level devices running 32-bit Android OS |

> **Rule of thumb:** Choose **`arm64-v8a`** unless your device specifically fails to install 64-bit APKs or runs a 32-bit Android OS.

---

## 2. Why Separate ABI APKs?

Inspection of the release package confirms native shared libraries (`.so`) are bundled for AndroidX graphics path acceleration and Jetpack DataStore IPC (`libandroidx.graphics.path.so`, `libdatastore_shared_counter.so`). Building dedicated ABI splits via Gradle (`-PbuildAbiSplits=true`):

- Strips unused `x86`, `x86_64`, and non-matching ARM `.so` binaries.
- Reduces download size and on-device extracted native library footprint.
- Guarantees clean native library compatibility for both modern 64-bit devices and legacy 32-bit devices.

---

## 3. Build Command

To reproduce the opt-in ABI split release builds locally:

```bash
JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64 ./gradlew :androidApp:assembleFossRelease \
  -PskipOpusJni=true \
  -PbuildAbiSplits=true \
  --no-configuration-cache \
  --max-workers=2
```

Each generated APK is aligned (`zipalign`), signed with the Nullveil release key (APK Signature Scheme v2/v3), verified with `apksigner verify`, and accompanied by a `.sha256` checksum file.

---

## 4. Safety Policy

- **Never install `armeabi-v7a` on a 64-bit device that already runs `arm64-v8a`** unless intentionally testing 32-bit fallback, as switching native ABI bitness on an installed package can cause native library mismatches.
- Both APKs share `applicationId = com.nullveil.music` and the same release signing certificate so future updates within the same ABI install cleanly in place without clearing user data.
