# Security Policy

## Privacy-First Architecture

**Nullveil Music** operates as a local-first Android application:
- No proprietary backend servers or mandatory self-hosted infrastructure.
- No embedded advertising SDKs or third-party behavioral analytics trackers.
- Personal listening statistics, Time Capsule data, Vault pins/tags, and preferences remain stored locally on your device.
- Sensitive local credentials for optional external service integrations are encrypted on-device using Android Keystore (`AES-GCM`).

## Verifying Official Releases

Only install **Nullveil Music** APKs downloaded from official GitHub Releases:  
`https://github.com/lexxyxyforger/NullveilMusic/releases`

Before installing, verify the `SHA256` checksum published alongside the release binary:

```bash
sha256sum Nullveil-Music-Final.apk
```

## Reporting a Vulnerability

If you discover a security vulnerability, please do not disclose it publicly in an open issue before coordination. Report it privately via GitHub Security Advisories on this repository or contact the developer (`Nullveil`) directly through GitHub.
