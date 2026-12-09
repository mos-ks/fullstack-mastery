# Clients: web, UI components, mobile, desktop, devices, client state

As of 2026-11. One file per decision; open only the ones the task needs. Each file holds the question, summary, recommendation with when to switch, every option (licence, hosting, pros and cons, best for, avoid if), traps and sources.

- [Web app framework](clients/web-frontend.md): React 19 + Vite SPA + TanStack Router/Query
- [Components & styling](clients/ui-components.md): Tailwind 4 + shadcn/ui on Base UI; RN: own primitives + tokens
- [Mobile apps](clients/mobile.md): React Native + Expo, local builds, self-hosted signed OTA
- [Desktop apps (Rust or Electron?)](clients/desktop.md): Electron, hardened, electron-updater on your own feed
- [Device firmware](clients/devices.md): ESP-IDF, A/B OTA with rollback, signed images, per-device keys
- [Client data & state](clients/client-state.md): TanStack Query + Zustand + generated API client
