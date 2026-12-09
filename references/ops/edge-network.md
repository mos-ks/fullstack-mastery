# Edge: reverse proxy, TLS, tunnels and private access

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*How do requests reach your services safely: which reverse proxy terminates TLS, and how do you expose (or not expose) home services?*

Use one reverse proxy per host as the only listener (Caddy by default: automatic TLS, short config), bind every service to loopback (localhost), and keep admin and personal services on a private network (WireGuard or a WireGuard mesh). For things that must be public from home, prefer a tunnel that terminates TLS on your own hardware (an EU VPS relay or Pangolin) over Cloudflare Tunnel when personal data flows through.

## Recommendation

- **Default:** Caddy as the only listener per host + services bound to loopback (localhost); private access over a WireGuard mesh (Tailscale or NetBird); public exposure from home only through a tunnel
- **Runner-up:** Traefik when routes should come from container labels; NetBird self-hosted if you need to onboard other people's devices
- **Switch when (most common):** Public site without personal data → Cloudflare Tunnel; many changing containers → Traefik; other people's devices → NetBird
- **Why:**
  - Caddy's automatic TLS and short config fit hand-written routes on one to a few hosts; agents edit it reliably.
  - WireGuard-only for admin and personal services keeps the internet attack surface near zero, but a private network is not authentication: every service still checks identity
  - Cloudflare Tunnel decrypts traffic at Cloudflare; a VPS relay keeps the GDPR processor list EU-only
  - A mesh (Tailscale/NetBird) only pays when other people's devices join; for your own devices plain WireGuard is enough.
- **Choose otherwise when:**
  - Public marketing site or demo with no personal data → Cloudflare Tunnel or Pages is fine
  - Many containers that change often on one host or k3s → Traefik with Docker labels
  - Teammates or family need access to home services → NetBird self-hosted or Headscale (EU) / Tailscale (SaaS)
  - Heavy TCP load balancing or many backends → HAProxy

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Caddy** | Go web server and reverse proxy with automatic HTTPS (ACME), HTTP/3, short Caddyfile config. | Apache-2.0 | self-hosted | One to a few hosts with hand-written routes; home lab and VPS | routes must appear automatically from container labels across many services |
| **Traefik** | Cloud-native proxy that configures routes from Docker labels or Kubernetes resources. | MIT | self-hosted | Many containers on Compose or Kubernetes with frequent changes | a handful of static routes; Caddy is simpler |
| **nginx / OpenResty / HAProxy** | Classic high-performance proxies; HAProxy for L4/L7 load balancing. | nginx BSD-2-Clause (F5); OpenResty BSD; HAProxy GPL-2.0 | self-hosted | Serving static files in a container, high-traffic L4 load balancing | you want TLS and routing done in ten lines |
| **Plain WireGuard** | Kernel VPN; you manage keys, peers, routes and DDNS yourself. | GPL-2.0 (kernel), MIT/various (tools) | self-hosted | A few personal devices reaching a few servers | you need to onboard other people or many devices |
| **Tailscale (+ Funnel) / Headscale / NetBird** | WireGuard mesh with NAT traversal, SSO and ACLs; Headscale is a self-hosted Tailscale control server; NetBird is a fully open alternative. | Tailscale clients BSD-3, control plane proprietary SaaS; Headscale BSD-3; NetBird BSD-3 (clients) + AGPL-3.0 (management, signal, relay) | both | Private access for you plus a few teammates or family devices | plain WireGuard already covers your two or three devices |
| **Cloudflare Tunnel (cloudflared)** | Outbound connector that publishes local HTTP services on Cloudflare's edge, optionally behind Cloudflare Access. | cloudflared Apache-2.0; service proprietary (free tier) | hosted | Public demos and marketing sites without sensitive data | personal messages, voice or health data pass through and you want the processor list short |
| **Pangolin / VPS relay (frp, rathole, WireGuard + Caddy)** | Self-hosted tunnel: a small EU VPS terminates the public side and forwards over WireGuard to home; Pangolin adds a dashboard, identity and access rules. | Pangolin Community Edition AGPL-3.0 (Enterprise Edition commercial, free under $100k revenue); frp Apache-2.0; rathole Apache-2.0 | self-hosted | Publishing home services to other people with EU-only data paths | only you need access; stay on WireGuard |

## Pros and cons

- **Caddy** (very mature; 2.11 line (first tag v2.11.1) adds automatic ECH key rotation)
  - Pros: Automatic certificates including DNS-01 wildcards via plugins · Caddyfile is a few lines per site; easy for agents to edit · Sane TLS defaults, streaming-friendly (set timeouts for SSE/LLM) · Admin API can be turned off
  - Cons: DNS-provider and rate-limit modules need a custom build (xcaddy) · Less dynamic service discovery than Traefik · Fewer L4/TCP features than HAProxy
