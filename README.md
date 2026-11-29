# Oddley

**Oddley** is a local-first, encrypted personal finance manager for Windows and Linux, made by **How Weird Studios, LLC**. It runs on your own computer in its own desktop window, keeping your accounts, transactions, budgets, reports, and settings tucked safely in one encrypted file that only your passphrase opens.

No cloud account, no subscription servers, and no telemetry. Oddley starts completely offline — nothing goes online until you turn on **Allow online services** (which enables daily signed update checks by default, and lets you opt in to price lookups and bank sync).

> **Download:** Get the latest release on the **[Latest release](https://github.com/HowWeirdStudios/oddley-releases/releases/latest)** page:
> - **Windows:** `Oddley-<version>.zip` (installer + offline user guide) or `Oddley-<version>-setup.exe` (installer only)
> - **Linux (x86_64):** `Oddley-<version>-linux-x64.tar.gz` (per-user `install.sh` + offline user guide)
>
> *GitHub automatically adds `Source code (zip)` and `Source code (tar.gz)` links to every release page — ignore those. This repository contains no Oddley source code (only installers, release notes, and documentation).*


---

## About this repository

This repository hosts the official Windows and Linux releases for Oddley:

- Compiled Windows installers (`Oddley-<version>-setup.exe`) and Windows release zips (`Oddley-<version>.zip`)
- Compiled Linux x86_64 bundles (`Oddley-<version>-linux-x64.tar.gz`) with per-user `install.sh` and the offline user guide
- Signed update manifests (`update.json`) and release notes
- Issue tracking for bug reports and feature requests

Download the latest release from **[Latest release](https://github.com/HowWeirdStudios/oddley-releases/releases/latest)** (or browse all versions under **[Releases](https://github.com/HowWeirdStudios/oddley-releases/releases)**). Oddley's source code is proprietary and kept separately — GitHub's automatic `Source code (zip)` and `Source code (tar.gz)` links on a release only contain this repository's documentation and can be ignored.

---

## What Oddley does

- **Encrypted & local-first:** Your data lives in an SQLCipher-encrypted database unlocked only with your passphrase or a one-time recovery key (never stored electronically). Rotate your encryption keys anytime, make encrypted backups whenever you like (with notes so you know which is which) or automatically when locking, and restore any backup straight from the app or the unlock screen.
- **Use across multiple PCs:** Keep your data file in any cloud-synced folder (such as Google Drive, OneDrive, or Dropbox) and open it on any of your computers — one PC at a time, guarded by a checkout lock so two machines never step on each other.
- **Accounts & registers:** Track checking, savings, credit card, cash, investment (detailed transaction tracking or simple statement snapshots), asset, and liability accounts. Enter and edit inline in a register with running balances, monthly groups, a today line, a live summary strip, customizable columns, widths, row heights, and a second-line memo option, plus bulk actions across multiple rows, splits, and linked two-sided transfers.
- **Search & filtering:** Search inside a single register or across every account at once by payee, memo, check number, category, amount, date range, cleared status, security, or investment action — and export the matching list to CSV.
- **Categories, budgets & reports:** Organize income and spending up to five levels deep with Essential/Discretionary labels, tax-related tags, category merging, and a Tidy up screen for spotting duplicates and unused entries. Plan with multiple budgets (monthly or yearly targets, rollover, and Fill from history), and explore Spending (by category or need), Income vs. expense, Net worth, Portfolio, and Realized gains reports with drill-down to transactions, period comparisons, saved setups, CSV export, and printing.
- **Reconciling & recurring:** Reconcile accounts against bank or card statements — or against a synced bank balance — with progress saved across sessions, reconcile reminders, and undo for the latest reconciliation. Set up recurring bills, paychecks, and transfers to enter automatically on unlock or wait for review, preview projected balances in the register, and accept suggested schedules from your history.
- **Import & export:** Bring in **QIF**, **OFX**, **QFX**, **CSV**, and Oddley's own full data export through a guided review with duplicate detection, transfer pairing, and full undo. Export transactions as CSV or QIF, save a full JSON archive, or generate an annual Tax summary.
- **Optional online services (off by default):** Turn on **Allow online services** under **Settings › Online services** if you want to fetch end-of-day security prices (using your own Tiingo API token), sync bank transactions (via Plaid, always held for your review before reaching a register), or check for signed app updates.
- **Themes & appearance:** Choose Light, Dark, or System mode, pick from five built-in themes (**Default**, **High contrast**, **Harbor**, **Meadow**, and **Hearth**), and customize register, account, and chart colors with built-in contrast warnings. Your appearance travels in your data file, so every PC looks and feels the same.

---

## Installing on Windows

- **Requirements:** Windows 11 or recent Windows 10 (64-bit) with **Microsoft Edge WebView2** (already built into Windows 11 and recent Windows 10; if it's missing, the installer will let you know and point you to Microsoft's download).
- **Download:** Grab `Oddley-<version>.zip` from the **[Releases](https://github.com/HowWeirdStudios/oddley-releases/releases)** page (it includes `Oddley-<version>-setup.exe` and `Oddley-user-guide.html`), or download `Oddley-<version>-setup.exe` directly.
- **No admin rights needed:** The installer installs just for your Windows user account.
- **Windows SmartScreen notice:** Because the installer isn't yet signed with a code-signing certificate, Windows may show *"Windows protected your PC"*. Choose **More info**, then **Run anyway**.
- **User guide:** The full guide ships inside the `.zip` as `Oddley-user-guide.html`, gets added to your Start menu as **Oddley user guide**, and lives inside the app under **? › User guide**.

---

## Installing on Linux

- **Requirements:** 64-bit Linux (`x86_64`, glibc 2.35+ — Ubuntu 22.04+, Debian 12+, Fedora, Arch, openSUSE) with system **GTK 3** and **WebKitGTK** (`4.1` or `4.0`). Most desktop installs already have them; if not, `install.sh` prints the exact package command for your distro.
- **Download & install:** Grab `Oddley-<version>-linux-x64.tar.gz` from the **[Releases](https://github.com/HowWeirdStudios/oddley-releases/releases)** page, unpack it (`tar -xzf Oddley-<version>-linux-x64.tar.gz`), and run `./install.sh` inside the extracted folder.
- **No `sudo` needed:** Installs just for your user into `~/.local/opt/oddley`, links `~/.local/bin/oddley`, and adds **Oddley** and **Oddley user guide** to your applications menu (and optionally your Desktop).
- **User guide:** Included in the archive as `Oddley-user-guide.html`, added to your applications menu as **Oddley user guide**, and available inside the app under **? › User guide**.

---

## Updating & uninstalling

- **In-app updates:** With **Allow online services** turned on, Oddley checks for updates once a day after unlock by default — or whenever you click **Check for updates** — under **Settings › Online services › Updates**, where you can also turn automatic checks off. Before installing anything, Oddley verifies the Ed25519 signature on `update.json` and the installer's SHA-256 checksum and byte size, locks your data file cleanly, and hands off to the installer.
- **Manual updates:**
  - **Windows:** Download the newer installer and run it over the old one.
  - **Linux:** Download and unpack the newer `.tar.gz`, then run `./install.sh`.
  Your data files, backups, and settings stay right where they are.
- **Multi-PC reminder:** Update every PC that shares a data file. Once a newer version opens a data file, older versions cannot open it.
- **Uninstalling:**
  - **Windows:** Remove Oddley from Windows **Settings › Apps**.
  - **Linux:** Run `~/.local/opt/oddley/uninstall.sh`.
  Uninstalling removes the program only — your data files, backups, and settings stay untouched.

---

## Feedback, security & license

- **Bugs & feature ideas:** Open an issue on **[Issues](https://github.com/HowWeirdStudios/oddley-releases/issues)**. Please **never** post real financial data files, backups, passphrases, recovery keys, or account numbers in an issue.
- **Security vulnerabilities:** Please report security issues privately — see [`SECURITY.md`](SECURITY.md).
- **License:** Oddley is licensed under [`EULA.txt`](EULA.txt). Copyright © 2026 How Weird Studios, LLC. All rights reserved.
