# Watchtower for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Watchtower](https://github.com/containrrr/watchtower) — a container
auto-updater: it watches the Docker containers on your NAS, pulls new
images when they are published, and recreates containers with the same
settings, so your apps stay up to date without manual updates — for
TerraMaster NAS devices running TOS 7.0+.

Watchtower talks to the Docker engine through the Docker socket
(mounted with write access, because it must stop and recreate
containers) and runs as a background daemon with no web interface: it
checks for updates once a day by default, and you can see what it did
in the container log. Packaged from the official Watchtower Docker
image (Apache-2.0 license). By default no login is configured and the
optional HTTP API is disabled: the App Center Open button shows no
page. Old images are kept by default; set `WATCHTOWER_CLEANUP=true` to
remove replaced images after an update.

## Package contents

The submitted package (`watchtower-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `watchtower-fe2131art.lang` | Multilingual listing text (26 languages) |
| `watchtower-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`containrrr/watchtower:1.7.1` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships its own
healthcheck (`/watchtower --health-check`).

Web UI port: **none** — Watchtower is a daemon with no web interface.
Port 18104 (host) → 8080 (container) is pre-wired for the optional
HTTP API, which is disabled by default; enabling it requires setting
your own `WATCHTOWER_HTTP_API_TOKEN` (see the listing text).

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/watchtower/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-watchtower#privacy-policy

## Licence

Upstream licence: Apache-2.0 (full text in `upstream-LICENSE.txt`).
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