- **Traefik** (very mature; v3.6 LTS-like line with frequent security patches (3.6.14 2026-04), 3.7 in RC; the default ingress in k3s)
  - Pros: Routes appear from container labels, no central config edits · Built-in ACME, middlewares (rate limit, headers, forward-auth) · Natural successor for retired Kubernetes ingress-nginx
  - Cons: Label syntax is verbose and error-prone · Steady stream of CVEs to patch (several in 2026) · Harder to read than a Caddyfile
- **nginx / OpenResty / HAProxy** (very mature; note Kubernetes ingress-nginx (the controller, not nginx) was retired by SIG Network in 2026)
  - Pros: Fastest and most documented; every edge case has an answer · HAProxy: best TCP/L4, health checks, stick tables for rate limiting
  - Cons: No automatic TLS without certbot or acme.sh glue · Config is easy to get subtly wrong (buffering breaks streaming)
- **Plain WireGuard** (very mature, in the Linux kernel since 5.6)
  - Pros: No third party at all, minimal attack surface · Fast, works on phones · Already in place for your machines
  - Cons: Manual key and peer management; doesn't scale to many users · Needs one reachable endpoint: fails behind CGNAT without a relay · No ACLs or SSO beyond IP rules
- **Tailscale (+ Funnel) / Headscale / NetBird** (Tailscale very mature; Headscale 0.28.0 2026-02 (step-by-step upgrades required); NetBird ~0.8x, frequent releases, EU (Berlin) company)
  - Pros: Works through CGNAT with no open ports · SSO login, per-device ACLs, MagicDNS · Funnel exposes a service publicly with TLS terminated on your node · NetBird and Headscale can be fully self-hosted in the EU
  - Cons: Tailscale coordination server is US SaaS (metadata only) · Funnel: limited ports and bandwidth, a ts.net hostname · Headscale is single-tailnet and lags Tailscale features
- **Cloudflare Tunnel (cloudflared)** (very mature)
  - Pros: No open ports, works behind CGNAT, free · DDoS protection, WAF and Access (SSO) in front
  - Cons: Cloudflare terminates TLS and sees plaintext traffic: a US processor for all personal data in transit · Free plan limits (100 MB request bodies, ToS on heavy media) · QUIC transport stalled on large responses in your setup; `--protocol http2` fixed it
- **Pangolin / VPS relay (frp, rathole, WireGuard + Caddy)** (Pangolin young but active (v1.1x); frp very mature; rathole quiet)
  - Pros: Works behind CGNAT; you own every hop · TLS can terminate on the VPS you control or pass through to home · Pangolin gives SSO-gated access without a US SaaS
  - Cons: You run and patch a public VPS · Pangolin's open-core split and young codebase · No DDoS shield beyond the VPS provider's

## Traps

- "Behind WireGuard" is not authentication: every service still needs its own auth.
- Docker-published ports bypass host firewalls (ufw); bind to loopback (localhost) and let only the proxy listen.
- Proxy buffering and default timeouts break SSE/LLM streaming; disable buffering and raise read/write timeouts on those routes.
- Cloudflare Tunnel over QUIC can stall on large responses; `cloudflared --protocol http2` fixed it in your setup.
- Wildcard DNS pointing at a home IP leaks your home address and invites scans; prefer per-service names on a VPN or relay.
- Using Tailscale Funnel or Cloudflare quick tunnels as permanent production entry points; they are for demos.
- Keeping Kubernetes ingress-nginx after its 2026 retirement: no more security fixes; move to Traefik or Gateway API.

## Sources

- [Caddy v2.11.1 release (mirror)](https://sourceforge.net/projects/caddy.mirror/files/v2.11.1), 2026
- [Caddy docs: automatic HTTPS](https://caddyserver.com/docs/automatic-https), 2026
- [Traefik security update 2.11.43 / 3.6.14 / 3.7.0-rc.2](https://community.traefik.io/t/new-security-update-for-traefik-2-11-2-11-43-3-6-3-6-14-and-3-7-3-7-0-rc-2/29834), 2026-04
- [Ingress NGINX retirement (Kubernetes blog)](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/), 2025-11
- [WireGuard](https://www.wireguard.com/), 2026
- [Headscale v0.28.0 release](https://newreleases.io/project/github/juanfont/headscale/release/v0.28.0), 2026-02
- [NetBird newsletter July 2026](https://netbird.io/knowledge-hub/2026-july-newsletter), 2026-07
- [Cloudflare Tunnel docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/), 2026
- [fosrl/pangolin (GitHub)](https://github.com/fosrl/pangolin), 2026
