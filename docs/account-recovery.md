# Nullveil Music — Account Investigation & Safe Recovery Report

**Application:** Nullveil Music (`com.nullveil.music`)  
**Maintainer:** Nullveil  
**Status:** Verified without destructive operations (`pm clear`, uninstall, and credential resets were NOT executed)

---

## 1. Executive Summary

Investigation confirmed **two distinct root causes** explaining why the developer's Google / YouTube Music account was no longer visible inside the released Nullveil Music app:

1. **Android Package Sandbox Separation (`com.nullveil.music` vs `com.nullveil.music.debug`)**
   - The debug build uses `applicationId = com.nullveil.music.debug`.
   - The signed release build uses `applicationId = com.nullveil.music`.
   - Android assigns each `applicationId` an isolated app UID, private SharedPreferences directory, and separate `AndroidKeyStore` encryption scope (`AndroidSecureSettings`).
   - Installing `com.nullveil.music` alongside `com.nullveil.music.debug` did **not** delete the Android system Google account or erase the existing session stored inside `com.nullveil.music.debug`. The newly installed `com.nullveil.music` package simply started with an empty local auth store.

2. **Missing Top-Level Account Entry Point in the Reconstructed UI**
   - When the legacy Metrolist `TopAppBar` was hidden in favor of the Void & Signal navigation shell, the legacy top-bar account avatar menu (which opened `Screen.Login`, `Screen.SwitchChannel`, and `Screen.TokenLogin`) was no longer reachable from top-level screens.
   - Users therefore had no direct UI path to inspect their YouTube Music session state, sign in, switch channels/brand accounts, or refresh account metadata.

---

## 2. Authentication Architecture Audit

| Component | File | Role |
|---|---|---|
| Session Manager | `shared/.../auth/AuthManager.kt` | Cookie validation (`SAPISID`, `__Secure-3PAPISID`, `__Secure-1PAPISID`), credential persistence, account metadata refresh, delegated brand-page discovery |
| Account Selection | `shared/.../auth/AccountSelection.kt` | Maps `AccountsListResponse.Account` entries to `dataSyncId`, `delegatedSessionId`, and channel switching |
| WebView Sign-In | `androidApp/.../ui/screens/LoginScreen.kt` | Interactive Google / YouTube Music login (`Screen.Login`), channel switching (`Screen.SwitchChannel`), and cookie extraction |
| Token Sign-In | `shared/.../ui/screens/settings/TokenLoginScreen.kt` | Manual cookie/visitorData/dataSyncId entry (`Screen.TokenLogin`) |
| Encrypted Storage | `shared/.../settings/AndroidSecureSettings.kt` | Encrypts auth cookies via Android KeyStore AES-GCM (sandboxed per `applicationId`) |

**Important technical note:** YouTube Music authentication in this codebase does **not** use Android `AccountManager` (`GET_ACCOUNTS`). Your Google account in Android System Settings is untouched and completely unaffected.

---

## 3. What Was Preserved (Safety Verification)

- **Zero destructive ADB commands executed:** No `pm clear`, no `adb uninstall`, no deletion of database rows, preferences, or WebView cookies.
- **Original pre-Reborn-X workspace backup created** outside the repository before any architectural changes.
- **Existing `com.nullveil.music.debug` sandbox remains intact** on the device alongside `com.nullveil.music`.

---

## 4. Permanent Fix Implemented in Reborn X

1. **First-Class Account Management in Profile (`NullVeilProfileScreen`) and Settings (`NullVeilSettingsScreen`)**
   - Displays live `AuthManager` session state: signed-in display name, email, `@channelHandle`, avatar, and active cookie health badge (`hasSupportedYouTubeAuthCookie`).
   - Direct actions for:
     - **Sign In with Google / YouTube Music** (`Screen.Login`)
     - **Switch Channel / Brand Account** (`Screen.SwitchChannel`)
     - **Token / Cookie Login** (`Screen.TokenLogin`)
     - **Refresh Account Session** (`AuthManager.fetchAndSaveAccountInfo()` + `resolveDelegatedSession()`)
     - **Safe Sign Out** (guarded by an explicit confirmation dialog; never automatic)
2. **Automated Regression Tests (`NullVeilProfileAndAccountTest`)**
   - Verifies supported auth cookie detection (`SAPISID`, `__Secure-3PAPISID`, `__Secure-1PAPISID`), rejection of invalid/empty cookies, active channel selection (`activeAccountDataSyncId`), and delegated brand-page resolution (`delegatedSessionIdFor`).

---

## 5. Safe Recovery Steps for the Developer

1. Open **Nullveil Music** (`com.nullveil.music`).
2. Tap the **Profile** tab in the bottom Floating Dock (or open **Settings -> YouTube Music Account**).
3. Tap **Sign In** to authenticate via YouTube Music WebView (or **Token Login** if transferring a session manually).
4. If you have multiple YouTube channels or a Brand Account, tap **Switch Channel** to select the exact channel whose library/playlists you want to sync.
5. Tap **Refresh Session** at any time to re-sync account metadata without logging out.
