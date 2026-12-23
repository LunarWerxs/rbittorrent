# Connect Sonarr and Radarr to rbittorrent

Sonarr and Radarr already know how to talk to qBittorrent and SABnzbd. rbittorrent answers to both, so there is no plugin to install.

## Torrents: add it as qBittorrent

1. In Sonarr or Radarr, open **Settings, Download Clients** and add **qBittorrent**.
2. Enter the host and port of rbittorrent's qBittorrent address. The startup log shows it. To choose the port yourself, start the server with `--engine-compat-listen 127.0.0.1:8081`.
3. The user name is `admin`. The password is in the file `web.credential`, inside the engine folder that the startup log names. To use your own, put it in a file called `web-password.txt` in that folder.
4. Press **Test**, then **Save**.

This address only answers on the same machine, so Sonarr and Radarr must run there too.

## Usenet: add it as SABnzbd

1. Add **SABnzbd** as a download client.
2. Enter the host and port of the normal web page, for example `127.0.0.1` and `8080`.
3. Leave the URL base empty.
4. Copy the API key from rbittorrent's Settings.
5. Press **Test**, then **Save**.

## Common questions

**Can one rbittorrent do both?** Yes. Add it twice, once as each kind.

**Do I have to move my qBittorrent torrents by hand?** No. rbittorrent can import a qBittorrent profile, and it only reads it.

[Back to rbittorrent](../README.md)
