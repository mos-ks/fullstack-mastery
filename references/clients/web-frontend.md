# Web app framework

Clients decision, as of 2026-11. Back to the [Clients index](../clients.md). Re-verify versions, licences and prices before committing.

*Which framework should a web app's frontend use, and should it be a static SPA or server-rendered?*

The real choice is the rendering model first (static SPA, server-rendered app, content site, or HTML-over-the-wire) and the framework second. For logged-in, offline-first apps on a separate Python API, the default is a React + Vite + TypeScript SPA built to static files and served by the same reverse proxy as the API; reach for a full-stack framework (TanStack Start, React Router 8, Next.js) only when you need SEO, server rendering or a JS backend.

## Recommendation

- **Default:** React + Vite SPA: React 19 + Vite 8 + TypeScript + TanStack Router/Query, built to static files and served next to the API
- **Runner-up:** TanStack Start (SPA mode first, SSR when needed); React Router 8 framework mode is equally fine
- **Switch when (most common):** SEO product with a TS backend → Next.js; marketing or docs → Astro; small Python admin → htmx
- **Why:**
  - Static output needs no Node server, which keeps the self-hosted attack surface and ops load small
  - A service worker plus a local store makes an SPA work fully offline; server-rendered models cannot
  - With a Python backend, Next.js or SvelteKit server features duplicate the API
  - Vite 8 with Rolldown removed the build-speed argument for switching tools
- **Choose otherwise when:**
  - A public, SEO-driven product with a TypeScript backend → Next.js (or TanStack Start with SSR)
  - Marketing site, docs or blog → Astro, with a React island for interactive parts
  - A small admin or internal page on a Python service → server HTML + htmx
  - Web-only product where bundle size dominates and nothing is shared with mobile → SvelteKit
  - The team already writes Vue → Nuxt

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **React + Vite SPA** | Client-rendered React app bundled by Vite into static files; routing via TanStack Router or React Router (declarative/data mode). | MIT (React, Vite) | library | Logged-in dashboards, tools and offline-first apps that talk to a separate API | Most traffic is anonymous and arrives from search engines or link previews |
| **Next.js** | Vercel's full-stack React framework: App Router, React Server Components, server actions, SSR/SSG/ISR. | MIT | both | Public, SEO-relevant products with a TypeScript backend, or teams already on Vercel | The backend is FastAPI and every page is behind a login |
| **React Router 8 (framework mode, ex-Remix)** | React Router with Vite plugin for loaders, actions, SSR or pre-rendering; the continuation of Remix v2. | MIT | both | React apps that want progressive SSR with web-standard forms | You want maximal type safety in routes and search params (pick TanStack) |
| **TanStack Start (with TanStack Router)** | Full-stack React framework built on TanStack Router and Vite: type-safe routes, server functions, SSR, SPA mode. | MIT | both | New React apps that may need SSR later and value type safety | You need the most battle-tested option today |
| **SvelteKit** | Svelte 5's full-stack framework: file routing, SSR/SSG/SPA via adapters, remote functions. | MIT | both | Web-only products where bundle size and simplicity matter more than ecosystem | You share UI code or skills with a React Native app |
| **Vue 3 + Nuxt 4** | Vue's full-stack framework on the Nitro server engine; SSR, SSG and SPA modes. | MIT | both | Teams that already write Vue | Your mobile and desktop clients are React |
| **Astro** | Content-first site framework: ships zero JS by default, islands of React/Svelte/Vue where needed. | MIT | both | Product sites, landing pages, docs | The site is mostly a logged-in app |
| **Server-rendered HTML + htmx (or Alpine.js)** | The backend (FastAPI + Jinja, Django) renders HTML; htmx swaps fragments; Alpine adds small client state. | 0BSD (htmx), MIT (Alpine.js) | library | Internal admin panels and small tools on a Python backend | The app must work offline or is highly interactive |
| **SolidStart** | Solid's full-stack framework: fine-grained reactivity without a virtual DOM. | MIT | both | Performance-critical web UIs by teams comfortable with a niche stack | You want the safest long-term bet or to share code with React Native |

## Pros and cons

- **React + Vite SPA** (very mature; Vite 8 stable 2026-03 with the Rust Rolldown bundler (Rolldown 1.0 2026-05); React 19.x with React Compiler)
  - Pros: Output is plain static files: any proxy, FastAPI StaticFiles, Caddy or nginx serves it; no Node server to run or patch · Clean split from a Python/FastAPI backend; one typed API client is the only contract · Best fit for offline-first: a service worker caches the app shell and the whole UI works with no server · Same React skills and many packages carry over to Expo/React Native and Electron/Tauri shells · Largest ecosystem and the stack AI coding agents know best; fast dev server and builds with Vite 8
  - Cons: No SEO or first-paint HTML for public pages without extra work · Larger initial JS than server-rendered pages; needs code splitting on big apps · You assemble routing, data fetching and forms yourself (TanStack Router + Query covers most of it)
- **Next.js** (very mature; 16.x line (16.0 2025-10 with Turbopack default, 16.4 2026-10); scheduled security releases)
  - Pros: Most complete React SSR/RSC framework; huge ecosystem and hiring pool · Server actions and route handlers let a TypeScript app be its own backend · Strong SEO, image and font handling for public sites
  - Cons: Needs a running Node server for most features; self-hosting works (standalone output) but several features are tuned for Vercel · Caching and server/client boundaries are the most complex in the field; frequent conceptual churn across majors · Server-side attack surface: had critical middleware-bypass and RSC vulnerabilities in 2025, hence the scheduled security releases · Little benefit when the real backend is Python and the app is behind sign-in
