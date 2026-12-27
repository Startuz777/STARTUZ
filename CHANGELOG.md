# Changelog

## STARTUZ 1.3.58
- DoH requests to the STARTUZ gateway are signed with the device hardware key (Key Attestation, bound to the account).
- Beta update channel lists up to 100 releases.
- Gateway rejects unsigned requests (`403 device_required`).

## STARTUZ 1.3.57
- In-app feedback goes to the STARTUZ server (no public relay); panel and Telegram bot read it from the server.
- StrongBox attestation with TEE fallback.
- APK signed with Signature Scheme v3 (alongside v2).
- Privacy policy update.

## STARTUZ 1.3.56
- Security hardening: update verification (SHA-256 + signing certificate), no redirects, boot receiver hardening.

## STARTUZ 1.3.55
- Brand-specific autostart hints, "Open" button in Access, TEE-less attestation accepted.

## STARTUZ Control 1.3.29
- Fixed panel self-update (GitHub redirects, allowlisted hosts).

## STARTUZ Control 1.3.28
- Feedback screen and notifications read from the STARTUZ server; signature scheme v3.

## STARTUZ Control 1.3.27
- Secrets encrypted with Android Keystore, backup requires password, R8, certificate pinning.
