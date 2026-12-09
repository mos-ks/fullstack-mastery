# Where it runs (hosting)

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*Where should each app run: own hardware at home, an EU VPS or dedicated server, a hyperscaler, or a PaaS?*

Split by who depends on it. Personal and GPU-heavy workloads run best on your own hardware (a GPU box, an ARM board) behind WireGuard; anything other people rely on goes to an EU host with a signed DPA: a Hetzner/netcup/OVH VM for cheap always-on services, Azure Container Apps (EU region) for client and team products. US PaaS and edge platforms are fine for static frontends, less so for personal data.

## Recommendation

- **Default:** Hetzner Cloud (EU) VM running Docker Compose for an always-on production service; Azure Container Apps (EU region) when a team or client needs managed services
- **Runner-up:** netcup or OVHcloud as the EU VM provider if Hetzner's 2026 prices or stock don't suit
- **Switch when (most common):** Static site → Cloudflare Pages; sovereign-cloud requirement → hyperscaler EU; cloud GPUs → hourly rental
- **Why:**
  - Owned GPUs are a cost advantage: renting large GPU memory around the clock costs far more than the power bill of a box you own
  - A home line is a single point of failure with no SLA and often no public IPv4; customers should not depend on it.
  - EU-owned providers avoid the US CLOUD Act question entirely, which makes GDPR answers short for clients.
- **Choose otherwise when:**
  - Static frontend or marketing site → Cloudflare Pages (free, fast; no personal data there)
  - A demo must be public today and holds no personal data → Render/Fly.io in an EU region
  - Customer requires a sovereign or hyperscaler cloud → Azure (EU Data Boundary) or AWS European Sovereign Cloud
  - You need GPUs in the cloud for customers → hourly GPU rental (EU providers or Azure) rather than buying a second GPU box, until utilisation is proven

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Own hardware at home (a GB10-class GPU box, an ARM board, a mini PC)** | Your machines on a residential line, reached over WireGuard. | n/a | self-hosted | Local LLMs, personal assistants, eval and batch jobs, dev | customers or a team need it up when you're asleep |
| **Hetzner / netcup / OVHcloud (EU VPS and dedicated)** | EU-owned providers with German/French data centres, VMs from a few euros, dedicated servers, S3-compatible storage. | n/a | hosted | Always-on public services, relays, backup targets, a public front for home services | a client mandates Azure/AWS or you need managed databases |
| **Azure / AWS / GCP** | Hyperscalers with managed containers (Azure Container Apps, ECS/App Runner, Cloud Run), databases and identity. | n/a | hosted | Team and client products, regulated customers who require a hyperscaler | a personal app with a handful of users; a VPS is cheaper and simpler |
| **Fly.io / Render / Railway (container PaaS)** | Push a Dockerfile or repo, get a running HTTPS service, with managed Postgres add-ons. | n/a | hosted | Prototypes and demos that need a public URL today | personal or sensitive data (health, pharma, HR) and EU customers ask who hosts it |
| **Vercel / Netlify / Cloudflare Pages + Workers** | Edge platforms for static sites, SSR frontends and small serverless functions. | n/a | hosted | Marketing sites, docs, static SPAs, small edge APIs | the backend holds personal data or runs long jobs |
| **Shared web hosting (e.g. German WordPress hosts)** | Managed PHP/MySQL hosting with git or FTP deploys. | n/a | hosted | WordPress sites and simple landing pages | you need anything beyond PHP |

## Pros and cons

