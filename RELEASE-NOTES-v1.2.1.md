PocketLedger v1.2.1 makes expense details easier to scan and track.

## Changes

- Two distinct sections: a compact expense overview and individual participant cards.
- Overview includes the title, full amount, date, category, payer, group, notes, **Contributions covered**, and **People paid**.
- The payer's own contribution counts as covered immediately. Zero-value shares show **No payment needed** and are excluded from the paid-count denominator.
- Search participants by name, ignoring case, with clear and no-results states. Searching never changes the overview totals.
- Prominent participant names and amounts with **Unpaid**, **Partially paid**, **Paid**, and **Paid upfront** labels.
- Unpaid participants appear first, partial payments next, and covered participants last; names are alphabetical within each group.
- Linked repayments appear inside the corresponding participant card.
- Saving or cancelling a repayment started from an expense returns to its refreshed details and preserves the search.

General repayments remain excluded from expense-level covered totals until explicitly allocated. Existing financial calculations, protected deletion, and backup formats are preserved.

## Install or update

Requires Android 8.0+. Install **PocketLedger.apk** over the existing production app to retain records. Export a JSON backup first; do not uninstall or clear storage. Uses the original production signing key, application ID `com.pocketledger`, and versionCode `5`.

No database or backup migration is needed. Backups remain format 2; format 1 imports are supported. App versions before v1.2.0 cannot restore format 2 backups.

For a debug installation, export and verify JSON and keep a second copy before manually uninstalling debug, installing production, and restoring. Android cannot update across different signing keys.

## Verification

57 unit tests pass. Debug/release builds and lint pass with zero errors; 11 dependency-update warnings remain. On a disposable API 37 emulator, verified payer-inclusive totals, a long participant list, search/clear/no-results, partial-card amounts, and repayment save/cancel with refreshed totals and preserved search. Light and dark layouts were reviewed at approximately 412dp and 360dp, including large amounts and long names. Physical devices and API 26 runtime were not exercised.

Private source commit: `464c82c9af69663b78f56bab60fb9ece2f0a2e89`.

APK SHA-256: `9d4938be4dbd435821d14635bee1c32f71c8af74bc63f4950a7d05f445d973e8`.

## UI preview

Actual Android screenshots with fictional records:

<img src="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.2.1/overview.png" alt="Compact expense overview and participant cards" width="260">
<img src="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.2.1/participant.png" alt="Search and partial participant payment" width="260">

[Installation and privacy](https://github.com/JanakVaria/PocketLedger-Releases) · [Full UI gallery](https://github.com/JanakVaria/PocketLedger-Releases#ui-preview)
