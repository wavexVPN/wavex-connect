# WAVEX Connect

[![Latest release](https://img.shields.io/github/v/release/wavexVPN/wavex-connect?label=release&color=22b8ff)](https://github.com/wavexVPN/wavex-connect/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0a88fb)
![Android 8 and newer](https://img.shields.io/badge/Android-8%2B-31d6a0)
![Post-quantum](https://img.shields.io/badge/crypto-ML--KEM--768%20%2B%20X25519-7560fd)

The app for [WAVEX](https://github.com/wavexVPN/wavex), the source-available post-quantum VPN protocol.
**Open Networking. Private by Design.**

![WAVEX Connect: locations, connected, settings](docs/screenshots/hero.png)

This repository holds the **downloads** and the guides. The protocol's source is public at
[wavex](https://github.com/wavexVPN/wavex) (core, gateway, CLI); the SDK the app is built on is at [wavex-sdk](https://github.com/wavexVPN/wavex-sdk).

## Download

| Platform | Download | Size |
|---|---|---|
| **Windows** 10 / 11 (64-bit) | [WAVEX Connect 0.1.2](https://github.com/wavexVPN/wavex-connect/releases/tag/v0.1.2) → `WAVEX-Connect-0.1.2-windows-amd64.zip` | |
| **Android** 8.0 and newer | [WAVEX Connect 1.0.0](https://github.com/wavexVPN/wavex-connect/releases/tag/android-v1.0.0) → `WAVEX-Connect-1.0.0-android-arm64-v8a.apk` (almost every phone) or `…-armeabi-v7a.apk` (older 32-bit phones) | 4.5 MB |
| iPhone, Mac | Planned | |

## Two ways to connect

**With a WaveVPN account.** Choose **Sign in with WaveVPN**. Your browser opens [app.wavevpn.me](https://app.wavevpn.me):
log in there if asked and press **Authorize**, and the app is signed in. Then pick a country (or *Fastest location*)
and press **Connect**. The app never sees your password, and the device's WAVEX key is made on the device and never leaves it.

**With your own server.** Import the `.wavex` device file from your gateway (Import, drag and drop, or paste; on Android
also by opening or sharing the file to WAVEX Connect), then
**Connect**. Don't have one? Run your own in a few minutes: see [Run your own server](https://github.com/wavexVPN/wavex#run-your-own-server)
(`apt install wavex-gateway` / `dnf install wavex-gateway`, then `sudo wavex-gateway add NAME` for each device).

Both kinds sit side by side in the connection list; switch between them in one click.

## Install

### Windows

1. Unzip it anywhere and keep `wavex-connect.exe` and `wintun.dll` together.
2. Run `wavex-connect.exe`. The first time, Windows asks for administrator rights once, to install the app's
   background service; after that it opens without a prompt, and the kill switch can block traffic outside the tunnel.
3. Sign in with WaveVPN, or import a `.wavex` file, and connect.

**"Windows protected your PC":** the downloads aren't code-signed yet. Click *More info*, then *Run anyway*.

### Android

1. Download the `.apk` on your phone and open it. Android asks once to allow installs from your browser: allow it.
2. Open WAVEX Connect, sign in with WaveVPN or add a `.wavex` file, and press **Connect**. Android asks once to allow the VPN: tap **OK**.
3. Optional, the kill switch: **Settings → WAVEX Connect → Kill switch** opens Android's VPN settings. Turn on
   **Always-on VPN** and **Block connections without VPN**. WAVEX Connect then reconnects by itself after a restart.

Updates install over the old version and keep your connections: every release is signed with the same WAVEX key.

## Screenshots

| Connected | Locations | Settings | About |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/connected.png" width="200" alt="Connected: speed, data used, tunnel details"> | <img src="docs/screenshots/locations.png" width="200" alt="WaveVPN account, fastest location, recent and all countries"> | <img src="docs/screenshots/settings.png" width="200" alt="All traffic, kill switch, connect on start"> | <img src="docs/screenshots/about.png" width="200" alt="About WAVEX Connect and WAVEINNO"> |

**Android**

| Connected | Connections | Settings |
|:-:|:-:|:-:|
| <img src="docs/screenshots/android-connected.png" width="200" alt="Android: connected through WaveVPN in Mumbai, public IP, speed and tunnel details"> | <img src="docs/screenshots/android-connections.png" width="200" alt="Android: WaveVPN account, fastest location, countries and your own gateways"> | <img src="docs/screenshots/android-settings.png" width="200" alt="Android: all traffic, Android's own kill switch, connect on start"> |

## What it does

- **Post-quantum by default:** WAVEX with ML-KEM-768 + X25519, and new keys every two minutes
- **Sign in with WaveVPN:** in the browser (OAuth 2.0 with PKCE, bound to this PC), then every country with its flag,
  the fastest location, your recent ones on top, and your plan at a glance
- **All traffic** through the tunnel, or only the server's network
- **Kill switch:** while connected, nothing leaves the PC outside the tunnel, even when the server stops answering.
  It runs in the background service, so closing the window doesn't switch it off
- **DNS and IPv6 leak protection**
- **On Android too:** the same app on your phone, with Android's own always-on VPN and kill switch, a notification
  with a Disconnect button, and a 4.5 MB download
- **Keeps protecting from the tray:** closing the window while connected leaves the tunnel up; one copy runs at a time
- **Disconnect remotely:** "Disconnect remotely" in the WaveVPN portal disconnects this PC within seconds
- **See your server:** while connected with WaveVPN, the exact server you're on (e.g. `in-mum-03.vpn.wavevpn.me`) shows under the location
- **Several servers:** import, rename, remove and switch; live speed, data used and connection details

## Verify a download

Each release lists the SHA-256 of its files in `SHA256SUMS`:

```powershell
Get-FileHash .\WAVEX-Connect-0.1.2-windows-amd64.zip -Algorithm SHA256
```

```bash
sha256sum -c SHA256SUMS --ignore-missing    # the Android .apk, on Linux or macOS (shasum -a 256 on macOS)
```

The Android app is signed with the WAVEX Connect key (certificate SHA-256
`28d4bfa8032fcfe7910ba1e796afc9ca12c691018cc2e6e23917b83326bff6a8`); `apksigner verify --print-certs` shows it.

## Remove it

**Windows:** in the app, **Settings → Remove the WAVEX service**, then delete the folder.
**Android:** uninstall it like any app; it leaves nothing behind.

## Privacy and feedback

[PRIVACY.md](PRIVACY.md): no analytics, no telemetry, no ads. With your own server the app talks only to that server;
with a WaveVPN account, also to WaveVPN, and only what the account needs. Android backups never include the app's
data: device files and the sign-in hold keys that belong to that phone.

Report problems in [Issues](https://github.com/wavexVPN/wavex-connect/issues). Security issues: see the
[WAVEX security policy](https://github.com/wavexVPN/wavex/security/policy). Help with a WaveVPN account:
[support@wavevpn.me](mailto:support@wavevpn.me).

---

Built by [WAVEINNO](https://waveinno.com) · *Riding the wave of innovation*
