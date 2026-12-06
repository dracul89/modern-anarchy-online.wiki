Welcome to the Modern Anarchy Online wiki.

Modern Anarchy Online is a new client for Anarchy Online, written in Rust. It reads everything it shows from an
installed copy of the game and comes with no game files of its own.

## Pages

- [[Common issues]]: what to do when the client will not start, finds no graphics device, cannot find the game, and so on.
- [[Environment variables]]: custom textures and models, and graphics switches for the Raspberry Pi and other small devices.
- [[Where files are kept]]: settings, crash log, screenshots and chat logs.
- [[Reporting a problem]]: what to send with a bug report.

## Links

- Downloads: [latest release](https://github.com/dracul89/modern-anarchy-online/releases/latest)
- What changed in each release: [CHANGELOG.md](https://github.com/dracul89/modern-anarchy-online/blob/main/CHANGELOG.md)
- System requirements: [README](https://github.com/dracul89/modern-anarchy-online#system-requirements)
- Linux and macOS notes: [docs/PLATFORMS.md](https://github.com/dracul89/modern-anarchy-online/blob/main/docs/PLATFORMS.md)
- Questions and testing: [Discord](https://discord.gg/etFuqTMvH)

## Which download do I need?

| You have | Download |
|---|---|
| Windows 10 or 11 on a normal PC | `windows-x64-setup.exe` (installer) or `windows-x64.zip` |
| Windows on an ARM processor | `windows-arm64-setup.exe` or `windows-arm64.zip` |
| Linux on a normal PC | `linux-x86_64.AppImage` (one file) or `linux-x86_64.tar.gz` |
| Linux on ARM (Raspberry Pi 5 and similar) | `linux-aarch64.AppImage` or `linux-aarch64.tar.gz` |
| A Mac with Apple silicon (M1 and later) | `macos-arm64.dmg` |
| An Intel Mac | `macos-x86_64.dmg` |

`SHA256SUMS.txt` holds the checksum of every file, to check a download against.

Linux and macOS builds are made by GitHub's machines but have hardly been played. Reports from those systems are
very welcome.
