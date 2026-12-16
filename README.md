# rbittorrent

Manage BitTorrent and Usenet downloads in one Windows app. Open the web interface on a phone to check progress, pause a transfer or add a download.

**[Download for Windows x64](https://github.com/LunarWerxs/rbittorrent-releases/releases/latest)** · [Website](https://rbt.lunarwerx.com/) · [Interactive demo](https://rbt.lunarwerx.com/demo/) · [Report a bug](https://github.com/LunarWerxs/rbittorrent-releases/issues)

![The rbittorrent transfer list and live transfer details with demo data](images/transfers.png)

## First release

- Browse folders, set file priorities and edit tracker tiers.
- Compare the current transfer’s speed with the total across transfers.
- Choose a light, dark or AMOLED theme. Resize columns and move the details panel below the list or to the side.
- Connect a Usenet provider in Options to download NZBs.

The [screenshots](https://rbt.lunarwerx.com/#look) and browser demo use simulated transfers. The installer starts with your own library.

## Verify a download

Choose the setup executable under **Assets** on the [release page](https://github.com/LunarWerxs/rbittorrent-releases/releases). Its Windows digital signature should show **LUNARWERX LLC**. To compare the installer with the published SHA-256 checksum, run this command in PowerShell from the download folder.

```powershell
Get-FileHash .\rbittorrent_0.1.0_x64-setup.exe -Algorithm SHA256
```

## Benchmarks

In the December 2026 Windows test campaign, rbittorrent met 140 of 150 performance targets. Its median paired download speed on public swarms was 2.38× qBittorrent’s. Rechecks were mixed. These comparisons used three development builds. [Results](https://rbt.lunarwerx.com/#race) · [Test method](https://rbt.lunarwerx.com/method)

## Feedback and licensing

Star this repository to bookmark it, or choose **Watch → Custom → Releases** to get release notifications. When reporting a problem, include your Windows version and steps to reproduce it. Remove private tracker URLs, account details and tokens from screenshots or logs.

This repository hosts release downloads, documentation and screenshots. GitHub’s automatically generated source archives contain only the contents of this repository. The application source stays private.

Free for non-commercial use under the [PolyForm Noncommercial License](LICENSE). [Commercial licensing](https://rbt.lunarwerx.com/business) · [Third-party notices](THIRD-PARTY-NOTICES.md)

