# Security Policy

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub Issues.**

Instead, email **howweirdstudios@gmail.com** with:

- The Oddley version (shown under **? › About Oddley** or on the unlock screen) and Windows version
- Clear steps to reproduce the issue
- A brief description of the potential impact

**Never** attach real financial data files, backups, passphrases, recovery keys, or third-party API tokens.

## Security Design Overview

Oddley is built as a local-first desktop application:

- **Encrypted at rest:** Financial data is stored locally in an SQLCipher-encrypted SQLite database unlocked only with your passphrase or one-time recovery key (which is never stored electronically).
- **Offline by default:** No telemetry is collected and no financial data is stored on our servers. Nothing leaves your computer until you explicitly enable **Allow online services** in Settings (once enabled, daily signed update checks run by default unless turned off, while security price lookups and bank sync also require your own credentials).
- **Signed updates:** In-app update checks fetch `update.json` over HTTPS, verify its Ed25519 signature against keys pinned inside the application, and verify the downloaded installer's exact byte size and SHA-256 checksum before running it.
