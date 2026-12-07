# Simmuse — downloads

**Simmuse by Saju Rai** is a desktop AI workspace: research, write, plan and finish real work inside your projects, using your own AI key.

This repository only holds the installers. Download the latest version from **[simmuse.pro/download](https://simmuse.pro/download/)** or from the [Releases](../../releases/latest) page.

| System | File |
| --- | --- |
| Windows 10 / 11 (64-bit) | `Simmuse-Setup-Windows-x64.exe` |
| macOS (Apple silicon, M1 or newer) | `Simmuse-macOS-arm64.dmg` |
| Linux (64-bit, Ubuntu/Debian and similar) | `Simmuse-Linux-x86_64.AppImage` or `Simmuse-Linux-amd64.deb` |

## Before you install

- **Beta software.** Expect rough edges and please report problems.
- **Not yet code-signed.** Windows may show "Windows protected your PC" (choose **More info → Run anyway**), and on a Mac, right-click the app and choose **Open** the first time. If macOS says the app is "damaged", run `xattr -cr /Applications/Simmuse.app` in Terminal. Only do this if you downloaded the file from simmuse.pro or this page.
- **Check the file (optional).** Each release includes `SHA256SUMS.txt`. In PowerShell: `Get-FileHash .\Simmuse-Setup-Windows-x64.exe`; on Mac/Linux: `shasum -a 256 <file>`.
- **Problems?** [Open an issue](../../issues/new) or email sajuraiteam@gmail.com. Never include your API key.
- **You need your own AI key** — for example a free Google Gemini key. It is stored only on your computer, encrypted by your system's keychain, and sent only to that AI provider.

## Credits

© 2026 Saju Rai. Simmuse is based on Hermes Agent, © 2025 Nous Research (MIT License).
