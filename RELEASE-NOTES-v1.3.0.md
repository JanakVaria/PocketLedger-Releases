PocketLedger v1.3.0 introduces verified app updates through GitHub Releases.

## New
- Automatic launch and background checks, limited to once every 24 hours.
- Material 3 update dialog with installed/latest versions, release notes, Update now, a 24-hour reminder, and Skip this version.
- Optional update notifications with duplicate prevention and per-version preferences.
- More → App Updates: manual checks, last successful check, automatic-check and notification switches.
- Download progress, cancellation/retry, and verification of checksum, package, versionCode, semantic version and the original signing certificate before Android installation confirmation.

## Install this version once manually
Existing versions before v1.3.0 cannot detect updates. Download PocketLedger.apk below and install it over your existing production app. Export a JSON backup first; do not uninstall or clear storage. Future releases will be detected automatically after this version is installed. Notifications are opt-in; automatic checks default to enabled. Downloads and installation require your action.

Requires Android 8.0+. Retains application ID com.pocketledger, the original signer, ledger/backup formats and all saved records. VersionCode is 6. Debug installations require the documented JSON export/verify/uninstall/install/restore migration because their signing key differs.

## Privacy
Ledger functionality remains available offline. Only public GitHub release metadata and update files are requested over HTTPS; no financial records, contacts or backups are sent. GitHub receives ordinary connection information such as IP address. No API token, analytics or paid service is used. Android manages installation-source and notification permissions.

## Verification
70 unit tests pass. Debug/release builds and lint pass with zero errors (11 existing warnings). Five emulator test stages covered persistence/rate limits, APK verification, background notifications, a simulated newer download, and full ledger/preference retention after native installation. The API 37 Settings permission page opened but stalled; the test harness granted source permission through ADB before completing native installation. Physical devices and API 26 runtime were not exercised.

Source commit: `4dccef09a2584f65623f50669c22fcb20a72f482` (private).
APK SHA-256: `77b3ee87debae8304ef1f461e8f6600b66b741f661262507948073f47526ecf2`.

See the attached SHA256SUMS and SIGNING-CERTIFICATE.txt for verification.
