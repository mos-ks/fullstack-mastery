# Backups and restore

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*Which tools copy files and databases off the machine, where do the copies go, and how do you prove a restore works?*

Use one deduplicating, encrypted file-backup tool (restic by default) for files and dumps, a database-aware method for Postgres (pg_dump nightly for small databases, pgBackRest or WAL-G for point-in-time recovery) and Litestream or `.backup` for SQLite, and send copies to two places, one of them off-site in the EU. A backup counts only once you've restored from it: schedule a monthly restore drill and alert when a backup heartbeat is missed.

## Recommendation

- **Default:** restic to an EU off-site target (plus a local copy), pg_dump nightly or pgBackRest/WAL-G for PITR, Litestream for SQLite, monthly restore drill, heartbeat alert on every backup job
- **Runner-up:** Borg 1.4 + borgmatic if you prefer one config that also dumps databases and pings monitors
- **Switch when (most common):** Minutes of data loss is too much → pgBackRest/WAL-G; managed DB → provider PITR plus an off-account dump; laptops → Kopia
- **Why:**
  - Personal data with only same-disk copies is the most common real gap; one restic timer plus an EU off-site target closes it (GDPR Art. 32)
  - restic is a single binary on arm64, encrypted by default and supports both SFTP and S3, so one tool covers home and cloud.
  - pgBackRest's 2026 maintainer crisis argues for keeping pg_dump as a portable second method even when using PITR.
  - Untested backups fail silently; a heartbeat and a scripted restore catch that.
- **Choose otherwise when:**
  - Data loss window must be minutes for Postgres → pgBackRest or WAL-G with WAL archiving
  - Database is managed on Azure → rely on Flexible Server PITR, plus a periodic pg_dump to another account or region
  - Windows/macOS laptops → Kopia with its GUI
  - Backups mainly to an SSH box and you want built-in DB hooks → Borg 1.4 + borgmatic

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **restic** | Single-binary, encrypted, deduplicating backup to local disks, SFTP, S3, B2, Azure, GCS and anything rclone reaches. | BSD-2-Clause | library | Default file and dump backups on Linux servers, GPU boxes and ARM boards | you want a GUI for laptops (use Kopia) |
| **Kopia** | Encrypted, deduplicating backup with CLI, GUI and a repository server; compression and policies built in. | Apache-2.0 | library | Laptops and desktops (Windows included) plus servers | you want the most battle-tested repo format |
| **BorgBackup + borgmatic** | Deduplicating, encrypted backups over SSH; borgmatic adds config, scheduling, DB dumps and healthcheck pings. | BSD-3-Clause (Borg); GPL-3.0 (borgmatic) | library | Servers backing up to an SSH target, with borgmatic doing everything | your off-site target is S3/Blob |
| **rclone** | rsync for 70+ storage providers; sync, copy, mount, and a `crypt` overlay. | MIT | library | Second-copy transport and cloud-to-cloud copies | used alone as the backup |
| **Postgres: pg_dump / pgBackRest / WAL-G / Barman** | Logical dumps vs physical backups with WAL archiving for point-in-time recovery (PITR). | pg_dump PostgreSQL; pgBackRest MIT; WAL-G Apache-2.0; Barman GPL-3.0 (EDB) | library | pg_dump for small app DBs; pgBackRest/WAL-G once data loss of a day is unacceptable | the DB is managed (Azure Flexible Server has PITR built in) |
| **SQLite: Litestream / sqlite3 .backup / VACUUM INTO** | Continuous WAL streaming of SQLite to S3-compatible storage, or consistent online snapshots. | Litestream Apache-2.0; SQLite public domain | library | SQLite-backed services (Uptime Kuma, Bugsink, small apps) | n/a |
| **Off-site targets: Hetzner Storage Box / Object Storage, Backblaze B2 (EU), Azure Blob, external disk** | Where the second copy lives. | n/a | hosted | Hetzner Storage Box for home and VPS backups | n/a |

## Pros and cons

- **restic** (very mature; 0.19.0 2026-06 (faster index, lower memory), 0.19.1 2026-07)
  - Pros: Always encrypted, content-addressed, dedup across hosts · Many backends incl. Hetzner Storage Box and S3; `restic check --read-data-subset` for verification · Simple CLI; resticprofile or autorestic add scheduling
  - Cons: No built-in scheduler or UI · Prune on large repos is slow and memory-hungry · Lose the password and the data is gone
