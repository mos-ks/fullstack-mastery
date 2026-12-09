# Containers & orchestration

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*How should a solo builder package and run services: plain Compose, Podman, a self-hosted PaaS, or Kubernetes?*

Package everything as OCI images; the decision is what starts, restarts and updates them. For one to three hosts, Docker Compose (v5 line) with pinned image tags and healthchecks is the default; Kubernetes (k3s) only pays once you need several nodes, rolling updates without downtime, or a team that already runs it.

## Recommendation

- **Default:** Docker Compose: pinned image tags or digests, healthchecks, restart policies, one compose.yaml per app
- **Runner-up:** Podman + Quadlet for rootless, systemd-supervised services on a host you control
- **Switch when (most common):** 3+ nodes and zero downtime → k3s or managed k8s; Azure team project → Container Apps; a few VPSes → Kamal 2
- **Why:**
  - One host per app is the common reality for small teams, and Compose is the smallest tool that restarts, health-checks and recreates a stack.
  - Kubernetes adds a control plane to patch and back up; k3s is light but still Kubernetes, which one box does not need.
  - Self-hosted PaaS panels are high-value targets (Coolify's 2026-01 CVSS 10 flaws); behind WireGuard the panel buys little.
  - Compose files are the format every vendor ships, which keeps agents productive.
- **Choose otherwise when:**
  - A service must survive a node failure or roll out without downtime across 3+ nodes → k3s (or the client's managed Kubernetes)
  - Client or team project on Azure → Azure Container Apps (managed, scales to zero)
  - Several small public web apps on one VPS and you want PR previews and a UI → Coolify v4 behind a VPN-only admin port
  - Zero-downtime deploys of stateless web apps across a few VPSes → Kamal 2
  - Rootless, systemd-native host (Fedora/RHEL) → Podman + Quadlet

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Docker Compose** | Declarative multi-container stacks on one Docker host; the `docker compose` plugin, now numbered v5.x. | Apache-2.0 (Compose, Moby engine); Docker Desktop is proprietary and paid for larger companies | self-hosted | 1–3 hosts, solo or small team, home lab and single VPS | you need automatic failover across nodes |
| **Podman + Quadlet** | Daemonless, rootless-first container engine; Quadlet turns .container/.pod files into systemd units. | Apache-2.0 | self-hosted | Long-lived services on Fedora/RHEL hosts where systemd is the supervisor | your stack and vendor images (NVIDIA, ComfyUI, vLLM) are documented for Docker only |
| **k3s (lightweight Kubernetes)** | CNCF-certified single-binary Kubernetes distribution from SUSE/Rancher. | Apache-2.0 | self-hosted | 3+ nodes, zero-downtime rollouts, or you already deploy to Kubernetes for clients | everything runs on one box |
| **Coolify / Dokploy (self-hosted PaaS)** | Heroku-style web UI over Docker: git push or image deploys, TLS, databases, backups. | Coolify Apache-2.0; Dokploy core Apache-2.0 plus a source-available license for paid features (SSO, RBAC, audit logs) since 2026-01 | self-hosted | Many small web apps on one VPS when you want a UI and PR previews | you already write compose files and deploy over WireGuard; then it adds attack surface for little gain |
| **Kamal 2** | 37signals' CLI that deploys Docker images over SSH with zero-downtime swaps via kamal-proxy. | MIT | library | Stateless web apps on 1–5 VPSes that need zero-downtime deploys | your services are GPU jobs and local tools rather than web apps |
| **Nomad / Docker Swarm / CapRover / Dokku** | Other schedulers and PaaS layers people still consider. | Nomad BUSL-1.1 (IBM/HashiCorp) since 2023; Swarm Apache-2.0; CapRover Apache-2.0; Dokku MIT | self-hosted | Swarm: you need 2–3 nodes and refuse Kubernetes; Dokku: Heroku-style single box | starting fresh in 2026; pick Compose or k3s |

## Pros and cons

- **Docker Compose** (very mature; v5.6.0 2026-10 added partial `jobs` support; v5.3 added init containers)
  - Pros: One YAML file per app, readable by humans and agents · Healthchecks, `restart: unless-stopped`, profiles, `depends_on: condition: service_healthy` · Same file runs on a laptop, an ARM board, a GPU box and a VPS · Huge ecosystem: almost every self-hosted project ships a compose.yaml
  - Cons: Single host only; no scheduling across machines · Updates restart containers (brief downtime) unless you add a proxy-level trick · Docker daemon runs as root by default
- **Podman + Quadlet** (mature; 6.0 released 2026-06/07 (6.0.2 2026-07-22): cgroups v1, iptables, CNI and slirp4netns removed)
  - Pros: Rootless by default, no root daemon · systemd manages restarts, logs (journald), timers and boot order · Auto-update via `podman auto-update` with registry labels
  - Cons: Quadlet files are more verbose than one compose.yaml · `podman compose` delegates to an external provider; edge cases differ from Docker · NVIDIA GPU via CDI works but NVIDIA's edge and desktop GPU tooling and docs assume Docker · 6.0 has breaking networking changes (nftables, Pasta only)
- **k3s (lightweight Kubernetes)** (very mature; v1.35.x line (v1.35.7+k3s1 2026-08); bundles Traefik v3 as ingress)
  - Pros: Real Kubernetes API: rolling updates, multi-node scheduling, Helm charts · Skills transfer to GKE/AKS/EKS client work · Runs on ARM boards, GPU boxes and small VMs
  - Cons: A control plane to patch, back up (etcd/SQLite) and debug · Hundreds of MB of RAM and much more YAML for the same app · ingress-nginx retirement forced migrations in 2026; bundled-chart upgrades can break ingress
- **Coolify / Dokploy (self-hosted PaaS)** (Coolify v4 stable 2026-04 after two years of beta (v4.3.x 2026-09); Dokploy v0.2x, pre-1.0)
  - Pros: Click-to-deploy from a repo with preview environments · Built-in Traefik/Caddy TLS, one-click Postgres with S3 backups · Nice UI for non-ops teammates
  - Cons: A large internet-facing admin panel with root over your hosts: Coolify disclosed 11 critical flaws (CVSS up to 10) in 2026-01, ~52k exposed instances · Another abstraction to debug when it misbehaves · Dokploy's open-core split may move features behind the paid license
- **Kamal 2** (mature, used for 37signals' own production (HEY, Basecamp); 2.x line)
  - Pros: Zero-downtime deploys and auto-TLS without Kubernetes · No server-side agent beyond Docker; config in one deploy.yml · Works across several plain VPSes
  - Cons: Ruby gem, Rails-centric docs · Needs a registry to push images to · Accessories (DBs) are second-class
- **Nomad / Docker Swarm / CapRover / Dokku** (Nomad maintained but source-available; Swarm mode in maintenance with few features; Dokku and CapRover small but alive)
  - Pros: Swarm reuses compose files across nodes · Dokku is a tiny git-push PaaS on one host · Nomad schedules non-container workloads too
  - Cons: Nomad's BUSL license and shrinking community · Swarm gets little new development · CapRover/Dokku have small maintainer teams

## Traps

- Using `:latest` tags: a `compose pull` silently upgrades Postgres or vLLM. Pin tags, ideally digests, and bump deliberately.
- Two supervisors for one container (systemd unit plus `restart: always`, or a launcher plus a timer) fight and relaunch stopped services.
- Publishing ports as `8080:8080` binds all interfaces and Docker's iptables rules bypass ufw; publish on the loopback interface only and front with the proxy.
- Recreating a container that carries hand-installed packages loses them; bake changes into a Dockerfile.
- Adopting Kubernetes for one box: you get etcd backups, ingress migrations and CRD upgrades without any of the multi-node benefits.
- Exposing a PaaS admin panel (Coolify, Portainer, Dokploy) to the internet; keep it on the VPN.

## Sources

- [docker/compose releases (index)](https://releases.sh/docker/docker-compose-releases.md), 2026-10
- [Compose file reference](https://docs.docker.com/reference/compose-file/), 2026
- [Podman 6.0 lands with breaking changes (Linuxiac)](https://linuxiac.com/podman-6-0-lands-with-breaking-changes-amd-gpus-support/), 2026-07
- [LWN: Podman 6.0.0 released](https://lwn.net/Articles/1079600/), 2026-07
- [k3s v1.35.X release notes](https://docs.k3s.io/release-notes/v1.35.X), 2026-08
- [Coolify discloses 11 critical flaws (The Hacker News)](https://thehackernews.com/2026/01/coolify-discloses-11-critical-flaws.html), 2026-01
- [Dokploy: updating our open source license](https://dokploy.com/blog/we-are-updating-dokploys-open-source-license), 2026-01
- [Kamal docs](https://kamal-deploy.org/), 2026
- [HashiCorp adopts the Business Source License](https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license), 2023-08
