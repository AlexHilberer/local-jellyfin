# local-jellyfin

[Jellyfin](https://jellyfin.org) as the media server of the homelab (Raspberry Pi), mostly for music, also movies and series. Formerly `Jellyfin-media-server-docker`.

## Where things live

| What | Path | Disk |
|------|------|------|
| Music | `/mnt/bulk/media/music` | HDD |
| Movies | `/mnt/bulk/media/movies` | HDD |
| Series | `/mnt/bulk/media/tvshows` | HDD |
| Transcoding and image cache | `/mnt/bulk/jellyfin/cache` | HDD |
| Config, database, metadata | `config/` in this checkout (git-ignored) | SD card, fast |

`MEDIA_DIR` in `.env` moves the media root. Without the HDD the media folders are missing and the container does not start, on purpose.

## First setup

1. Create the folders once (needs root): `sudo mkdir -p /mnt/bulk/media/{music,movies,tvshows} /mnt/bulk/jellyfin/cache && sudo chown -R pi:pi /mnt/bulk/media /mnt/bulk/jellyfin`
2. `mkdir config` in the checkout (otherwise Docker creates it as root and Jellyfin cannot write to it), then `docker compose up -d`, open `https://jellyfin.hilberer.dev` (or `http://<pi>:8096`) and run the wizard. Add the libraries with the paths `/media/music`, `/media/movies`, `/media/tvshows` (the paths inside the container).
3. Copy files into the folders, one folder per album or movie (`music/Artist/Album/01 Title.flac`, `movies/Title (2020)/Title (2020).mkv`).

## Updates

The image is pinned to a version and digest in `docker-compose.yml`. To update, change both to the new release (<https://github.com/jellyfin/jellyfin/releases>) and push; the runner redeploys. The pin keeps a surprise update from touching the library.

## Apps

Jellyfin Android and iOS apps, and Finamp for music (a "Spotify clone"), connect to `https://jellyfin.hilberer.dev`.

## Notes

- Jellyfin has no OIDC login of its own; it uses its own users (the SSO plugin would be needed). It is therefore not behind authentik.
- Transcoding runs in software on the Pi's CPU. Prefer direct play (music and H.264 in an MP4/MKV work).
- Backup: `config/` holds the database and settings; the media on the HDD is not backed up by the homelab.
