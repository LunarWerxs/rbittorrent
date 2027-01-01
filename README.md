<a href="https://rbt.lunarwerx.com/"><img src="assets/readme.webp" alt="rbittorrent: your torrent client on Windows, Mac and Linux, with its transfer list" width="100%"></a>

# rbittorrent

A BitTorrent client for Windows, macOS and Linux, with Usenet built in. Run it on your desktop, or on a server and open it from any browser or your phone.

**[Download](https://github.com/LunarWerxs/rbittorrent/releases/latest)** · [Website](https://rbt.lunarwerx.com/) · [Try the demo](https://rbt.lunarwerx.com/app/?sample) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/LunarWerxs/rbittorrent/issues)

[![Release](https://img.shields.io/github/v/release/LunarWerxs/rbittorrent?sort=semver&color=2e7df6)](https://github.com/LunarWerxs/rbittorrent/releases) [![Downloads](https://img.shields.io/github/downloads/LunarWerxs/rbittorrent/total?color=2e7df6)](https://github.com/LunarWerxs/rbittorrent/releases) [![Stars](https://img.shields.io/github/stars/LunarWerxs/rbittorrent?color=f6b02e)](https://github.com/LunarWerxs/rbittorrent/stargazers) [![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

## TL;DR

- **A full torrent client.** Torrent files, magnets, trackers, peers, DHT, RSS, search and cross-seeding.
- **Holds big libraries.** 10,000 torrents and more, and the list still opens in milliseconds.
- **Works with Sonarr and Radarr.** It speaks the qBittorrent Web API and the SABnzbd API, so they connect the way they already do.
- **Usenet in the same list.** Add an `.nzb` beside your torrents.
- **Uploads your own releases.** To torrent trackers and Usenet indexers, with the info file and torrent made for you.
- **Desktop or server.** A native app, or `rbittorrentd` on a server with the same web interface.
- **Scripts and AI tools.** A command line and an MCP server are included.
- **Private.** Usage counts are off unless you turn them on.
- **Free for personal and non-profit use.** Businesses need a [licence](https://rbt.lunarwerx.com/business).

<img src="assets/demo-list-dark.png" alt="The transfer list with progress, seeds, peers and speeds, and the details of the selected torrent" width="100%">

<sub>Example transfers. Yours starts empty.</sub>

## Download and Verify

Download the latest installer or server package from the **[Releases page](https://github.com/LunarWerxs/rbittorrent/releases/latest)**.

- **Windows x64:** Every official executable and installer is Authenticode-signed by **LUNARWERX LLC**.
- **macOS:** The app is signed by **LUNARWERX LLC** and notarized by Apple. The newest one for a Mac is [2.4.1](https://github.com/LunarWerxs/rbittorrent/releases/tag/v2.4.1).
- **Linux x64:** Verify checksums against `SHA256SUMS` on the release page; updater payloads are signed with minisign key ID `96BFF1F79F525D77`.

To verify a Windows installer checksum in PowerShell:

```powershell
Get-FileHash .\rbittorrent_2.4.2_x64-setup.exe -Algorithm SHA256
```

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

<sub>Screenshots and the <a href="https://rbt.lunarwerx.com/app/?sample">interactive browser demo</a> use simulated transfers. Your installation starts with your own library.</sub>

## Verified Benchmarks

<details>
<summary>Speed and memory against qBittorrent, Transmission, Deluge and rTorrent</summary>

Full raw CSVs, rival versions, and test scripts are published at **[rbt.lunarwerx.com/#race](https://rbt.lunarwerx.com/#race)** ([test method](https://rbt.lunarwerx.com/method)):

- **Linux five-client campaign (Ubuntu 24.04):** Leads **15 of the 21** measures that compare fairly, against qBittorrent, Transmission, Deluge, and rTorrent, with zero errors or timeouts across all five clients.
  - 10,000-torrent idle memory: **63.6 MiB** (vs 64.1 / 197.2 / 410.6 / 448.8 MiB)
  - 512 MiB seeding goodput: **149.1 MB/s** (vs 31.8 / 85.7 / 88.3 / 103.7 MB/s)
- **Windows paired comparisons:** **95 of 96** fair paired wins, including **2.38×** qBittorrent's median download speed on public swarms.
- Some of our tests did not treat every client alike, so we leave those out here. [Which ones, and why](https://rbt.lunarwerx.com/method#unfair).

</details>

## Guides

- **[Run it on a server or seedbox](docs/SERVER.md):** Linux, a NAS or a rented machine.
- **[Connect Sonarr and Radarr](docs/SONARR_RADARR.md):** torrents and Usenet.
- **[Compared with qBittorrent, Transmission, Deluge and SABnzbd](docs/COMPARISON.md)**

## Feedback and Storefront Notes

Star this repository to bookmark it, or choose **Watch → Custom → Releases** to get notified of new releases.

When reporting a bug, include your OS, rbittorrent version, and reproduction steps, and remove private tracker URLs, passkeys, and API tokens from logs or screenshots.

This repository hosts official downloads, benchmarks, documentation, screenshots, and the public issue tracker. The application source code stays private.

## What rbittorrent is

<details>
<summary>The longer description</summary>

rbittorrent is a BitTorrent client and Usenet downloader written in Rust, and an alternative to qBittorrent, Transmission, Deluge and SABnzbd. It runs on Windows x64, macOS (Apple Silicon and Intel) and Linux (`.deb`, `.rpm` and `.AppImage`), or as the `rbittorrentd` server on a NAS, seedbox or home server. It is built on our own engines, [rlibtorrent](https://github.com/LunarWerxs/rlibtorrent) for BitTorrent and [rlibusenet](https://github.com/LunarWerxs/rlibusenet) for Usenet. It is made by [LunarWerx Studios](https://lunarwerx.com), an independent software studio.

**Is it a streaming app?** No. It is a torrent client. It downloads and seeds torrents, and it downloads from Usenet.

**Can it replace qBittorrent?** Yes for most people. It speaks the qBittorrent Web API, so Sonarr, Radarr and other tools that talk to qBittorrent can talk to it.

**Can I use it from my phone?** Yes. The web interface fits a phone, so you can check progress, pause a transfer or add a download.

**How many torrents can it hold?** More than 10,000. The default limit is 32,768.

**Is it open source?** No. The source code is private. This repository has the downloads, the benchmarks, the documentation and the issue tracker.

**What does it cost?** Nothing for personal and qualified non-profit use. Commercial, business and government use needs a paid licence.

</details>

## Licensing

- **Free for personal and qualified non-profit non-commercial use** under the [rbittorrent Software License Agreement (Proprietary, All Rights Reserved)](LICENSE).
- **Commercial, business, and government use** requires a paid license from **LunarWerx LLC**, sold per installation however many people use it: see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) and [rbt.lunarwerx.com/checkout](https://rbt.lunarwerx.com/checkout).
- Open-source components shipped in each build are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
