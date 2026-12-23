<p align="center">
  <img src="icon.png" alt="" width="96" height="96">
</p>

<h1 align="center">nChat for Windows</h1>

<p align="center">
  Private chat, end-to-end encrypted.<br>
  <a href="https://chat.nrose.io">chat.nrose.io</a>
</p>

<p align="center">
  <a href="https://github.com/nrose-dev/nchat/releases/latest"><b>Download the latest version</b></a>
</p>

This is where nChat for Windows is downloaded from. Each [release](https://github.com/nrose-dev/nchat/releases) holds its installer, `nChat-<version>-setup.exe`, for 64-bit Windows 10 or later. nChat on Android comes from Google Play, and on iPhone (soon) from the App Store.

## Before you start

nChat on a computer is linked to your phone, so you need nChat on your phone first. nChat is invite-only: ask someone who's on it to invite your number.

## Install

1. Open the [latest release](https://github.com/nrose-dev/nchat/releases/latest) and download `nChat-<version>-setup.exe` under **Assets**.
2. Run it. It installs nChat for you only, without asking for administrator rights.
   Windows may say "Windows protected your PC", as the installer isn't code-signed yet: choose **More info**, then **Run anyway**.
3. nChat opens on a QR code. On your phone, open nChat, tap **Profile**, then **Linked devices**, then **Link a device**, and point it at the code.

Your chats come over from your phone, still end-to-end encrypted.

## Updates

nChat looks for a new version when it starts and once a day. When there's one, a bar above the tabs says so: **Update** downloads it while you keep chatting, and **Restart** installs it. nChat only installs a download that matches what nChat's signed update file says, so nobody else can pass off their program as an update.

You can also run a newer installer from here yourself. It installs over the old one and keeps your chats.

## Check a download

Each release's notes give its installer's SHA-256. To compare, in PowerShell, in the folder you downloaded it to:

```powershell
Get-FileHash .\nChat-*-setup.exe -Algorithm SHA256
```

It lists each nChat installer there with its SHA-256.

## Uninstall

In Windows **Settings → Apps**, find nChat and choose **Uninstall**. Your chats stay on the PC, in `%LOCALAPPDATA%\nChat`, in case you install it again. To remove them too, unlink the PC on your phone (**Profile → Linked devices**), then delete that folder.

## Privacy and help

- [Privacy policy](https://chat.nrose.io/privacy): what nChat keeps, and for how long
- [What's new](https://chat.nrose.io/changelog) in each version
- [Delete your account](https://chat.nrose.io/delete-account)
- Questions or problems: [app-query@nrose.io](mailto:app-query@nrose.io)

nChat's source code isn't public. This repository holds only its Windows releases.
