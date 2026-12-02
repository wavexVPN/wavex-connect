# WAVEX Connect

The app for [WAVEX](https://github.com/wavexVPN/wavex), the source-available post-quantum VPN protocol.
**Open Networking. Private by Design.**

This repository holds the **downloads**. The protocol's source is public at
[wavex](https://github.com/wavexVPN/wavex) (core, gateway, CLI); the SDK the app is built on is at [wavex-sdk](https://github.com/wavexVPN/wavex-sdk).

## Download

**Windows 10 / 11 (64-bit):** [latest release](https://github.com/wavexVPN/wavex-connect/releases/latest) →
`WAVEX-Connect-<version>-windows-amd64.zip`

Builds marked *pre-release* are previews for testing.

## Install and connect

1. Unzip it anywhere and keep `wavex-connect.exe` and `wintun.dll` together.
2. Run `wavex-connect.exe`. The first time, Windows asks for administrator rights once, to install the app's
   background service; after that it opens without a prompt, and the kill switch can block traffic outside the tunnel.
3. Import the `.wavex` file from your server (Import, drag and drop, or paste), then **Connect**.

Don't have a server? Run your own in a few minutes: see [Run your own server](https://github.com/wavexVPN/wavex#run-your-own-server)
(`apt install wavex-gateway` / `dnf install wavex-gateway`, then `sudo wavex-gateway add NAME` for each device).

**"Windows protected your PC":** previews aren't code-signed yet. Click *More info*, then *Run anyway*.

## What it does

- All traffic through the tunnel, or only the server's network
- Kill switch: while connected, nothing leaves the PC outside the tunnel, even when the server stops answering.
  It runs in the background service, so closing the window doesn't switch it off
- DNS and IPv6 leak protection
- Several servers: import, rename, remove, switch in one click
- Live speed, data used and connection details

## Verify a download

Each release lists the SHA-256 of its zip in `SHA256SUMS`:

```powershell
Get-FileHash .\WAVEX-Connect-0.1.0-windows-amd64.zip -Algorithm SHA256
```

## Remove it

In the app: **Settings → Remove the WAVEX service**, then delete the folder.

## Feedback

Privacy: [PRIVACY.md](PRIVACY.md) (the app collects nothing and sends nothing to WAVEINNO).

Report problems in [Issues](https://github.com/wavexVPN/wavex-connect/issues). Security issues: see the
[WAVEX security policy](https://github.com/wavexVPN/wavex/security/policy).

---

Built by [WAVEINNO](https://waveinno.com).
