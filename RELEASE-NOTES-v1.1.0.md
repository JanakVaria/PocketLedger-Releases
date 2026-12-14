PocketLedger v1.1.0 brings the refreshed app interface to Android.

## What changed

- Four-card dashboard for spending, budget remaining, receivables, and amounts owed.
- Compact expense, contact, group, and budget screens with icon navigation.
- Full-screen forms with a fixed Save action, clear field labels, and personal/shared and split-mode tabs.
- Expense and repayment details, plus dedicated settings and backup/export pages.
- Existing day-first dates, Select all, safe contact deletion, financial calculations, and backups remain compatible.

## UI preview

Actual Android screenshots use fictional demonstration records. New installations start empty.

<a href="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.1.0/dashboard.png"><img src="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.1.0/dashboard.png" alt="Dashboard" width="240"></a>
<a href="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.1.0/expenses.png"><img src="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.1.0/expenses.png" alt="Expenses" width="240"></a>
<a href="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.1.0/expense-form.png"><img src="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.1.0/expense-form.png" alt="Expense editor" width="240"></a>

[View all nine UI screenshots](https://github.com/JanakVaria/PocketLedger-Releases/tree/main/screenshots/v1.1.0).

## Install or update

Download **PocketLedger.apk** below. Android 8.0 or newer is required. No GitHub account, subscription, or app account is needed.

For existing production installations, install this APK over the app to retain records. It uses the same permanent signing key as v1.0.0, application ID `com.pocketledger`, and versionCode `3`. Export a JSON backup first from **More → Backup & export → Export JSON backup**. Do not uninstall or clear storage to update.

For an older debug installation, first export and verify a JSON backup and retain a second copy. Then manually uninstall the debug app, install this release, and restore the JSON backup. Android cannot update across different signing keys.

## Verification

All 37 unit tests pass, debug/release assembly and lint pass with zero errors, and the UI flows were checked on an API 37 emulator. Existing records were unchanged after temporary UI test cleanup. The signed APK is non-debuggable and matches the pinned production certificate. Android 8.0 is the declared minimum; API 26 runtime and physical devices were not exercised.

Private source commit: `9fd55315e6f607320fbe8589be7654189ec0d0ab`.

APK SHA-256: `5e09a123f5d7345cdef1623140727634e880d76c3e76ee38c1896737edd01d70`.

The attached **SHA256SUMS** verifies the download. **SIGNING-CERTIFICATE.txt** identifies the permanent signer. Your ledger stays local; see the [installation and privacy documentation](https://github.com/JanakVaria/PocketLedger-Releases#privacy).
