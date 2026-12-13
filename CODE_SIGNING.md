# Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

SnapFloat has applied to SignPath Foundation to sign its Windows releases. Until the project is approved, `SnapFloat.exe` and `SnapFloat-Setup.exe` are unsigned, and Windows SmartScreen warns about them.

## What gets signed

Only the Windows files attached to a [GitHub release](https://github.com/shaurya-8055/snapfloat/releases):

- `SnapFloat.exe`, the portable app
- `SnapFloat-Setup.exe`, the installer

Both are built by GitHub Actions ([`release.yml`](.github/workflows/release.yml)) from a tagged commit in this repository. Nothing built on a personal computer is signed. Every build runs its self-test before it is attached to a release.

## Team roles

SnapFloat is maintained by one person.

| Role | Members |
|---|---|
| Committers and reviewers | [Shaurya Shakya (@shaurya-8055)](https://github.com/shaurya-8055) |
| Approvers | [Shaurya Shakya (@shaurya-8055)](https://github.com/shaurya-8055) |

- **Committers** push to this repository. Changes from anyone else arrive as pull requests and are reviewed by a committer before they are merged. That includes changes to the CI configuration and build scripts.
- **Approvers** approve each signing request by hand, for each release.

Team members use multi-factor authentication on GitHub and on SignPath.

## Privacy policy

This program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

SnapFloat makes no network connections and has no telemetry. Screenshots stay on your computer unless you drag, paste or save them somewhere yourself. See [Privacy: where screenshots go](README.md#-privacy-where-screenshots-go).

## What's inside the Windows build

The release builds bundle these open-source components. SnapFloat's own code is MIT-licensed, and nothing in the build is proprietary.

| Component | Licence |
|---|---|
| [Python](https://www.python.org) | PSF License |
| [Qt for Python (PySide6)](https://doc.qt.io/qtforpython-6/) and Qt | LGPL-3.0 |
| [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp), for reading QR codes | Apache-2.0 |
| [PyInstaller](https://pyinstaller.org) bootloader | GPL-2.0 with an exception for bundled apps |
| [Inno Setup](https://jrsoftware.org/isinfo.php), for the installer | Inno Setup License (open source) |

Text recognition uses [Tesseract](https://github.com/tesseract-ocr/tesseract) (Apache-2.0) if it's installed on the computer; it isn't bundled.

## Uninstalling

The installer adds SnapFloat to *Settings → Apps*, which removes it completely. Both versions can also remove themselves from *Settings → Uninstall…* in the app. See [Uninstall](README.md#%EF%B8%8F-uninstall).
