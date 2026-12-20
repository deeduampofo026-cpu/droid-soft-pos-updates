# Droid Soft POS — automatic updates

This repository delivers **automatic updates** to copies of Droid Soft POS that Droid Soft has already installed.
There is no source code here.

## Want Droid Soft POS?

Droid Soft POS is installed and set up by Droid Soft. **Call 057 660 3898** (Accra, Ghana), or visit
[deeduampofo026-cpu.github.io](https://deeduampofo026-cpu.github.io/).

## What is in each release

- `update.json` — the signed notice the installed apps read: which version, which files, and each file's SHA-256
  fingerprint. It is signed with Droid Soft's update key; the apps refuse anything not signed with it.
- The update files the apps download by themselves (small code updates, and full packages when needed).

Releases are made by Droid Soft; please do not upload or edit files here by hand.
