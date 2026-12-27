# 2FA Vault

[简体中文](README.md) | **English**

A **single-file, zero-network, completely offline** browser-based 2FA (TOTP) and lightweight credential vault. Open `2fa-vault.html` directly in any modern browser—no installation, no backend server, and no external CDN requests. All secrets, notes, optional login passwords, and refresh tokens stay locally in your browser.

## Preview

| Desktop (Light Mode) | Mobile (Dark Mode) |
| :---: | :---: |
| <img src="docs/desktop-light.png" alt="2FA Vault Desktop Light Mode" width="600"> | <img src="docs/mobile-dark.png" alt="2FA Vault Mobile Dark Mode" width="210"> |

## Key Features

### V1.3 Migration and Management
- **Offline import** lets you preview unencrypted JSON from Aegis, 2FAS, or Bitwarden and `otpauth://` text from Ente Auth in Backup & Restore. Bitwarden logins also import any saved passwords.
- **Two-way Google Authenticator migration** supports multi-page QR imports and QR exports for all accounts or the current filter. These codes contain plaintext secrets and omit custom periods. Use standard `otpauth://` links for accounts with periods other than 30 seconds.
- **Filters and bulk actions** prioritize groups and platforms with multiple accounts in large vaults. Expand the list to see other platforms. Select accounts to group, pin, unpin, or delete them together. You can undo a batch deletion for 25 seconds.
- **Privacy and local checks** include `Alt+H` to toggle blurring of current and next codes. In Settings, check for duplicate or short secrets, reused login passwords, and missing account names. Compare the device’s local time and UTC side by side.

### Offline Security & Reliability
- **Single-File, Zero Network & Offline CSP**: Bundles offline QR decoding (`jsQR`), QR generation (`qrcode-generator`), embedded fonts, and dual Web Crypto + pure-JS cryptographic engines (with async chunked pure-JS PBKDF2 to keep the UI responsive), enforced by a strict offline Content Security Policy so everything runs cleanly offline and over `file://`.
- **Optional Master Password Lock**: Protects secrets, login passwords, refresh tokens, and notes in browser local storage using `AES-256-GCM` with `PBKDF2-HMAC-SHA256`, supporting inactivity auto-lock, automatic masking when switching tabs, and instant manual lock. New master passwords and newly exported encrypted backups use 600,000 PBKDF2 iterations. Older encrypted data is read using its original iteration count.
- **Local `file://` Storage Note**: When opened directly from disk (`file://`), local storage isolation and persistence vary by browser—other local pages, browser profile changes, moving the HTML file, or clearing site data can affect access or security. Once you save real accounts, enabling **Master Password Lock** in **Settings** and exporting encrypted backups regularly is strongly recommended.
- **Data Integrity Safeguards**:
  - Distinguishes read errors, unavailable storage, write failures, and multi-tab write conflicts; preserves original data on errors with raw export and retry options.
  - Confirmation prompt before deleting accounts plus a **25-second multi-item undo stack** (restore multiple consecutive deletions in order).
  - Double password confirmation and estimated vault size indicator for encrypted backups; built-in **Read-Only Backup Verification** validates decryption and compares differences against your current vault without writing data; restore preview highlights ready, duplicate, and invalid records.

### Fast Import & Daily Workflow
- **Two-Step Smart Import & Batch Text Workflow**:
  - Paste delimited credentials such as `account---password---secret` or `account---password---secret---refresh token` (supports `---`, `|`, `:`, `,`, spaces, tabs, key-value labels, and multi-line blocks), automatically recognizing common OAuth refresh tokens (Microsoft, Google, JWT, prefixed/opaque) without misfiling them into notes.
  - Pasting multiple lines automatically offers a batch preview with invalid and ambiguous rows clearly flagged.
  - Supports `otpauth://` URIs, raw Base32 keys, Google Authenticator `otpauth-migration://` batch exports, and uploading, dragging, or pasting (`Cmd/Ctrl+V`) QR screenshots.
  - Live TOTP preview with countdown and quick platform presets with automatic icons.
- **Built for Everyday Speed**:
  - Supports **SHA-1 / SHA-256 / SHA-512**, **6-digit / 8-digit** codes, and custom refresh periods (5–300s); recalculates fresh codes at the exact moment you click copy.
  - Always-visible next-period code (click to copy) and non-shifting amber warning during the final 5 seconds.
  - One-click **Combo Copy** on every card and list row (defaults to `account---password---secret`, customizable in Settings with delimiter, Base32 secret vs. live code, service name, labels, refresh token, and note options), plus batch export in Backup & Restore for combo text or standard `otpauth://` URI lists.
  - Press `/` or `Cmd/Ctrl+K` to search, `Enter` to copy the first matching code, `Shift+Enter` for combo copy, and `Esc` to clear; filter by pinned status, platform, or group, and sort by Custom Order, Name A–Z, Last Updated, or Date Added.
  - Grid and List views show the date added. Hover over it to see the time added to the second. The Edit dialog shows the exact time added and, when the timestamps differ by at least 60 seconds, the exact time last updated.
  - Grid & List views, Light / Dark / Auto themes, **bilingual UI (`简体中文` / `English`, auto-detected & switchable in Settings)**, and drag-and-drop / long-press / keyboard (`Alt+↑/↓`) reordering.
  - Optional login password and Refresh Token (`RT` strip) storage with one-click copy and automatic re-masking after 30 seconds or when switching tabs.

## Getting Started

1. Download [`2fa-vault.html`](2fa-vault.html) to a permanent folder on your device.
2. Open it directly in Chrome, Edge, Safari, or Firefox, and bookmark it for daily access.
3. Sample demo accounts appear on first launch—click **Clear Demos** at the top to start adding your own accounts.

> **Important Notes**
> - Accounts are stored in your browser's local storage; `2fa-vault.html` itself contains only application code, not your saved accounts.
> - Before switching devices, moving the file path, changing browser profiles, using private windows, or clearing site data, export an encrypted backup (`.2favault.json`) via **Backup** and optionally verify it with **Verify Backup (Read-Only)**.
> - If you store login passwords or refresh tokens alongside 2FA secrets, enabling **Master Password Lock** in **Settings** is strongly recommended.

## License

Released under the [MIT License](LICENSE). Bundled offline assets retain their respective licenses: `jsQR` (Apache-2.0), `qrcode-generator` (MIT), and embedded `Google Sans` / `Google Sans Code` font subsets (SIL Open Font License 1.1).
