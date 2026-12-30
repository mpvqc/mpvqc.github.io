---
title: "Installation and updating"
description: "Get mpvQC running on Windows or Linux, then keep it up to date."
draft: false
---

## Windows

### Install {#install-on-windows}

1. Download the ZIP ending in `-win-x86_64.zip` from the
   [latest release](https://github.com/mpvqc/mpvQC/releases/latest).
2. Extract it and open `mpvQC.exe`.

You don't need to install anything else.

### Update {#update-on-windows}

**Before you update:** This resets your preferences, playback settings and keyboard shortcuts.
Your backups, screenshots and export templates stay available.

1. Close mpvQC.
2. Download the new ZIP and extract it into a **separate folder**. Leave the old folder unchanged.
3. Copy `appdata` from the old folder into the new one.
4. In the **new copy of `appdata` only**, delete `settings.ini`, `mpv.conf` and `input.conf` if they're there.
   Leave everything else alone.
5. Open the new `mpvQC.exe`.

## Linux

### Install {#install-on-linux}

1. Set up [Flatpak](https://flatpak.org/) if you haven't already.
2. Download [mpvQC.flatpakref](https://mpvqc.github.io/mpvQC-flatpak/mpvQC.flatpakref) and open it with your software manager.
3. Open **mpvQC** from your application menu.

### Update {#update-on-linux}

Update mpvQC through your software manager.

### Terminal alternative

To install mpvQC for your account, run:

```sh
flatpak install --user https://mpvqc.github.io/mpvQC-flatpak/mpvQC.flatpakref
```

To launch it, run:

```sh
flatpak run --user io.github.mpvqc.mpvQC
```