- **Own hardware at home (a GB10-class GPU box, an ARM board, a mini PC)** (what you run today)
  - Pros: GPU capacity (128 GB unified memory) that would cost thousands per month to rent · Data never leaves your control, the strongest GDPR position for personal data · No marginal cost per experiment
  - Cons: Single point of failure: power, router, ISP outage, disk · Residential uplink is slow and often asymmetric; many German cable/fibre lines use DS-Lite/CGNAT with no public IPv4 · Electricity cost (German household tariffs are among Europe's highest) · ISP terms may forbid running servers; no SLA
- **Hetzner / netcup / OVHcloud (EU VPS and dedicated)** (very mature; Hetzner raised cloud prices 30–37% from 2026-04-01 (CX22 €3.29 → €4.49 ex VAT) on DRAM/NAND costs)
  - Pros: EU company, EU data centres, standard Art. 28 DPA: no US CLOUD Act exposure · Still 3–10× cheaper than hyperscaler VMs for always-on workloads · Hetzner has Object Storage, Storage Boxes for backups, firewalls, load balancers
  - Cons: You run the OS, patching, backups and monitoring yourself · Fewer managed services (no managed Postgres at Hetzner) · GPU servers are scarce and not cheap · Prices rose in 2026; no longer 'free-like'
- **Azure / AWS / GCP** (very mature; Microsoft EU Data Boundary complete 2025; AWS European Sovereign Cloud GA 2026-01-14 (Brandenburg, eusc-de-east-1))
  - Pros: Managed Postgres, secrets, identity, scale-to-zero containers · Enterprise customers and procurement accept them by default · EU regions plus sovereign offerings for regulated customers
  - Cons: US parent companies: CLOUD Act risk handled by contract and SCCs/DPF, not eliminated · Costs grow quietly (egress, logs, NAT, idle databases) · Complex IAM; easy to misconfigure
- **Fly.io / Render / Railway (container PaaS)** (mature; all three changed pricing in 2026 (Render workspace pricing, Railway card requirement on Hobby, Fly.io snapshot and private-network fees))
  - Pros: Fastest path from repo to URL · EU regions available (Frankfurt/Amsterdam) · Preview environments, zero ops
  - Cons: US companies; data processing addendum needed and data still US-controlled · Per-seat and usage pricing makes bills hard to predict · Lock-in to platform blueprints (render.yaml, fly.toml)
- **Vercel / Netlify / Cloudflare Pages + Workers** (very mature)
  - Pros: Global CDN, instant deploys, generous free tiers for static sites · Cloudflare Workers + R2 (no egress fees) + D1 are cheap for light APIs
  - Cons: US companies; EU data localisation is an enterprise add-on · Functions have runtime and duration limits; not for GPU or long jobs · Vercel bills spike on traffic surges
- **Shared web hosting (e.g. German WordPress hosts)** (very mature)
  - Pros: Cheap, German hosts sign DPAs, backups and TLS included
  - Cons: PHP/WordPress only; no containers or background workers

## Traps

- Letting outside users depend on a home box: a router reboot or ISP outage becomes a customer outage.
- Assuming a public IPv4 at home: DS-Lite/CGNAT lines can't port-forward IPv4; use a tunnel or a VPS relay (see edge-network).
- Choosing 'EU region' and thinking the GDPR question is closed; a US-parent provider still needs a DPA and transfer assessment, and customers may ask.
- Ignoring idle costs on hyperscalers: Container Apps environments, Log Analytics ingestion, NAT gateways and public IPs bill even with zero traffic.
- Pricing from 2024 blog posts: Hetzner and the US PaaSes all repriced in 2026.

## Sources

- [Reaching a home server behind DS-Lite or CGNAT (SSD Nodes, DE)](https://www.ssdnodes.com/learn/lang/de/reach-a-home-server-behind-ds-lite-or-cgnat), 2026
- [Hetzner to raise prices by up to 37 percent from April 1 (Tom's Hardware)](https://www.tomshardware.com/tech-industry/hetzner-to-raise-prices-by-up-to-37-percent-from-april-1), 2026-03
- [Hetzner price increases (Northflank)](https://northflank.com/blog/hetzner-cloud-server-price-increases), 2026
- [Opening the AWS European Sovereign Cloud (AWS News Blog)](https://aws.amazon.com/blogs/aws/opening-the-aws-european-sovereign-cloud), 2026-01
- [Microsoft EU Data Boundary](https://learn.microsoft.com/en-us/privacy/eudb/eu-data-boundary-learn), 2025
- [Railway vs Render vs Fly.io pricing 2026 (competitor blog, verify on vendor pages)](https://sota.io/blog/railway-vs-render-vs-fly-pricing-2026), 2026
- [Cloudflare Data Localization Suite](https://www.cloudflare.com/data-localization/), 2026
