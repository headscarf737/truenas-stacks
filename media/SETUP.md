# Media

## Gluetun

See <https://github.com/qdm12/gluetun-wiki/blob/main/setup/providers/mullvad.md> on how to obtain Mullvad credentials.

Fix outdated server list

```shell
sudo docker compose run --rm gluetun update
```

## Env variables

Generate Keys with:

```shell
openssl rand -hex 32
```

## SABnzbd

Edit `${APPS_FOLDER}/media/sabnzbd/sabnzbd.ini`.
Under `[misc]`, add `sabnzbd.$DOMAIN` to `host_whitelist` and set these values for Traefik.

```ini
verify_xff_header = 1
xff_trusted_hosts = 172.31.255.254/32, fdd0:0:0:1000::fe/128
```

Temporary Download Folder: `/data/usenet/incomplete`
Completed Download Folder: `/data/usenet/complete`

Categories:
movies -> movies
movies-uhd -> movies-uhd
tv -> tv
tv-uhd -> tv-uhd
adult -> adult
adult2 -> adult2
prowlarr -> prowlarr

See <https://trash-guides.info/Downloaders/SABnzbd/Basic-Setup>:

- Tuning
- System Folders
- Servers

Get API Key for Sonarr/Radarr/Whisparr integration.

## Whisparr2

Edit `${APPS_FOLDER}/media/whisparr2/config.xml`

```xml
<Port>6968</Port>
<ApiKey>$WHISPARR_API_KEY$</ApiKey>
<AuthenticationMethod>External</AuthenticationMethod>
<AnalyticsEnabled>False</AnalyticsEnabled>
```

## Prowlarr

Apps, download clients and sync profiles are configured by Configarr.

Add your preferred indexers and assign `Manual`, `No RSS` or `Standard`.

## Sonarr / Radarr / Whisparr

Configured by Configarr, except Whisparr2:

- Download Client: SABnzbd at `media:8080`, category `adult2`
- Propers and Repacks: Do Not Prefer
- Root Folder: `/data/media/adult2`

## Stash

Create account <https://guidelines.stashdb.org/docs/faq_getting-started/stashdb/accessing-stashdb/>. Add API to Metadata providers.

<!-- Set Credentials under Settings > Security and generate an API key. -->

Whisparr: Add Connection Stash, Port: 9998, match Settings like manual settings in Stash. Enable Identify Task

## Bazarr

Follow <https://wiki.bazarr.media/Getting-Started/Setup-Guide/>

## Configarr

```shell
sudo docker compose --profile=manual up -d
sudo docker compose logs -f configarr
```

Run these commands regularly or set up a cronjob

## Jellyfin

Go to the Transcoding settings and set the Engine to VAAPI

### Ldap

Install the LDAP plugin from the Jellyfin Plugin Catalog.

LDAP Server: `lldap`

LDAP Port: `3890`

LDAP Bind User: `uid=service,ou=people,dc=sodium,dc=example,dc=com`

LDAP Base DN: `ou=people,dc=sodium,dc=example,dc=com`

LDAP Search Filter: `(memberof=cn=media,ou=groups,dc=sodium,dc=example,dc=com)`

LDAP Search Attributes: `uid, mail`

LDAP Uid Attribute: `uid`

LDAP Username Attribute: `uid`

Enable profile image synchronization: true

LDAP Admin Filter: `(memberof=cn=admin,ou=groups,dc=sodium,dc=example,dc=com)`

### Network

Network > Known Proxies : `172.31.255.254/32,fdd0:0:0:1000::fe/128`

### Public Live TV Channels

```m3u
#EXTM3U
#EXTINF:-1 tvg-id="DE: Das Erste" tvg-name="Das Erste" group-title="ARD",Das Erste
https://daserste-live.ard-mcdn.de/daserste/live/hls/de/master.m3u8
```

See <https://github.com/jnk22/kodinerds-iptv/blob/master/iptv/clean/clean.m3u> and <https://xmltv.info/> or <https://www.open-epg.com/app/index.php>

## Seerr

Setting up seerr is straight forward. Just follow the onboarding steps.

Add Sonarr (+UHD) and Radarr (+UHD) instances with API keys. Use `media` as hostname.

For Sonarr make sure to enable Season Folders

Setting up Email notifications is recommended.

## Lurker

Open `https://lurker.${DOMAIN}` and create your account. Configure the upstream IRC networks, their authentication and channels in Lurker.

The bouncer listens on `127.0.0.1:6667` inside Gluetun's shared network namespace. The Lounge connects over this loopback interface, so bouncer TLS is disabled and no bouncer port is published. Configure TLS for the upstream IRC connections in Lurker as appropriate for each network.

Create a **read-write API token** under **Settings → API tokens** for The Lounge. **Settings → Bouncer** shows your username and network names. See the [Lurker bouncer documentation](https://docs.lurker.chat/SELF_HOSTING#irc-bouncer-attach-from-other-irc-clients).

## The Lounge

Edit `${APPS_FOLDER}/media/thelounge/config.js`:

Set `public` to `false`
Set `reverseProxy` to `true`
Set `leaveMessage` to `""`
Under `ldap`:
Set `enable` to `true`
Set `url` to `ldap://lldap:3890`
Under `ldap.searchDN`:
Set `rootDN` to `uid=service,ou=people,dc=sodium,dc=example,dc=com`
set `filter` to `(memberOf=cn=admin,ou=groups,dc=sodium,dc=example,dc=com)`
Set `base` to `dc=sodium,dc=example,dc=com`

### Connect through Lurker

In `${APPS_FOLDER}/media/thelounge/config.js`, set `lockNetwork` to `true` and update these fields in the existing `defaults` object:

```javascript
name: "Lurker",
host: "127.0.0.1",
port: 6667,
tls: false,
password: "",
join: "",
```

Keep the other configuration settings, including LDAP. These [network settings](https://thelounge.chat/docs/configuration#default-network) make The Lounge connect to Lurker over the shared loopback interface and prevent direct connections to other IRC servers.

Apply the Compose configuration from the `media` directory, then restart The Lounge to load the edited `config.js`:

```shell
sudo docker compose up -d lurker thelounge
sudo docker compose restart thelounge
```

Sign in to The Lounge as usual, then add one connection per Lurker network:

- **Nick:** your nick on that network in Lurker.
- **Channels:** leave empty; Lurker supplies the channels already joined.
- **Authentication:** `Username + password (SASL PLAIN)`.
- **Account:** `lurker-username/networkname` (the network's name in Lurker, or its numeric ID).
- **Password:** the read-write API token created in Lurker.

The SASL account is your Lurker account; LDAP remains the login for The Lounge's web interface. Keep upstream IRC authentication in Lurker.

Existing direct IRC connections are not migrated automatically and will be rejected by the network lock. Disconnect them and add the corresponding Lurker connections using the settings above. Copy any per-network FiSH settings you need before removing old entries.

## sabnzbd Problems

Temporarily change download category to prevent arr to auto import.

When the download contains unextracted rar files use following commands to fix it:

```shell
sudo docker compose exec -it sabnzbd /bin/bash
cd /data/usenet/complete/
# based on the broken release
cd movies/Big.Buck.Bunny.1080p
unrar x name.part01.rar
# If it asks for a password, its probably in sabnzbd
```
