# VSM - VRChat Storage Manager

A self-contained Windows desktop app to organise your VRChat avatars, assets,
files, images and projects. Offline, no account, everything searchable.

**[Download and documentation](https://encore.tauras.io/vsm/)**

## Install

1. Download the latest `VSM_x.y.z_x64-setup.exe` from [Releases](../../releases/latest).
2. Run it. Windows SmartScreen will report an unknown publisher - click
   **More info -> Run anyway**. The installer is not code-signed yet.
3. Install per-user. No admin prompt, no account, no sign-in.
4. On first run the library is created at `%APPDATA%\com.vsm.storage`.
   You can move it to another drive in Settings -> Library.

Requires Windows 10/11 with the WebView2 runtime (preinstalled on current Windows).

## Updates

The app checks for updates itself and installs them in one click.

## This repository

Distribution only: release notes and installers. **The source code is not
published.** See [SECURITY.md](SECURITY.md) for reporting a vulnerability
privately, and the issue templates for bugs and feature requests.

## License

MIT - see [LICENSE](LICENSE).