- **Kopia** (mature (0.2x line), active)
  - Pros: Desktop GUI and retention policies built in · Fast, good compression, many backends
  - Cons: Still pre-1.0 versioning · Smaller community than restic or Borg
- **BorgBackup + borgmatic** (very mature; stable is 1.4.5 (2026-07); 2.0 still beta (b24/b25, 2026-09) and not for production)
  - Pros: Excellent compression and speed · borgmatic handles Postgres/MySQL/SQLite dumps and monitoring hooks · Hetzner Storage Box and BorgBase speak Borg natively
  - Cons: SSH targets only (no native S3) · 2.0 will need a repository migration when it ships
- **rclone** (very mature)
  - Pros: Moves restic/Kopia repos or dumps to any cloud · Server-side copies between providers
  - Cons: A sync is not a backup: deletions and ransomware propagate without versioning
- **Postgres: pg_dump / pgBackRest / WAL-G / Barman** (pgBackRest: sole maintainer archived it in spring 2026, then AWS, Percona, Supabase and pgEdge funded it; 2.59.0 2026-07 (PG 19 support), 2.59.2 2026-09. WAL-G and Barman mature)
  - Pros: pg_dump: one command, portable across versions, perfect under ~10–20 GB · pgBackRest/WAL-G: PITR to any second, incremental, parallel, S3/Azure targets · Barman: managed backup server for many clusters
  - Cons: pg_dump loses everything since the last dump and is slow to restore at size · PITR tools need WAL archiving config and monitoring · pgBackRest's 2026 maintainer scare shows bus-factor risk
- **SQLite: Litestream / sqlite3 .backup / VACUUM INTO** (Litestream 0.5.x (0.5.0 late 2025, users advised waiting a few patches; 0.5.5 latest seen); `.backup` built in)
  - Pros: Litestream gives near-zero data loss for SQLite apps · `.backup`/`VACUUM INTO` are safe while the app runs, unlike `cp`
  - Cons: Litestream 0.5 changed the replica format; test restores after upgrading
- **Off-site targets: Hetzner Storage Box / Object Storage, Backblaze B2 (EU), Azure Blob, external disk** (mature)
  - Pros: Storage Box speaks SFTP/Borg/restic natively at a few euros per TB, EU-owned · S3 Object Lock (immutability) on B2/Hetzner protects against ransomware · An external disk kept offline is the cheapest air gap
  - Cons: US providers need a DPA for personal data · Offline disks only help if someone rotates them

## Traps

- Same-disk copies called backups: a disk failure, theft or ransomware takes both.
- Copying a live Postgres data directory or SQLite file with `cp`/rsync: the copy is often corrupt; use pg_dump, pgBackRest or `.backup`.
- The restic/Borg password or age key stored only on the machine being backed up.
- rclone sync as the only copy: deletions sync too.
- Backups that nobody restores: schedule a drill (restore to a scratch container, run a query, compare counts) and log the time it took.
- Forgetting non-data secrets: Android keystore, WireGuard keys, Caddy config, compose files, .env/SOPS keys.
- Retention without GDPR thinking: deleted users live on in backups; document the backup retention period in the privacy notice.

## Sources

- [Restic 0.19.1 released](https://restic.net/blog/2026-07-05/restic-0.19.1-released/), 2026-07
- [Kopia](https://kopia.io/), 2026
- [Borg (backup software), release history](https://en.wikipedia.org/wiki/Borg_(backup_software)), 2026-09
- [borg 2.0.0b22 notes: do not use in production](https://newreleases.io/project/github/borgbackup/borg/release/2.0.0b22), 2026
- [rclone](https://rclone.org/), 2026
- [PostgreSQL backup tool gets some backup of its own (The Register)](https://www.theregister.com/databases/2026/05/20/postgresql-backup-tool-gets-some-backup-of-its-own-after-sole-maintainer-sounds-alarm/5242822), 2026-05
- [pgBackRest 2.59.0 released](https://postgresql.org/about/news/pgbackrest-2590-released-3355), 2026-07
- [Litestream v0.5.1 released (Fly community)](https://community.fly.io/t/litestream-v0-5-1-released/26176), 2025
- [Hetzner Storage Box docs](https://docs.hetzner.com/storage/storage-box/general/), 2026
