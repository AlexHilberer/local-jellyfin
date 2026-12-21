# local-jellyfin

[Jellyfin](https://jellyfin.org) as the music server of the homelab (Raspberry Pi). It serves a single music library; there are no movie or series libraries. Formerly `Jellyfin-media-server-docker`.

## Where things live

| What | Path | Disk |
|------|------|------|
| Music library | `/mnt/bulk/media/music` | HDD |
| Transcoding and image cache | `/mnt/bulk/jellyfin/cache` | HDD |
| Config, database, metadata, plugins, SSO config | `config/` in this checkout (git-ignored) | SD card, fast |

`MUSIC_DIR` in `.env` moves the music library folder. Without the HDD the folder is missing and the container does not start, on purpose.

## First setup

1. Create the folders once (needs root): `sudo mkdir -p /mnt/bulk/media/music /mnt/bulk/jellyfin/cache && sudo chown -R pi:pi /mnt/bulk/media /mnt/bulk/jellyfin`
2. `mkdir config` in the checkout (otherwise Docker creates it as root and Jellyfin cannot write to it), then `docker compose up -d`, open `https://jellyfin.hilberer.dev` (or `http://<pi>:8096`) and run the wizard. Add a single music library with the path `/media/music` (the path inside the container).
3. Install the SSO plugin and connect authentik (see [Single sign-on](#single-sign-on-authentik)); then create the media users through authentik or link existing Jellyfin users.
4. Copy files into the folders, one folder per artist and album (`music/Artist/Album/Song.mp3`). MeTube writes into the same library automatically.

## Updates

The image is pinned to a version and digest in `docker-compose.yml`. To update, change both to the new release (<https://github.com/jellyfin/jellyfin/releases>) and push; the runner redeploys. The pin keeps a surprise update from touching the library.

The SSO plugin targets Jellyfin 12 (`targetAbi 12.0.0.0`); check for a matching plugin release before moving to a new Jellyfin major version.

## Apps

The Jellyfin apps for Android and iOS, and the music client Finamp, connect to `https://jellyfin.hilberer.dev`.

## Single sign-on (authentik)

Jellyfin signs in through authentik (OIDC) using the community plugin [SSO Authentication](https://github.com/giray/jellyfin-plugin-sso) version 4.0.0.5. It is a fork of the archived [9p4/jellyfin-plugin-sso](https://github.com/9p4/jellyfin-plugin-sso), retargeted to Jellyfin 12 (`.NET 10`, `targetAbi 12.0.0.0`); it loads and works on Jellyfin 12.4.0. An independent alternative is `be-nj/jellyfin-sso`; it has not been evaluated for this setup.

### Plugin installation

The plugin lives in the git-ignored `config/` directory, not in this repository. On a fresh config, install it once with Jellyfin stopped:

```bash
mkdir -p "config/plugins/SSO Authentication"
curl -fL https://github.com/giray/jellyfin-plugin-sso/releases/download/v4.0.0.5/sso-authentication_4.0.0.5.zip -o /tmp/sso.zip
echo "68059eb652e739990c56c4ed0349bc104870591ae444f352cc5b260daadfc2f7  /tmp/sso.zip" | sha256sum -c -
unzip -o /tmp/sso.zip -d "config/plugins/SSO Authentication"
rm /tmp/sso.zip
docker compose up -d
```

The plugin's configuration is stored in `config/plugins/configurations/SSO-Auth.xml` (including the OIDC client secret in plain text), and Jellyfin keeps its own metadata in `config/plugins/SSO Authentication/meta.json`.

To update the plugin, replace the zip URL and checksum on the release page (<https://github.com/giray/jellyfin-plugin-sso/releases>), unzip the new files over `config/plugins/SSO Authentication/`, update this README and restart Jellyfin.

### authentik

The application is declared in `local-authentik/blueprints/jellyfin.yaml`:

| Setting | Value |
|---------|-------|
| Application / slug | `Jellyfin` / `jellyfin` |
| Provider / client ID | `jellyfin` |
| Issuer (OIDC endpoint) | `https://auth.hilberer.dev/application/o/jellyfin/` |
| Client secret | `JELLYFIN_CLIENT_SECRET` in `local-authentik/.env` and in the environment of authentik `server`/`worker` |
| Redirect URIs | `https://jellyfin.hilberer.dev/sso/OID/redirect/jellyfin` and `https://jellyfin.hilberer.dev/sso/OID/r/jellyfin` |
| Scopes | `openid profile groups`; scope mapping `homelab groups` returns the group names in the `groups` claim |
| Access | Policy binding to group `homelab-admins` |

The plugin uses the first redirect URI for the authorization request and the second one for the token exchange, so both must be registered. `docker-compose.yml` adds `extra_hosts: auth.hilberer.dev:host-gateway` so the container can reach authentik through Caddy for discovery and the token request.

### Jellyfin plugin settings

Configured through the plugin API (`POST /sso/OID/Add/jellyfin` with an admin token) and stored in `SSO-Auth.xml`:

| Setting | Value |
|---------|-------|
| `oidEndpoint` | `https://auth.hilberer.dev/application/o/jellyfin/` |
| `oidClientId` | `jellyfin` |
| `oidSecret` | same value as `JELLYFIN_CLIENT_SECRET` in `local-authentik/.env` |
| `enabled` | `true` |
| `enableAuthorization` | `true` |
| `enableAllFolders` | `true` |
| `roles` | `["homelab-admins"]` |
| `adminRoles` | `["homelab-admins"]` |
| `roleClaim` | `groups` |
| `oidScopes` | `["groups"]` |
| `defaultUsernameClaim` | `preferred_username` |
| `newPath` | `true` |
| `schemeOverride` | `https` |
| `defaultProvider` | `Jellyfin.Plugin.SSO_Auth.Api.SSOController` |

`schemeOverride: https` is required: Caddy forwards plain HTTP to the container, so without it the plugin sends `redirect_uri=http://jellyfin.hilberer.dev/...`, which authentik rejects (strict redirect URI match).

### Login button

The login page shows a **Mit authentik anmelden** ("Sign in with authentik") button. It is configured via the API under `System/Configuration/Branding` (Dashboard → Branding → Login disclaimer), which writes `config/config/branding.xml`:

```html
<form action="https://jellyfin.hilberer.dev/sso/OID/start/jellyfin" method="get">
  <button type="submit" class="raised block emby-button button-submit">Mit authentik anmelden</button>
</form>
```

A small custom CSS rule adds spacing above the button.

### Login flow and users

The button starts `/sso/OID/start/jellyfin` → authentik login (restricted to `homelab-admins`) → callback `/sso/OID/redirect/jellyfin` → plugin exchanges the code using `/sso/OID/r/jellyfin` and signs the user in. The Jellyfin username is the authentik `preferred_username`; groups in the `groups` claim drive access (`homelab-admins` = Jellyfin administrator) and all media folders are enabled.

The existing local administrator `Alex` was linked to the authentik account `Alex` on the first SSO login (canonical link in `SSO-Auth.xml`). The account is **SSO-only**: `defaultProvider` in the plugin and the user's `AuthenticationProviderId` are set to `Jellyfin.Plugin.SSO_Auth.Api.SSOController`, so Jellyfin rejects local password logins (`/Users/AuthenticateByName` returns 401 / `InvalidAuthProvider`). Every SSO login with the group `homelab-admins` sets `IsAdministrator: true` and `EnableAllFolders: true`, which gives the user `Alex` administrator rights; the plugin creates new Jellyfin users on their first SSO login if their group passes the policy.

## Notes

- Transcoding runs in software on the Pi's CPU, so use direct play. MP3 files play directly on phones and in Finamp.
- The library layout is `Artist/Album/Song.mp3`. MeTube writes the tags, which keeps artists and albums consistent in the music apps.
- Backup: `config/` holds the database, settings, plugin files, SSO configuration (with the OIDC client secret) and branding; keep it private. The music on the HDD is not backed up by the homelab.
