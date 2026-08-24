# FeedNChat Downloads

This repository is the official public distribution channel for **FeedNChat for Windows**.

Official website: [feednchat.com](https://feednchat.com/)

FeedNChat is a desktop control room for streamers that combines live activity, cross-platform chat, session history, analytics, creator workflows, and a configurable in-game HUD.

> **Current channel: Preview**  
> FeedNChat is under active development. The available installer is intended for controlled testing and is not yet a production-ready public release.

## Download for Windows

[**Download the latest FeedNChat installer**](https://github.com/ugoliniriccardo/feednchat-releases/releases/latest/download/FeedNChat-Setup.exe)

The stable URL above always redirects to the installer attached to the latest published release. For version-pinned downloads, checksums, release highlights, requirements, and known limitations, visit the [Releases page](https://github.com/ugoliniriccardo/feednchat-releases/releases/latest).

## What you will find here

- Windows NSIS installers;
- version-specific release notes;
- SHA-256 checksum files;
- update metadata used by the desktop release pipeline.

The FeedNChat application source code, backend configuration, credentials, certificates, and environment files are intentionally **not** published in this repository.

## Verify your download

Download `SHA256SUMS.txt` from the same release as the installer, then run:

```powershell
Get-FileHash .\FeedNChat-Setup.exe -Algorithm SHA256
```

Compare the resulting hash with the value published in `SHA256SUMS.txt`. Only install FeedNChat packages obtained from this repository.

## Preview requirements

- Windows 10 or Windows 11, 64-bit;
- an internet connection;
- access to an approved FeedNChat preview environment or a locally running backend;
- borderless fullscreen or windowed mode when using the desktop HUD.

The preview installer is not yet Authenticode-signed. Windows may therefore display a Microsoft Defender SmartScreen warning. Digital signing is planned before the stable public release.

## Support and responsible reporting

For reproducible preview problems, open a [GitHub issue](https://github.com/ugoliniriccardo/feednchat-releases/issues) and include:

- FeedNChat version;
- Windows version;
- steps to reproduce;
- expected and observed behavior;
- non-sensitive diagnostics, when available.

Never publish passwords, OAuth tokens, PayPal credentials, private stream information, or personal data in an issue.

## Release policy

Published releases use semantic version tags such as `v0.59.0`. Every public build should include:

- a stable `FeedNChat-Setup.exe` landing-page asset;
- a versioned installer;
- `SHA256SUMS.txt`;
- update metadata when applicable;
- clear release highlights, system requirements, installation instructions, known limitations, and security notes.

Pre-release builds remain explicitly marked as preview software until the hosted production service, code signing, updater channel, and public onboarding are ready.