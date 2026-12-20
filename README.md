# Droid Soft POS — installers and automatic updates

This repository holds only the **finished** Droid Soft POS installers and the automatic updates the apps download.
There is **no source code** here (that is in a separate private repository).

## Download the newest version

Open **[Releases → Latest](https://github.com/deeduampofo026-cpu/droid-soft-pos-updates/releases/latest)** and download:

| File | For |
|---|---|
| `Droid-Soft-POS-Setup-<version>.exe` | Windows 10 and 11 computers |
| `Droid-Soft-POS-<version>.apk` | Android phones and tablets (Android 8 or newer) |

Once installed, the program keeps itself up to date: it checks for updates every few hours when it has internet.
After the 30-day trial it needs a licence key from Droid Soft.

## What else is in each release

- `update.json` — the signed notice the apps read: which version, which files, and each file's SHA-256 fingerprint.
  It is signed with Droid Soft's update key; the apps refuse anything not signed with it, and any file whose
  fingerprint does not match.
- `Droid-Soft-POS-windows-<version>.update` and `Droid-Soft-POS-android-<version>.update` — small code-only updates
  (about 1 MB) that the apps use when they can, instead of the full installer.

Releases are made with `npm run release` from the private project; please do not upload or edit files here by hand.
