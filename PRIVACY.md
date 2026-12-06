# WAVEX Connect privacy policy

*Effective 3 December 2026 · WAVEINNO*

WAVEX Connect is an app that connects your device to a WAVEX VPN gateway. This policy says what the app does with
your data. In short: **no analytics, no telemetry, no ads.** With your own server, the app talks only to that server.
If you sign in with a WaveVPN account, it also talks to WaveVPN (a WAVEINNO service), and only for what the account needs.

## What the app sends, and to whom

- **Only to the gateway you choose.** The app connects to the WAVEX gateway named in a device file (`.wavex`) that
  you import. It sends your traffic through that gateway, encrypted, and nothing anywhere else.
- **A short device description**, such as "Windows 11 · WAVEX Connect 0.1.1", goes to that gateway when you connect,
  so its operator can recognise your device. It contains no name, account or hardware identifier.
- **No analytics, no telemetry, no ads.** Without a WaveVPN account, the app makes no connection to WAVEINNO or to
  any third party.

## If you sign in with WaveVPN (optional)

"Sign in with WaveVPN" is optional. When you use it, the app talks to WaveVPN's API (`api.wavevpn.me`):

- **Signing in** happens in your browser, on app.wavevpn.me; the app receives a sign-in token, never your password.
  (If you choose to type your email and password into the app instead, they go only to WaveVPN.)
- **This PC as one of your devices:** its name (as Windows shows it) and a public key. The matching private key is
  made on the PC and never leaves it.
- **When you connect:** the country you picked, so WaveVPN can choose a server. **While connected**, a check every
  few seconds that this PC's connection is still open, so "Disconnect remotely" in the portal can end it.
- **Your account's name and plan**, read to show them in the app.

WaveVPN's [privacy policy](https://wavevpn.me/legal/privacy) covers what WaveVPN does with this. Signing out removes
this PC from your devices.

Whoever runs the gateway (you, your organization or a VPN provider) is responsible for what happens to your traffic
there; their own privacy policy applies. WAVEX gateways keep no traffic logs by default.

## What the app keeps on your device

- **Device files** you import, with their private keys, in your user profile (`%APPDATA%\WAVEX Connect`).
  They never leave your device except as a connection to the gateway they name.
- **Settings** (which server, all traffic, kill switch, connect on start), in the same folder.
- **Your WaveVPN sign-in**, if you use it: the sign-in token and this PC's WaveVPN key, encrypted with Windows (DPAPI)
  so only your Windows account can read them, plus your email and recent countries, in the same folder.
- **Logs** of connection events (connected, disconnected, errors), on your device only
  (`%LOCALAPPDATA%\WAVEX Connect` and `%ProgramData%\WAVEX Connect`). They never contain keys or your traffic.

Uninstalling the app removes the service; you can delete the folders above to remove everything else.

**On Android** the same things stay in the app's private storage, which other apps can't read: device files,
settings and a short log (never keys or traffic). The WaveVPN sign-in token and the phone's WaveVPN key are
encrypted with a key held in the Android Keystore. Backups and phone-to-phone transfers leave all of it out.
The device description sent to gateways reads like "Android 13 · WAVEX Connect 1.0.0", and the phone's name in
your WaveVPN devices is the one Android shows. Uninstalling the app removes everything.

## Children

The app is not directed at children and collects no personal information from anyone beyond what a WaveVPN
account holder chooses to use, as described above.

## Changes and contact

If this policy changes, the new version will be published here with a new date. Questions:
[WAVEX Connect issues](https://github.com/wavexVPN/wavex-connect/issues) or [waveinno.com](https://waveinno.com).
