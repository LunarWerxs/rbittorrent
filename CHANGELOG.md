# Changelog

What changed for people who use rbittorrent, release by release. How it was built is in the Git history.

## [Unreleased]

## [2.4.2] - 2027-01-01

- **Buying and licence keys work again.**
- **Safer parts:** several parts rbittorrent is built from had known security holes and are updated.
- **On a Mac,** 2.4.1 stays the newest version for now. This one is for Windows and Linux.

## [2.4.1] - 2026-12-30

- **Faster, leaner BitTorrent and Usenet engines:** updated the pinned `rlibtorrent` and `rlibusenet` engines with the Passes 1–2 performance, memory, and reliability improvements.
- **Bounded preset scanning:** `rbittorrentd` now uses a bounded max-heap when scanning `own_files` presets instead of collecting and sorting the full list.

## [2.4.0] - 2026-12-30

- **Minimum seed time:** say how long a torrent has to seed when you add it, or later from its right-click menu. A tag, a category or a tracker rule can say it for all of theirs. Until the time is up no limit stops it and nothing deletes it: not a rule, not Sonarr or Radarr, not an AI assistant. You can still delete it yourself after a warning.
- **Link files to another folder:** right-click a finished torrent to have its files in a second folder too, without a copy, while it goes on seeding. Deleting the torrent later leaves them there.
- **Keep downloading with the app closed:** with "Keep running after I quit" on, Quit takes the window and the tray icon away and your downloads go on with nothing on screen. Opening rbittorrent brings it back; "Quit completely" stops it. Options > Behavior.
- **Like a service on Windows:** "Also run when nobody is signed in" has Windows start rbittorrent with the computer and keep it going after you sign out, under your own account and with no more rights than the app itself has. Windows asks once, and allows it only to an administrator's account. Opening rbittorrent takes over from it.
- **Updates in the background:** a copy with nothing on screen installs a new version by itself and goes on where it was.
- **Command+Q on a Mac** now saves everything first, as Quit in the menu bar does.
- **Start when I sign in, as an AppImage:** it now starts the AppImage itself. Before, it named a folder that was gone after the first run.
- **More cross-seeds:** "Check now" can also seed a release whose files you have under other names, by giving them the second names as hard links, without a copy, and can look for each episode of a season you have. Both are ticked in its menu. Removing such a cross-seed takes the second names away again.
- **Content and Trackers tabs:** column names are shown in full in every language, instead of "Next announc".
- **More can change without a new version:** the speed test's server, how each built-in search site's results are read, where the peer-country list comes from, and how a CAPTCHA or a kind of film is recognised. They take effect as they arrive, without a restart. Something that shut down can be taken off the lists, and one bad entry no longer sets a whole list aside. A tracker definition of your own can now take the place of a built-in one.

## [2.3.0] - 2026-12-29

- **Updates page:** the button that installs a new version is at the top, and what is new is a short list you can read, with the rest under "More".
- **A tidier Options window:** each debrid service is one line with an edit button. The Sonarr and Radarr apps share one list. Forms for adding something, setup guides and long log entries stay folded until you want them.
- **Debrid services of your own:** Options > Debrid has "Add your own service". A name and an address are enough when it works like a known one; any other is a small file its users can share.
- **Real-Debrid, TorBox and AllDebrid** are asked the way they work today. Every file gets its link, not only the first, and the page says when a service is still fetching a torrent.
- **Uploads to Usenet survive a short hiccup of the news server.** One unlucky article could use up all its tries within two seconds and end the upload.
- **Changes elsewhere reach you without a new version:** debrid services, notification services, announce channels, tracker names, Usenet indexers, the addresses of the built-in search sites, which Usenet servers share a network, and the words sites answer with now come the way upload sites do, signed, with the look for updates. Your own files in `presets` still win.

## [2.2.0] - 2026-12-29