- **React Router 8 (framework mode, ex-Remix)** (mature; v8.0 2026-06 (react-router-dom package removed, v6 and Remix v2 end of life), 8.x point releases since)
  - Pros: One library spans SPA mode, pre-rendering and full SSR, so you can start as a static SPA and add SSR later · Web-standard loaders/actions and forms; simpler mental model than Next.js RSC · Runs on any Node/Bun/Deno or edge host
  - Cons: Brand churn (Remix v2 → React Router 7 → 8; 'Remix 3' is a separate non-React project) · Type-safe routing is weaker than TanStack Router · SSR mode still means a JS server to run
- **TanStack Start (with TanStack Router)** (new; 1.0 stable 2026-10-13 (RC since 2025-09); fixed a reflected XSS CVE right after 1.0)
  - Pros: Best end-to-end type safety for routes, params and search state · SPA mode builds static files, so it can replace a plain Vite SPA and add SSR later without a rewrite · Native integration with TanStack Query, which most React apps already use
  - Cons: Weeks past 1.0; smaller ecosystem and fewer production war stories · Server functions add a JS backend you may not want next to FastAPI
- **SvelteKit** (mature; Svelte 5 runes since 2024-10, SvelteKit 2.5x in 2026 with remote functions moving out of experimental)
  - Pros: Small bundles and fast runtime; less boilerplate than React · adapter-static gives a clean SPA/static build; adapter-node for SSR · Very high developer satisfaction
  - Cons: Smaller ecosystem of components and libraries than React · No React Native path, so less code shared with mobile · Remote functions still settling across 2.x minors
- **Vue 3 + Nuxt 4** (mature; Nuxt 4.x (4.3 2026-01), Nuxt 3 end of life 2026-07-31, Nuxt 5 with Nitro 3 announced; NuxtLabs acquired by Vercel 2025-07)
  - Pros: Gentle learning curve, good conventions, strong in Europe and Asia · Nitro runs on many hosts; static generation is first-class
  - Cons: A second component model if the rest of your stack is React · Nuxt 4 → 5 migration ahead; smaller AI-agent training corpus than React
- **Astro** (mature; Astro 6 2026-03; team acquired by Cloudflare 2026-01, stays MIT and multi-host)
  - Pros: Best for marketing sites, docs and blogs: static HTML, excellent Lighthouse scores · Can embed a React island (e.g. a three.js scene) without making the whole site an SPA · Content collections and a built-in CSP API
  - Cons: Not meant for app-like, highly interactive UIs · Cloudflare ownership may tilt features toward Workers over time
- **Server-rendered HTML + htmx (or Alpine.js)** (mature; htmx 4.0 2026-08 (fetch-based, streaming; htmx 2 supported indefinitely))
  - Pros: No JS build step and no separate frontend project; one Python codebase · Tiny payload (~14 KB); very fast to build internal tools and admin pages
  - Cons: Poor fit for offline-first: every interaction needs the server · Rich interactions (drag-and-drop graphs, 3D, complex forms) get awkward fast · No code sharing with mobile apps
- **SolidStart** (1.x maintained; Solid 2.0 and SolidStart 2.0 still pre-release in 2026)
  - Pros: Top runtime performance with React-like JSX · Small bundles
  - Cons: Small ecosystem · Major version transition in progress

## Traps

- Choosing Next.js by default for a login-only app on a Python API, then running and patching a Node server that adds nothing
- Self-hosting Next.js without applying its security releases (2025 middleware-bypass and RSC CVEs were critical)
- Treating `vite build` as a typecheck: it strips types; run `tsc -b` or the build script
- Exact-origin CORS lists in dev break when Vite moves to the next free port
- Confusing 'Remix 3' (new, non-React) with Remix v2/React Router; React Router 8 is the migration target
- SPA deep links returning 404: the static server needs a fallback to index.html
- Shipping a service worker without a versioned update flow, so users stay on a stale build forever

## Sources

- [Announcing Vite 8](https://vite.dev/blog/announcing-vite8), 2026-03
- [Announcing Rolldown 1.0](https://voidzero.dev/posts/announcing-rolldown-1-0), 2026-05
- [Next.js blog (16.x releases, security release schedule)](https://nextjs.org/blog), 2026-10
- [React Router 8.0.0 changelog](https://reactrouter.com/8.0.0/changelog), 2026-06
- [Announcing TanStack Start v1](https://tanstack.com/blog/announcing-tanstack-start-v1), 2026-10
- [SvelteKit docs](https://svelte.dev/docs/kit/introduction), 2026-11
- [Nuxt releases (v3 end of life, v5 prep)](https://github.com/nuxt/nuxt/releases), 2026-01
- [Cloudflare acquires Astro (press release)](https://www.cloudflare.com/press/press-releases/2026/cloudflare-acquires-astro-to-accelerate-the-future-of-high-performance-web-development/), 2026-01
- [Astro 6](https://astro.build/blog/astro-6/), 2026-03
- [htmx 4.0.0 is released](https://four.htmx.org/announcements/2026-08-28-htmx-4.0.0-is-released), 2026-08
- [SolidStart roadmap discussion](https://github.com/solidjs/solid-start/discussions/1960), 2026
