# WAVEX Connect privacy policy

*Effective 2 December 2026 · WAVEINNO*

WAVEX Connect is an app that connects your device to a WAVEX VPN gateway. This policy says what the app does with
your data. In short: **the app collects nothing about you and sends nothing to WAVEINNO.**

## What the app sends, and to whom

- **Only to the gateway you choose.** The app connects to the WAVEX gateway named in a device file (`.wavex`) that
  you import. It sends your traffic through that gateway, encrypted, and nothing anywhere else.
- **A short device description**, such as "Windows 11 · WAVEX Connect 0.1.0", goes to that gateway when you connect,
  so its operator can recognise your device. It contains no name, account or hardware identifier.
- **No analytics, no telemetry, no ads, no accounts.** The app makes no connection to WAVEINNO or to any third party.

Whoever runs the gateway (you, your organization or a VPN provider) is responsible for what happens to your traffic
there; their own privacy policy applies. WAVEX gateways keep no traffic logs by default.

## What the app keeps on your device

- **Device files** you import, with their private keys, in your user profile (`%APPDATA%\WAVEX Connect`).
  They never leave your device except as a connection to the gateway they name.
- **Settings** (which server, all traffic, kill switch, connect on start), in the same folder.
- **Logs** of connection events (connected, disconnected, errors), on your device only
  (`%LOCALAPPDATA%\WAVEX Connect` and `%ProgramData%\WAVEX Connect`). They never contain keys or your traffic.

Uninstalling the app removes the service; you can delete the folders above to remove everything else.

## Children

The app is not directed at children and collects no personal information from anyone.

## Changes and contact

If this policy changes, the new version will be published here with a new date. Questions:
[WAVEX Connect issues](https://github.com/wavexVPN/wavex-connect/issues) or [waveinno.com](https://waveinno.com).
