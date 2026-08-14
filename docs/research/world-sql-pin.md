# World-SQL pin: classic-db vs VMaNGOS

Ticket: https://github.com/theCurrentz/wowtome/issues/11  
Observed: 2026-08-14. Primary sources: GitHub API and repo files. Moving tags change. Re-check SHAs before Distill vendors.

## Question

Which world-SQL pin should Distill vendor: `cmangos/classic-db` or VMaNGOS sqlite?

## Recommendation

Pin **cmangos/classic-db**. Do not pin VMaNGOS sqlite for Era Distill.

Reasons:

1. classic-db targets client 1.12.1 (build 5875), 1.12.2, and 1.12.3. That matches Catalog Version `era`.
2. classic-db is GPL-3. wowtome is GPL-3. Redistribute `LICENSE.md` with any copy of the dump.
3. A full world dump lives in the git tree. Distill can clone one SHA. No live web scrape.
4. GitHub also publishes a daily install zip. Distill can download that zip by URL and check the asset digest.

VMaNGOS is a progressive 1.2–1.12 core. Its sqlite zip is a moving `db_latest` snapshot. The base world dump is not in `vmangos/core`. CI pulls `world_full_14_june_2021.7z` from `brotalnia/database`. GitHub marks the core license GPL-2.0.

## How Distill gets an install artifact (no scrape)

Do not commit dump bytes into wowtome. Keep a pin file (SHA, URL, size, digest). Fetch at Distill time.

### Path A (preferred): GitHub release zip

1. Record git commit `250a705a462c1acb457d3002359c7e0052c4dafe` (`master` / tag `latest` on 2026-08-14).
2. Download one asset from https://github.com/cmangos/classic-db/releases/tag/latest
3. Check size and sha256 digest (GitHub `digest` field).
4. Keep `LICENSE.md` and `COPYRIGHT.md` next to the dump in the Distill cache.

World SQL only:

| Field | Value |
| --- | --- |
| Asset | `classic-world-db.zip` |
| Bytes | 20498001 |
| sha256 | `17ad7a36db3e8d8915e7779df58b4dc7f0a513cceffa9b2c89ba4da03444c60d` |
| URL | https://github.com/cmangos/classic-db/releases/download/latest/classic-world-db.zip |

SQLite (world plus characters, realmd, logs):

| Field | Value |
| --- | --- |
| Asset | `classic-sqlite-db.zip` |
| Bytes | 38119435 |
| sha256 | `0f65b89e2b5dc74bb851005378565bcf014ded36189ef794f5d074a3da5e5ef1` |
| URL | https://github.com/cmangos/classic-db/releases/download/latest/classic-sqlite-db.zip |

Workflow `.github/workflows/build-release.yml` names the world sqlite file `classicmangos.sqlite` after `mysql2sqlite`. Distill should use that file only.

Tag `latest` moves. A later Distill run must update the git SHA and the asset digest. Do not treat the word `latest` as a frozen pin.

Skip `classic-db-mysql-server.zip` (331535443 bytes). It is a Windows MySQL tree, not Distill input.

### Path B: git clone, no release zip

1. `git clone https://github.com/cmangos/classic-db.git`
2. `git checkout 250a705a462c1acb457d3002359c7e0052c4dafe`
3. Use `Full_DB/ClassicDB_1_12_1_z2815.sql.gz` (12959882 bytes, blob SHA `0a77f5230a3d5d6db968678203dfe3b30c34b8a9`).
4. Run `./InstallFullDB.sh` as README says. That applies `Updates/` on a MySQL server.

Path B needs MySQL. Path A does not, if Distill reads sqlite.

## classic-db facts

Repo: https://github.com/cmangos/classic-db  
Default branch: `master`. GitHub `license.spdx_id`: `GPL-3.0`. GitHub `size`: 414425 (KiB).

HEAD on 2026-08-14:

- SHA `250a705a462c1acb457d3002359c7e0052c4dafe`
- Date 2026-08-10T21:02:04Z
- Message: Restore two key gobject link in mangos_string 517

License files (must ship with redistributable packages; README):

| File | Bytes | Blob SHA |
| --- | --- | --- |
| `LICENSE.md` | 35148 | `e72bfddabc15be5718a7cc061ac10e47741d8219` |
| `COPYRIGHT.md` | 1123 | `c937ba58315704d61130f5bd8d023e59ccadd0d8` |
| `AUTHORS` | 954 | `d15e41e90991b75b1aacd3bdbddc04f50b5d93cc` |

`LICENSE.md` is GNU GPL version 3, 29 June 2007. `COPYRIGHT.md` states Blizzard trademarks and a Fair Use claim for demo content. Distill copies those files. Distill does not resolve Blizzard IP (other ticket).

