# Adminer for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Adminer](https://www.adminer.org/) — a database management tool in
a single PHP file: manage MySQL, MariaDB, PostgreSQL, SQLite, MS SQL,
Oracle and other databases from your browser — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no database server of its own: point Adminer at a
database server you already run. Packaged from the official Adminer
Docker image on Docker Hub (Apache License 2.0 or GPL 2.0). Adminer
itself has no login: sign in with the credentials of the database
server you connect to. Adminer 6.x refuses passwordless database
access by design, so a server account with a password is required.

## Package contents

The submitted package (`adminer-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `adminer-fe2131art.lang` | Multilingual listing text (26 languages) |
| `adminer-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`adminer:6.3.1` (multi-architecture: `linux/amd64` + `linux/arm64`),
pinned to a fixed version tag. Version 6.3.2 of Adminer was released
on 2026-12-04 but has no official Docker image yet, so this package
is honestly versioned 6.3.1 — the newest version with a dual-arch
official image. The image ships no healthcheck of its own, so the
compose adds one: a `wget` probe of `/` (the image is Alpine-based,
so busybox `wget` is available).

Web UI port: **18107** (host) → 8080 (container). The package mounts
no data volume, deliberately: Adminer is stateless, and everything
it serves lives at `/var/www/html` inside the image — binding an
empty data folder over that path would hide `adminer.php` itself.
The compose deliberately has no `user:` line: the image is built
with `USER adminer` (uid 100), so the server already runs
unprivileged by design.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/adminer/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-adminer#privacy-policy

## Licence

The upstream licence full text is in `upstream-LICENSE.txt` in this repository.
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
