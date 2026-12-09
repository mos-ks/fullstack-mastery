# Files & object storage

Data decision, as of 2026-11. Back to the [Data index](../data.md). Re-verify versions, licences and prices before committing.

*Where should user uploads, generated media, model artifacts and backups live, and how should files get in and out (presigned uploads, image processing, CDN)?*

Code against the S3 API from day one, even on one box, so the backend can move between local disk, a self-hosted S3 server and a hosted bucket by config. Self-hosted, use SeaweedFS (Apache-2.0); MinIO's community edition is archived and is no longer a default. Hosted in the EU, use Hetzner Object Storage or Cloudflare R2 (zero egress). Use Azure Blob for Azure client work. Uploads go browser → presigned URL → bucket; images are resized on demand by imgproxy or libvips, never in the request thread.

## Recommendation

- **Default:** A hosted S3-compatible bucket (Cloudflare R2 for public or read-heavy files, AWS S3 or Azure Blob inside those clouds), accessed through the S3 API with presigned uploads
- **Runner-up:** Garage (for a multi-site self-hosted cluster)
- **Switch when (most common):** Self-hosted on one box → SeaweedFS; Azure → Blob + SAS; tiny single box → local volume behind an interface
- **Why:**
  - MinIO's community edition stopped shipping binaries (2025-10), entered maintenance mode (2025-12) and was archived (2026), so it can no longer be the self-hosted default
  - SeaweedFS is Apache-2.0, mature and handles many small files well; Garage is AGPL and an S3 subset; RustFS only reached 1.0 in 2026-09
  - The S3 API lets the same code run against SeaweedFS locally, Hetzner, R2 or AWS, so there is no lock-in
  - R2's free egress suits APK, installer and OTA-bundle distribution
- **Choose otherwise when:**
  - Azure client project → Azure Blob with managed identity and user-delegation SAS for uploads
  - Three small sites replicating over WireGuard → Garage
  - Petabyte-scale or block + object from one cluster → Ceph RGW
  - One box, small files, no direct uploads → local volume + Caddy, still behind a storage interface
  - Public media served worldwide → R2 (free egress) or Hetzner plus a CDN
  - You want a MinIO-like console and can tolerate a young project → RustFS, re-evaluated in 2027

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **SeaweedFS** | A distributed blob store and filer with an S3 gateway, built for many small files (haystack design). Single binary, written in Go. | Apache-2.0 | self-hosted | Self-hosted S3 on your own boxes (GPU box, ARM board, NAS) for media, datasets and app files. | You need strict, full S3 semantics with enterprise support; use a hosted bucket instead. |
| **Garage** | A lightweight S3-compatible store from Deuxfleurs, designed for geo-distributed clusters on modest hardware. | AGPL-3.0 | self-hosted | Small multi-site self-hosted clusters, e.g. a copy at home and a copy at a friend's or office. | You need full S3 feature parity or very high throughput. |
| **MinIO (community edition)** | Formerly the default self-hosted S3 server. The company now sells the proprietary AIStor. | AGPL-3.0 (community source); AIStor is commercial | self-hosted | Existing deployments buying time while they migrate, or paid AIStor customers. | This is a new deployment; pick SeaweedFS, Garage or RustFS. |
| **RustFS** | A new S3-compatible distributed object store in Rust, positioned as the Apache-licensed MinIO replacement. | Apache-2.0 | self-hosted | Teams who want a MinIO-shaped replacement and can wait for it to mature. | The data matters today; re-evaluate in 2027. |
| **Ceph RGW** | The RADOS Gateway: the S3/Swift interface of the Ceph distributed storage system. | LGPL-2.1/3.0 | self-hosted | Organisations running their own multi-node storage cluster. | You are one person with a few boxes. |
| **Hetzner Object Storage** | S3-compatible hosted object storage in German and Finnish data centres. | proprietary service | hosted | An off-site, EU-resident bucket for backups and public media at low cost. | You need S3-grade durability SLAs, events or fine-grained IAM. |
| **Cloudflare R2** | S3-compatible object storage with no egress fees, fronted by Cloudflare's CDN. | proprietary service | hosted | Public media, downloads (APKs, OTA bundles) and anything read-heavy served to the internet. | Strict EU-sovereignty rules apply, or the workload is mostly small writes. |
| **AWS S3 / Azure Blob / Backblaze B2** | The reference S3 service, Azure's object store, and a low-cost S3-compatible provider. | proprietary services | hosted | S3 for AWS shops; Azure Blob for Azure client work; B2 for cheap off-site backups. | There is heavy public egress (use R2) or strict EU sovereignty (use Hetzner or self-hosting). |
| **Local disk / volume (+ reverse proxy or CDN)** | Files in a Docker volume or directory, served by Caddy/nginx or via a Cloudflare Tunnel with caching. | n/a | self-hosted | Single-box apps, prototypes and podcast-style media on one server. | You will ever run two app replicas, need direct-from-client uploads, or host in the cloud. |

