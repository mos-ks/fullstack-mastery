# Desktop apps (Rust or Electron?)

Clients decision, as of 2026-11. Back to the [Clients index](../clients.md). Re-verify versions, licences and prices before committing.

*Which shell should a desktop app use: Electron, Tauri (Rust), another webview wrapper, a cross-platform toolkit or native?*

Electron bundles Chromium and Node: big (~100–250 MB installers, ~150–400 MB RAM) but pixel-identical everywhere, with the most mature windowing, auto-update and security tooling. Tauri 2 uses the OS webview with a Rust core: ~3–10 MB installers and far less RAM, but rendering differs per OS (WebView2, WKWebView, WebKitGTK) and some window tricks are weaker. Default: Electron when the UI is rich (canvas/WebGL, react-native-web, floating widgets) or must look the same everywhere; Tauri 2 for lean utilities where footprint matters.

## Recommendation

- **Default:** Electron, hardened (sandbox, contextIsolation, Fuses, signed builds) with electron-updater on a self-hosted feed
- **Runner-up:** Tauri 2
- **Switch when (most common):** Footprint matters and the UI is plain forms → Tauri 2; deep OS hooks → native; occasional dashboard → PWA
- **Why:**
  - Floating, transparent, click-through windows are first-class in Electron; in Tauri, macOS transparency needs the private-API flag, which blocks the Mac App Store. On Wayland the compositor controls stacking, so neither Electron nor Tauri can force always-on-top there
  - Rich renderers (Skia, WebGL, react-native-web exports) behave identically in Electron's single Chromium, while Tauri differs across WebKitGTK, WKWebView and WebView2
  - All TypeScript keeps a solo developer with agents in one language; Tauri adds Rust
  - Size and RAM costs are real but rarely decisive for a personal or B2B desktop app on modern machines
- **Choose otherwise when:**
  - Footprint matters (many low-spec users, download size, battery) and the UI is ordinary forms/lists → Tauri 2
  - You also want a lean mobile shell from the same web UI and Rust core → Tauri 2
  - Go team → Wails (v2 for single-window apps)
  - Deep OS hooks (logon tiles, drivers, shell extensions) → native (.NET/WinUI, Swift)
  - Windows/macOS-only app sharing components with an RN mobile app → React Native Windows/macOS
  - Just a dashboard someone opens occasionally → PWA

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Electron** | Chromium + Node.js runtime packaged with your web app; main process in Node, renderer in Chromium. | MIT | library | Rich UIs, consistent rendering, complex windows (floating companions, overlays) | Download size and idle RAM are product requirements |
| **Tauri 2** | Rust core plus the OS webview (WebView2 / WKWebView / WebKitGTK); also targets Android and iOS. | MIT OR Apache-2.0 | library | Lean utilities, tray apps and tools where size and RAM matter | You depend on Chromium-only behaviour or advanced floating/overlay windows on Linux |
| **Wails (Go)** | Go backend plus OS webview; the Go counterpart to Tauri. | MIT | library | Go shops building small desktop tools | You need multiple windows today |
| **Electrobun** | Bun + Zig desktop framework using the system webview (optional bundled CEF), TypeScript end to end. | MIT | library | Experiments and small TypeScript tools | You need a proven production stack |
| **Flutter desktop** | Flutter's own renderer on Windows, macOS and Linux. | BSD-3-Clause | library | Teams already on Flutter mobile | Your UI is React |
| **React Native Windows / macOS** | Microsoft's React Native renderers for Windows (WinAppSDK) and macOS (AppKit). | MIT | library | Windows/macOS-only apps that share code with an RN mobile app | You need Linux or depend on Expo modules |
| **Neutralinojs** | Very light webview wrapper with a small native API over a local server. | MIT | library | Tiny internal tools | Anything shipped to customers |
| **Native (WinUI/.NET, SwiftUI, GTK/Qt) or a PWA** | Platform toolkits for deep OS integration, or an installable web app for the lightest case. | varies (Qt is LGPL/commercial) | library | Native: OS plug-ins; PWA: simple tools that live in a browser tab | Native: you want one codebase; PWA: you need windows or system access |

## Pros and cons

- **Electron** (very mature (VS Code, Slack, Discord, Obsidian); new major every 8 weeks, latest 3 supported; 45.x current 2026-11)
  - Pros: Same Chromium on Windows, macOS and Linux: WebGL, WASM (e.g. Skia CanvasKit), codecs and CSS behave identically · Most capable window API: transparent, frameless, alwaysOnTop levels (on Windows, macOS and X11; Wayland compositors decide stacking themselves), setIgnoreMouseEvents with forwarding for click-through widgets, visible on all workspaces · Self-hostable auto-update (electron-updater with a generic HTTPS feed; differential updates on Windows) · All TypeScript; reuses web or react-native-web builds directly; agents know it very well
  - Cons: Large installers and RAM use; every app ships its own Chromium · You must keep up with Chromium security releases (8-week majors, only 3 supported) · Security depends on config: contextIsolation, sandbox, no nodeIntegration, narrow preload, Electron Fuses, ASAR integrity