Release `latest` (Development Build 2026-08-14), `created_at` 2026-08-10T21:02:04Z, `published_at` 2026-08-14T07:07:01Z:

| Asset | Bytes | sha256 |
| --- | --- | --- |
| `classic-all-db.zip` | 20968464 | `e4cc758e9f9b14e8907b1de7010dcd30e92e56c90b80ed2f4248c5d162f41b6d` |
| `classic-world-db.zip` | 20498001 | `17ad7a36db3e8d8915e7779df58b4dc7f0a513cceffa9b2c89ba4da03444c60d` |
| `classic-sqlite-db.zip` | 38119435 | `0f65b89e2b5dc74bb851005378565bcf014ded36189ef794f5d074a3da5e5ef1` |
| `classic-db-mysql-server.zip` | 331535443 | `c1bd121e84e2b6371bbb4f7f84c3fac2479853796de0373c09da4266fc6ee0b6` |

Version tags exist (`v1.12.1` SHA `cd0c426a3b2ff56dd518bf009025299468e60fdb`, 2023-10-09) but those releases have **no assets**. Distill should not use `v1.12.1` as an install zip. Use git SHA plus `latest` asset digest, or Path B.

## VMaNGOS facts (not the pin)

Repo: https://github.com/vmangos/core  
Default branch: `development`. GitHub `license.spdx_id`: `GPL-2.0`. GitHub `size`: 97196 (KiB).

HEAD / `db_latest` object on 2026-08-14:

- SHA `18e37d1fe736a46ff916404d13e58302b5f05ef0`
- Date 2026-08-14T05:25:36Z
- Message: Store separate copy of creature groups per map.

License file `LICENSE`: 18737 bytes, blob SHA `dc6ebbbcde081afa3c3f2cde18068f9965c595c9`. Text is GNU GPL version 2, June 1991, plus an OpenSSL exception for vMaNGOS. Some CI scripts in the same repo say “version 2, or any later version.” Distill should treat the `LICENSE` file as GPL-2 unless legal review says otherwise.

README Downloads: tag `db_latest` is “Latest MySQL 5.6 development database snapshot; no updates required.” Workflow `.github/workflows/development-db-dump.yaml` builds `db-{shortsha}.zip` (mysql-dump) and `db-sqlite-{shortsha}.zip` (sqlite-dump: `mangos.sqlite`, `logon.sqlite`, `logs.sqlite`, `characters.sqlite`).

Release `db_latest` (Development Database Snapshot 2026-08-14), prerelease true:

| Asset | Bytes | sha256 |
| --- | --- | --- |
| `db-18e37d1.zip` | 30497142 | `f4101da8058a1f49d90b1820331b3d057f89b4f41bec624ebb8de8bdc27678a5` |
| `db-sqlite-18e37d1.zip` | 42475854 | `eb4b254630dc5fd1ce35dbf1b4bd3d3807e38c84d242c58d26e113da2f72c13d` |

URLs:

- https://github.com/vmangos/core/releases/download/db_latest/db-18e37d1.zip
- https://github.com/vmangos/core/releases/download/db_latest/db-sqlite-18e37d1.zip

To rebuild without that zip, CI still downloads a **third** artifact: https://github.com/brotalnia/database/raw/master/world_full_14_june_2021.7z (16898241 bytes, blob SHA `5477c4a1ecfda1e22653bde747d02ca101d0ca18`), then applies `sql/migrations/` (2628 blobs under `sql/`). That is not a live Wowhead scrape, but it is two moving GitHub sources plus MySQL 5.6.

## Size note (do not vendor)

Approximate Distill cache, not git:

- classic-db world zip: ~20 MiB
- classic-db sqlite zip: ~36 MiB
- classic-db Full_DB gz in git: ~12 MiB
- VMaNGOS sqlite zip: ~40 MiB

wowtome git stays small if Distill fetches these outside the repo.

## Sources

- https://github.com/cmangos/classic-db (README.md, LICENSE.md, COPYRIGHT.md, Full_DB/, InstallFullDB.sh)
- https://api.github.com/repos/cmangos/classic-db
- https://api.github.com/repos/cmangos/classic-db/releases/tags/latest
- https://github.com/cmangos/classic-db/blob/master/.github/workflows/build-release.yml
- https://github.com/vmangos/core (README.md, LICENSE)
- https://api.github.com/repos/vmangos/core/releases/tags/db_latest
- https://github.com/vmangos/core/blob/development/.github/workflows/development-db-dump.yaml
- https://github.com/vmangos/core/blob/development/.github/scripts/prepare-sql-test-environment.sh
- https://github.com/brotalnia/database (world_full_14_june_2021.7z)
- wowtome `LICENSE` (GPL-3)
