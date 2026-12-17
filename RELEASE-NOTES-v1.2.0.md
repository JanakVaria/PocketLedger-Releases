PocketLedger v1.2.0 adds repayments linked to specific expenses.

## New

- Record one payment against several expenses, with full or partial amounts for each.
- Select all outstanding contributions and use their total, or keep a general remainder.
- View allocated paid/remaining amounts and linked payments in expense details.
- Start a repayment from an expense with the person and amount prefilled.
- Linked expenses are protected from deletion or edits that invalidate allocations.

Existing repayments remain general until you edit them to assign expenses. General payments affect net balances but do not automatically settle individual expense contributions. Spending and budgets are unchanged.

## Install or update

Requires Android 8.0+. Install **PocketLedger.apk** over the existing production app to retain data. Export a JSON backup first; do not uninstall or clear storage. The same production signer and app ID `com.pocketledger` are retained; versionCode is `4`.

New JSON backups use **format 2**, preserving allocations. This version restores formats 1 and 2; older app versions cannot restore format 2 backups. Repayment CSV adds allocation and unallocated-amount columns.

For older debug installations, export and verify JSON and keep another copy before manually uninstalling debug, installing production, and restoring. Different signing keys cannot update in place.

## Verification

49 unit tests pass. Debug/release builds and lint pass with zero errors; dependency-update warnings remain. On an isolated API 37 emulator, verified old-ledger upgrade, a payment across three expenses, partial edits, linked details, deletion protection, prefilled repayment, signed reinstall retention, and JSON export/restore. Physical devices and API 26 runtime were not exercised.

Private source commit: `c7c3d0b5e06c275a5c21e0202ac3bef21fc3671b`.

APK SHA-256: `a2220c06038efdca941d2dbfd236fe8e61601000bdebfd9257adcced0353bb1b`.

## UI preview

Actual Android screenshot with fictional records:

<img src="https://raw.githubusercontent.com/JanakVaria/PocketLedger-Releases/main/screenshots/v1.2.0/expense-payments.png" alt="Expense contribution paid and remaining amounts" width="300">

[Full UI gallery](https://github.com/JanakVaria/PocketLedger-Releases#ui-preview) · [Installation and privacy](https://github.com/JanakVaria/PocketLedger-Releases)