## Pros and cons

- **SeaweedFS** (Mature (since 2015), very active releases; production at large scale)
  - Pros: Starts as one process (`weed server -s3`) and scales to volume servers, replication and erasure coding · O(1) disk seeks for small files; good for thumbnails, audio and dataset shards · Also offers a POSIX filer (FUSE mount), WebDAV and async replication to a cloud bucket for off-site copies · Apache-2.0, with no AGPL or open-core strings
  - Cons: Many components and options; the docs are a wiki of varying depth · S3 compatibility is broad but not total (check IAM policy features and object lock) · Effectively a single-maintainer-led project
- **Garage** (In production since 2020; v2.x line, with v2.3.0 (2026-04) adding single-node mode flags)
  - Pros: Tiny footprint, a single Rust binary; runs well on ARM boards and old machines · Built for replication across sites over the internet (three homes, three copies) · Simple operations model
  - Cons: Implements an S3 subset (no versioning or object lock in older versions; check needs) · AGPL (fine for internal use) · Optimised for resilience, not raw throughput
- **MinIO (community edition)** (Wound down: admin console stripped 2025-05, binaries and Docker images stopped 2025-10, maintenance mode 2025-12-03, repository archived in 2026 (sources give 2026-02 or 2026-04-25))
  - Pros: Excellent S3 compatibility and performance; huge install base and documentation · Community forks (e.g. pgsty/minio, OpenMaxIO) rebuild binaries and restore the console
  - Cons: No upstream security fixes for the community edition, so any CVE stays open unless a fork patches it · No official images: `minio/minio:latest` is frozen · Fork longevity is unproven
- **RustFS** (Young: open-sourced 2025-07, beta 2026-04, 1.0 GA 2026-09; some features still preview)
  - Pros: MinIO-like UX and console; erasure coding, lifecycle, multipart · Permissive license
  - Cons: Weeks-old 1.0, so it has a small production track record · Performance claims are mostly vendor-reported
- **Ceph RGW** (Very mature, used at petabyte scale)
  - Pros: The most complete self-hosted S3 implementation; block and file storage from the same cluster · Proven at huge scale
  - Cons: Needs several nodes, fast networking and real Ceph skills; overkill below about 100 TB
- **Hetzner Object Storage** (GA since 2024; occasional degraded-performance incidents reported in 2026)
  - Pros: EU-only data residency with a German provider, which simplifies the GDPR story · About €6.49/month base including 1 TB storage and 1 TB egress; extra storage about €8.70/TB-month, extra egress about €1/TB; API calls free
  - Cons: Fewer features than S3 (limited IAM, lifecycle and event notifications) · Reliability incidents under heavy traffic (status notices in 2026-07)