- **Tauri 2** (mature; 2.0 stable 2024-10, 2.11.x 2026 (2.11.1 fixed CVE-2026-42184 remote-URL-treated-as-local on Windows/Android))
  - Pros: Tiny installers (~3–10 MB) and low memory (roughly 2–3× less than Electron in multi-window tests) · Capability/permission system: the frontend can only call commands you allow (deny by default) · Signed updater plugin with a static JSON feed you can host yourself · Rust backend for heavy local work; can run a Python sidecar binary
  - Cons: Three different rendering engines: CSS, WebGL/WASM, media codecs and fonts differ, Linux WebKitGTK is the weakest · Window tricks are weaker: macOS transparency needs the private-API flag (blocks the Mac App Store) and click-through needs platform code. (Always-on-top on Wayland is not a Tauri gap: the compositor controls stacking, so no framework can force it there.) · Native logic in Rust (or IPC to a sidecar), a second language for a TypeScript/Python developer · Smaller plugin ecosystem than Electron/Node
- **Wails (Go)** (v2 stable; v3 (multi-window, tray) still pre-release in 2026)
  - Pros: Small binaries; Go is simpler than Rust · Good for Go teams
  - Cons: Same per-OS webview differences as Tauri · v3 not stable after a long alpha/beta; v2 lacks multi-window
- **Electrobun** (young; v1 2026-02, 1.x releases since)
  - Pros: TypeScript-only like Electron, small bundles like Tauri · Built-in installers and differential updates
  - Cons: Very new, small community · Same webview inconsistency unless you bundle CEF
- **Flutter desktop** (stable on all three desktops)
  - Pros: Consistent rendering without a browser engine · Shares code with a Flutter mobile app
  - Cons: Dart; no reuse of React web code · Desktop plugin ecosystem thinner than mobile
- **React Native Windows / macOS** (maintained by Microsoft, used in Office surfaces; lags core RN versions; no Linux)
  - Pros: Native controls and low memory · Shares RN components with a mobile app
  - Cons: No Linux · Fewer third-party RN libraries support it; Expo modules mostly don't
- **Neutralinojs** (maintained, small community)
  - Pros: Smallest footprint; no Rust or Go needed
  - Cons: Limited native API and security model · Few production users
- **Native (WinUI/.NET, SwiftUI, GTK/Qt) or a PWA** (very mature)
  - Pros: Native: best integration (credential providers, shell extensions, services) · PWA: zero install size, instant updates
  - Cons: Native: one codebase per OS · PWA: no tray, global shortcuts, always-on-top or local file daemons

## Traps

- Comparing hello-world sizes: real Tauri apps grow with sidecars and assets, real Electron apps are 100–250 MB; decide on rendering and window needs first
- Electron with nodeIntegration on, contextIsolation off or a preload that exposes ipcRenderer wholesale: any XSS becomes code execution
- Loading remote URLs in a privileged window; keep remote content in a sandboxed view with no preload
- Shipping unsigned Windows builds: SmartScreen warnings scare users; code-sign (EV or a cloud signing service) and notarize on macOS
- Self-hosted update feeds without signature checks; electron-updater verifies the publisher signature on Windows only when builds are signed, Tauri's updater requires its own key pair
- Falling behind Electron majors: only the latest three get Chromium security fixes
- Assuming Tauri renders like Chrome: test on WebKitGTK (Linux) and WKWebView (macOS), especially WebGL, WASM, fonts and media
- Transparent click-through windows on Linux/Wayland: compositor support varies for every framework; test on the target desktop

## Sources

- [Electron releases](https://releases.electronjs.org/), 2026-11
- [Electron security checklist](https://www.electronjs.org/docs/latest/tutorial/security), 2026
- [Electron BrowserWindow (transparent, setIgnoreMouseEvents)](https://www.electronjs.org/docs/latest/api/browser-window), 2026
- [Tauri release list](https://tauri.app/release/tauri/all-versions/), 2026-07
- [Tauri 2.0 stable release](https://v2.tauri.app/blog/tauri-20/), 2024-10
- [tao window docs (always-on-top unsupported on Wayland)](https://docs.rs/tao/0.34.8/src/tao/window.rs.html), 2026
- [Wails releases](https://github.com/wailsapp/wails/releases), 2026
- [Electrobun v1](https://blackboard.sh/blog/electrobun-v1/), 2026-02
- [Flutter desktop support](https://docs.flutter.dev/platform-integration/desktop), 2026
- [React Native for Windows + macOS](https://microsoft.github.io/react-native-windows/), 2026
- [Neutralinojs](https://neutralino.js.org/), 2026
- [Windows credential providers](https://learn.microsoft.com/en-us/windows/win32/secauthn/credential-providers-in-windows), 2026