- **Uploading:** send your own releases to torrent and Usenet indexers from Options > Uploading. Start a site from a preset, let the info file (NFO), media details and torrent be made for you, and do a dry run first. A Usenet upload is posted to your own news servers, with repair files, and you keep the NZB. A workflow can upload by itself, and never sends the same release to a site twice.
- **Upload sites as files:** every ready-made site and its newsgroups is a small file you can add, share and update without a new version. Options > Uploading > Site files, or drop them into `presets/upload-sites/`. Backups now carry these, your workflow presets and your tracker definitions.
- **Content tab:** a tree of folders and files with the whole tab to itself. Double-click opens a file; priority, rename, delete and the folder are in the right-click menu instead of a row of buttons.
- **Trackers tab:** one line per tracker, with the actions in the right-click menu and the full message when you point at it.
- **Comments:** line breaks, bold and links in a torrent's comment are shown as such, not as code. "Created by" moved into the folded "Torrent file" part.
- **Debrid:** "Refresh provider list" no longer ends in an error when there is no newer list.
- **Speed insights:** Statistics shows how fast your downloads really were, where speed is lost (disk, connections, stalls, a closed port) and which setting to change.
- **Uploading from the command line and AI tools:** `publish submit` follows an upload to its end and fails when a site refuses it. Sites, info file templates, media details and jobs can be managed there too. An option it does not know is refused, so a mistyped `--dry-run` never uploads.
- **New versions install by themselves:** the Windows and Mac apps and the AppImage when you quit, a server run by systemd with a restart of its own. A `.deb`, a `.rpm` or a server started by hand still tells you, and so does every copy where you chose that. Options > Updates changes it.
- **Panels slide:** the filter panel, the toolbar's buttons, the menu bar and the status bar slide in and out instead of blinking, and the list takes the room as they go. Options > Behavior > Animations still turns it off.
- **Right-click the top of the window** to show or hide the menu bar, the toolbar and the status bar, so a hidden menu bar comes back without a key to remember.
- **Deleting files:** delete with files also takes files you renamed or moved, or says why it does not. It never takes a file it does not know or one another torrent uses. A delete stopped by a file in use can be tried again, also after a restart. Deleting one file works after the torrent was moved, and "delete data, keep torrent" keeps your file names.
- **Moving and renaming:** Disk no longer lists renamed, moved or unfinished files as left over, and renaming no longer replaces another file that is already there.
- **Restoring a backup:** the network binding and the kill switch are set before anything else starts. Queue, ratio and seeding limits, category and tag limits and waiting magnets with their trackers come back too, and the result names every torrent and RSS item that did not.
- **Limits and schedules:** a torrent you paused stays paused after a full disk, and slow mode you turned on stays on. A disk that frees up or a new month's transfer cap no longer starts torrents in hours the schedule keeps off. A torrent added in an off hour waits for the next allowed one.
- **VPN and network binding:** downloads from web seeds go through the network interface you chose. Before, they could show your real address to the web seed's server. Finding peers on your local network and opening the router's port follow a change of interface at once.
- **Downloading and seeding:** a torrent keeps uploading while it downloads fast; if somebody asks for a lot from the same disk, your own download can take longer. A connection that pauses for a moment no longer stays slow afterwards.
- **Choosing files:** unticking a file no longer stops the torrent with an error, and a file you tick again starts right away instead of last.
- **Checks and magnets:** a re-check during a download no longer bans a peer that sent good data, and one bad peer can no longer hold up a magnet link for good.
- **Disk errors on Linux:** data lost in a failed write is found and downloaded again. Before, the torrent could show it as complete.
- **Adding torrents:** a link that cannot be fetched is no longer shown as added: you see why. The Add button stays put while a link is checked, and tooltips no longer cover the error under a field.
- **RSS rules:** a download that failed is tried again for about a day, also after a restart, and an article is only marked read once its torrent is there.
- **RSS on your own network:** feeds on this computer or your local network load again.
- **Workflows:** a slow or dead web address no longer holds up the others, or adding and finishing torrents. Categories and tags a workflow sets apply their limits, folders and finish actions. The guarded delete follows your tracker rules exactly, `.example.org` included. A low disk is noticed at once.
- **Plugins:** at most four run at a time, so adding many torrents no longer starts hundreds of programs.
- **A faster list:** it loads sooner and uses far less data, and a slow tracker, RSS feed or news server no longer freezes it.
- **Remote access tunnel:** it opens the full web app, keeps you signed in, updates live and says honestly whether it is connected. An app you share through it now needs a sign-in or an access token.
- **Moving in from another client:** import reads the database current qBittorrent versions use, puts unfinished torrents in the right final folder, and keeps sequential, first-and-last-piece and super seeding settings.
- **Cross-seed:** a match that failed for a passing reason is tried again.
- **Desktop app:** "When downloads finish", keep-awake and notifications work with the window closed to the tray. Start All and Stop All in the tray reach every torrent. A failed update opens the app again and says why, quitting with an update waiting no longer reopens it on Windows, and clicking an update notice always opens Updates.
- **Server updates:** a new version is tried before it replaces the running one. If it does not start, the previous version comes back by itself with its database. An automatic update stops when its backup fails.
- **Linux server package:** it runs on Ubuntu 22.04, Debian 12, Fedora 36 and anything newer, and `check-system.sh` says whether yours will do. The log says where to find the one-time first password.
- **Linux desktop app:** the `.deb` and `.rpm` now start on Ubuntu 22.04 too. They run on Debian 12, Fedora, openSUSE Leap 15.6, AlmaLinux 10 and anything newer.
- **Usenet repair and unpacking:** a repair no longer writes over a file that is fine, two files of one name are both kept, damaged 7z archives no longer pass as whole, and cancelling a job stops its unpacking. When a news server refuses your login, the test shows what the server said.
- **Usenet samples:** "Ignore samples" shows as on until you change it, and now it is on. Before, samples were kept until you saved the page once.
- **Beta channel:** a stable release that is newer reaches beta users too.
- **Sonarr, Radarr and SABnzbd clients:** a SABnzbd key can no longer move jobs or torrents to another category, and deleting all, all failed or all completed jobs works. Torrents these programs add keep their category and tags, and send the usual notices.
- **API and command line:** a misspelled setting is refused instead of clearing the saved one, `+` works in category and tag names, and `categories set` takes the Usenet options.
- **Keyboard and reading:** arrow keys select in the list, clicking a label goes to its field, and amber text is easier to read.
- **Fixes:** hiding the menu bar no longer hides the status bar too.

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
