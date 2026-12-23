# Changelog

What changed for people who use rbittorrent, release by release. How it was built is in the Git history.

## [Unreleased]

## [2.1.1] - 2026-12-22

- **Usage counts, at most weekly:** if you said yes to sharing them, they now go out at most once a week — with an update check, or on the same schedule if update checks are off. The report also says the system's version, the processor type, whether a licence is set, whether the copy is new and which settings you changed (never their values). It is still off until you say yes.
- **macOS:** the app is signed by LunarWerx LLC and notarized by Apple, so it opens without the detour through System Settings.

## [2.1.0] - 2026-12-21

- **Genie everywhere:** every window grows out of what you clicked and goes back into it. In the Windows app, Options and the other tools open inside the app again; the button in their title bar moves them to a window of their own.
- **Clearer screens:** reworked workflows, new releases, cross-seed and Options pages, one "are you sure" before anything is removed, and one set of animations throughout.
- **Licence keys:** paste the key from your purchase email and the paid features unlock at once. Anything that needs a paid plan says so before you fill it in, and what stops when a plan ends says it is paused.
- **Remote access tunnel:** a tunnel's name belongs to the computer that first used it, and the page shows whether it is connected and why not.
- **AI tools (MCP):** 11 more tools, for single torrents, the queue and Usenet, with clearer errors.
- **Security:** an access token can no longer do more than the permissions it was given, and read-only users no longer see private keys in RSS feed addresses.
- **Fixes:** a damaged .torrent file is reported as damaged.

## [2.0.0] - 2026-12-20

Major performance, UI, and reliability release built on the unified `rlibtorrent` engine (`03b980f0`):

- **10,000-torrent scale performance:** Lower idle memory and CPU, faster startup and API responses, chunked restore and startup summaries, and adaptive write-burst buffering for transient disk stalls.
- **Verified benchmarks:** Leads **21 of 28** Linux five-client measures (`qBittorrent`, `Transmission`, `Deluge`, `rTorrent`), **9 of 12** Windows 10,000-torrent measures (`74.9 MiB` idle RSS, `2.7 ms` list fetch), and **149 of 150** Windows paired comparisons (`140` targets met).
- **Web UI, CLI & MCP updates:** Reorganized web component architecture, new workflows/debrid/host-panel/plugins/posters/tunnels views, updated CLI and MCP tooling, and default `32,768` torrent catalog capacity.
- **Close-to-tray & desktop reliability:** Destroys WebView cleanly on close-to-tray, prevents window-recreate deadlocks, and adds a system browser toggle.
- **Opt-in telemetry & licensing:** Anonymous daily usage counts are now off by default (asked once on first launch). Licensed under the **rbittorrent Software License Agreement (Proprietary — All Rights Reserved)** — free for personal and qualified non-profit use; commercial active-slot licenses available from LunarWerx LLC.

## [0.1.0]

The first release of rbittorrent: a BitTorrent and Usenet client that runs as a desktop app, or as a server
that you open in a web browser. It is built on our own BitTorrent engine (rlibtorrent) and Usenet library
(rlibusenet). It is free for noncommercial use; a business needs a commercial licence
(see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md)).

### What you get

- A desktop app for Windows, macOS (Apple silicon and Intel) and Linux, and a Linux server (`rbittorrentd`)
  that serves the same app to a browser.
- BitTorrent and Usenet: torrent files, magnet links and `.nzb` files, with categories, tags, a download queue,
  speed limits and seeding limits.
- Search sites, including ones brought in from Prowlarr or Jackett, RSS feeds with download rules, watch
  folders, torrent creation and cross-seeding.
- Move in from qBittorrent, rTorrent, Deluge or Transmission.
- Works with Sonarr and Radarr: it answers the qBittorrent Web API, and can be added as a SABnzbd download
  client.
- A command-line client, and an MCP server for AI tools.
- Thirty languages (the Windows installer offers eighteen of them).
- Safe by default: the server answers only this computer unless you set up TLS, and the first sign-in makes you
  choose your own password.
- The app checks for new versions and tells you. Update files are signed with our minisign key,
  ID `96BFF1F79F525D77`.
- Anonymous daily usage counts are off by default: the welcome page asks once on first launch, and nothing is
  counted or sent until you opt in. When enabled, it sends the app version, the operating system's name, the
  language and how often each screen and button is used, with no identifier. You can change it in Options,
  Behavior, with advanced settings shown (turning it off deletes stored counts).

### Installing and removing it

- The Windows installer, its uninstaller and the programs are signed by LunarWerx LLC. Windows SmartScreen may
  still warn about a brand-new release. Updates through the app are also checked against the release's own update key.
- Uninstalling removes the program and what the installer added to Windows. Your torrents and settings stay in
  the app's data folder unless you tick "Delete the application data" in the uninstaller.
- The Mac app is not signed or notarized by Apple, so macOS asks you to approve the first launch.

### Known limits

- Each install updates itself from the release feed. There is no apt or dnf repository, so the package
  managers do not update it, and self-update has not been run end to end yet.
- Everything else not done yet, and which apps it is tested with, is in [LIMITATIONS.md](LIMITATIONS.md).