- **Cloudflare R2** (GA since 2022, widely used)
  - Pros: $0 egress; about $0.015/GB-month standard, with a free tier of 10 GB and 1M Class A / 10M Class B operations · Public buckets or custom domains get CDN caching; Image Transformations available · An EU jurisdiction option for data location
  - Cons: Class A operations at $4.50 per million can dominate for many small writes · A US company (CLOUD Act), so personal data needs a DPA and a transfer assessment
- **AWS S3 / Azure Blob / Backblaze B2** (Very mature)
  - Pros: S3: the reference API, eleven nines durability, events, object lock, every feature · Azure Blob: native for Azure client projects (managed identity, private endpoints, SAS tokens) · B2: $6.95/TB-month (since 2026-05-01), API calls free, free egress up to 3× stored data
  - Cons: S3 and Azure egress fees are high for public media · Azure Blob is not S3-compatible; use an abstraction (fsspec, object_store, or Azure SDK + S3 SDK) · B2 is a US company, with EU regions available
- **Local disk / volume (+ reverse proxy or CDN)** (n/a)
  - Pros: Simplest possible; fast; nothing to run · Fine for a single host with modest files
  - Cons: Ties the app to one host; no presigned URLs, so uploads go through the app · Backups and replication are on you; the disk fills silently

## Traps

- Starting a new deployment on `minio/minio`: the community edition is archived, and the image gets no security fixes.
- Streaming uploads through the API server: use presigned PUT/POST URLs (S3) or user-delegation SAS (Azure) with a content-length range and content-type policy, then verify server-side by HEAD plus magic-byte sniffing.
- Trusting client-supplied filenames and MIME types; generate the object key (uuidv7/sha256) server-side and re-check the type.
- Resizing images inside the request thread with Pillow; use imgproxy (MIT core) or libvips/sharp behind a cache, and strip EXIF GPS data from user photos (GDPR).
- Public buckets for private data; serve private files with short-lived presigned GET URLs.
- Treating replication as backup: deletes replicate too. Turn on versioning or object lock and keep an offline or immutable copy.
- Putting SQLite or vector-index files on Azure Files, SMB or NFS.
- Forgetting egress: S3 or Azure egress for public media can exceed storage cost many times over; R2 and B2 (within 3×) avoid it.
- Mixing Azure Blob SDK calls throughout the code; hide storage behind one small interface so the backend is a config switch.

## Sources

- [SeaweedFS on GitHub](https://github.com/seaweedfs/seaweedfs), 2026
- [Vegard IT: MinIO alternatives](https://vegardit.com/en/blog/minio-alternatives/), 2026
- [Garage project](https://garagehq.deuxfleurs.fr/), 2026
- [Self-hosted S3 after MinIO (DEV)](https://dev.to/productimpossible/self-hosted-s3-after-minio-lightweight-alternatives-for-2026-2jl0), 2026
- [MinIO community edition archived (summary of timeline)](https://stormdevelopments.ca/blog/minio-s-community-edition-is-archived-what-still-runs-in-2026/), 2026
- [MinIO Is Dead, Long Live MinIO (fork)](https://blog.vonng.com/en/db/minio-resurrect/), 2026
- [Linuxiac: RustFS 1.0 reaches GA](https://linuxiac.com/rustfs-1-0-s3-compatible-object-storage-reaches-ga/), 2026-09
- [Ceph Object Gateway docs](https://docs.ceph.com/en/latest/radosgw/), 2026
- [Sliplane: Hetzner Object Storage alternatives (pricing as of 2026-07)](https://sliplane.io/blog/hetzner-object-storage-alternatives), 2026-07
- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/), 2026-10
- [Upstash KB: R2 pricing in 2026](https://upstash.com/kb/cloudflare-r2-pricing-in-2026-storage-operations-and-real-monthly-bills), 2026
- [Backblaze B2 pricing 2026 (price change 2026-05-01)](https://leanopstech-web.pages.dev/blog/backblaze-b2-pricing-2026/), 2026
- [Azure Blob Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/), 2026
- [Caddy file_server docs](https://caddyserver.com/docs/caddyfile/directives/file_server), 2026
