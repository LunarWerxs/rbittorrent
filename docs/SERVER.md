# Run rbittorrent on a server, NAS or seedbox

`rbittorrentd` is rbittorrent without the desktop window. It is one program that downloads, seeds and serves the web page you control it from.

## Start it

1. Download `rbittorrentd-<version>-x86_64-unknown-linux-gnu.tar.gz` from the [latest release](https://github.com/LunarWerxs/rbittorrent/releases/latest) and unpack it. A systemd unit is included.
2. Start it and say where downloads go:

   ```sh
   rbittorrentd --bind 127.0.0.1:8080 --storage-root-path /srv/torrents
   ```

3. Open `http://127.0.0.1:8080/`.

## Sign in the first time

The user name is `admin`. The password is made up fresh and printed when the server starts, on a line that begins `rbittorrentd: first sign-in`. You pick your own password on the next page. If systemd runs it:

```sh
journalctl -u rbittorrentd | grep 'first sign-in'
```

## Reach it from another computer or your phone

Without a certificate it only answers on the machine it runs on. Give it a certificate to open it up:

```sh
rbittorrentd --bind 0.0.0.0:8443 --tls-cert /etc/rbittorrent/fullchain.pem \
  --tls-key /etc/rbittorrent/privkey.pem --storage-root-path /srv/torrents
```

Behind a reverse proxy, use `--public-origins https://your.address`. To serve it under a path such as `/rbittorrent`, add `--base-path /rbittorrent`.

## Settings people ask about

| Setting | What it does |
| --- | --- |
| `--engine-max-torrents` | The most torrents it will hold. The default is 32,768. |
| `--no-dht` | Turns off DHT. |
| `--no-portmap` | Stops it asking the router to open a port. |
| `--no-usenet` | Hides Usenet. |
| `--unix-socket` | Also serves the web page on a Unix socket, for a proxy on the same machine. |

## Seedbox and hosting companies

Selling access to rbittorrent, or running it for paying customers, needs a commercial licence. See [rbittorrent for business](https://rbt.lunarwerx.com/business).

[Back to rbittorrent](../README.md)
