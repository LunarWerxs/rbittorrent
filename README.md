<div align="center">

<img src="assets/icon.png" alt="rbittorrent" width="96" />

# rbittorrent

### BitTorrent and Usenet in one fast Rust app.

Manage downloads on Windows, Linux, and macOS, or open the web interface on your phone to check progress, pause a transfer, or add a download.

[![Latest release](https://img.shields.io/github/v/release/LunarWerxs/rbittorrent?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/rbittorrent/releases)
[![Downloads](https://img.shields.io/github/downloads/LunarWerxs/rbittorrent/total?color=2e7df6)](https://github.com/LunarWerxs/rbittorrent/releases)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D6)](#-download-and-verify)
[![Built with Rust](https://img.shields.io/badge/Rust-DEA584?logo=rust&logoColor=222)](https://rbt.lunarwerx.com/method)
[![Signed](https://img.shields.io/badge/signed-LUNARWERX_LLC-3ddc84)](#-download-and-verify)
[![License](https://img.shields.io/badge/license-Proprietary-blue)](#-licensing)
[![Stars](https://img.shields.io/github/stars/LunarWerxs/rbittorrent?color=f6b02e)](https://github.com/LunarWerxs/rbittorrent/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

[**Download**](https://github.com/LunarWerxs/rbittorrent/releases/latest)
· [Website](https://rbt.lunarwerx.com/)
· [Interactive demo](https://rbt.lunarwerx.com/demo/)
· [Benchmarks](https://rbt.lunarwerx.com/#race)
· [Changelog](CHANGELOG.md)
· [Report a bug](https://github.com/LunarWerxs/rbittorrent/issues)

**Free for personal and non-profit use** · [Commercial licensing](https://rbt.lunarwerx.com/business)

<img src="assets/demo-list-dark.png" alt="rbittorrent transfer list and live details panel with simulated demo data" width="860" />

</div>

## Why rbittorrent

- **One engine for BitTorrent and Usenet.** Built on our own Rust BitTorrent engine (`rlibtorrent`) and Usenet library (`rlibusenet`): handle `.torrent`, magnets, and `.nzb` files in one app.
- **Built for huge libraries.** Holds 10,000+ torrents with minimal memory, instant API startup, and single-digit millisecond list queries (default catalog limit: `32,768`).
- **Drop-in for Sonarr and Radarr.** Speaks the qBittorrent Web API and SABnzbd API so your existing automation connects cleanly.
- **CLI and MCP server included.** Automate transfers from scripts or AI coding tools using the same daemon.
- **Desktop or headless server.** Run the native app on Windows, macOS (Apple Silicon & Intel), or Linux (`.deb`, `.rpm`, `.AppImage`), or deploy `rbittorrentd` on a server.
- **Private by default.** Anonymous usage counts are **off by default** and free installations never phone home to the license server.

## Screenshots

<table>
  <tr>
    <td width="65%"><img src="assets/ui-list-light.png" alt="Light theme transfer list" width="100%" /><br/><sub>Light theme transfer list</sub></td>
    <td width="35%"><img src="assets/ui-phone-dark.png" alt="Mobile web UI" width="100%" /><br/><sub>Mobile web UI</sub></td>
  </tr>
  <tr>
    <td><img src="assets/ui-detail-pane-dark.png" alt="Transfer details pane" width="100%" /><br/><sub>Live transfer details</sub></td>
    <td><img src="assets/ui-settings-dark.png" alt="Settings dialog" width="100%" /><br/><sub>Theme and layout options</sub></td>
  </tr>
</table>

<sub>Screenshots and the <a href="https://rbt.lunarwerx.com/demo/">interactive browser demo</a> use simulated transfers. Your installation starts with your own library.</sub>

## Verified Benchmarks

Full raw CSVs, rival versions, and test scripts are published at **[rbt.lunarwerx.com/#race](https://rbt.lunarwerx.com/#race)** ([test method](https://rbt.lunarwerx.com/method)):

- **Linux five-client campaign (Ubuntu 24.04):** Leads **21 of 28** measures against qBittorrent, Transmission, Deluge, and rTorrent, with zero errors or timeouts across all five clients.
  - 10,000-torrent idle memory: **63.6 MiB** (vs 64.1 / 197.2 / 410.6 / 448.8 MiB)
  - 10,000-torrent list fetch: **3.1 ms** (vs 26.0 / 121.0 / 177.2 / 912.2 ms)
  - 512 MiB seeding goodput: **149.1 MB/s** (vs 31.8 / 85.7 / 88.3 / 103.7 MB/s)
- **Windows 10,000-torrent campaign (Windows Server 2025):** Leads **9 of 12** measures against qBittorrent, Transmission, and Deluge.
  - Idle memory: **74.9 MiB** (vs 186.8 / 428.7 / 470.6 MiB)
  - List fetch: **2.7 ms** (vs 19.4 / 145.4 / 921.1 ms)
  - Full restart with 10,000 torrents: **1.02 s** (vs 2.05 / 9.29 / 11.26 s)
- **Windows paired comparisons:** **149 of 150** wins (**140 of 150** targets met), including **2.38×** qBittorrent's median download speed on public swarms.

## Download and Verify

Download the latest installer or server package from the **[Releases page](https://github.com/LunarWerxs/rbittorrent/releases/latest)**.

- **Windows x64:** Every official executable and installer is Authenticode-signed by **LUNARWERX LLC**.
- **Linux x64 / macOS:** Verify checksums against `SHA256SUMS` on the release page; updater payloads are signed with minisign key ID `96BFF1F79F525D77`.

To verify a Windows installer checksum in PowerShell:

```powershell
Get-FileHash .\rbittorrent_2.1.0_x64-setup.exe -Algorithm SHA256
```

## Feedback and Storefront Notes

Star this repository to bookmark it, or choose **Watch → Custom → Releases** to get notified of new releases.

When reporting a bug, include your OS, rbittorrent version, and reproduction steps, and remove private tracker URLs, passkeys, and API tokens from logs or screenshots.

This repository hosts official downloads, benchmarks, documentation, screenshots, and the public issue tracker. The application source code stays private.

## Licensing

- **Free for personal and qualified non-profit non-commercial use** under the [rbittorrent Software License Agreement (Proprietary, All Rights Reserved)](LICENSE).
- **Commercial, business, and government use** requires a paid license from **LunarWerx LLC**, sold per installation however many people use it: see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) and [rbt.lunarwerx.com/checkout](https://rbt.lunarwerx.com/checkout).
- Open-source components shipped in each build are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
