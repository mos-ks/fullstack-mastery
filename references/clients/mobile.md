# Mobile apps

Clients decision, as of 2026-11. Back to the [Clients index](../clients.md). Re-verify versions, licences and prices before committing.

*Which technology should a phone app use, and how do builds, over-the-air updates and direct APK distribution work without Play or cloud builds?*

For a TypeScript developer who already has React web apps, React Native with Expo is the default: one codebase, local release builds, and a self-hostable OTA protocol (expo-updates). Distribution is the harder part in 2026: Google's Android developer verification starts in four countries (2026-09) and goes global in 2027, so directly distributed APKs will need a registered developer identity, package name and signing key even outside Play. iOS without the App Store stays a PWA with Web Push.

## Recommendation

- **Default:** React Native + Expo (current SDK), local release builds, expo-updates against your own server with code signing
- **Runner-up:** Flutter (if UI fidelity across platforms beats code sharing); for single-purpose Android utilities, native Kotlin + Compose
- **Switch when (most common):** Android tool that is mostly OS integration → Kotlin; existing web app on phones this week → Capacitor; iPhone without App Store → PWA
- **Why:**
  - Expo's open updates protocol plus manifest code signing gives self-hosted OTA without EAS or any vendor cloud
  - Local release builds (`expo prebuild` + Gradle) need no cloud build service
  - One React/TypeScript stack across web, mobile and the Electron shell keeps a solo developer with agents fast
  - Flutter and KMP would split the codebase by language and lose self-hosted OTA
- **Choose otherwise when:**
  - Android-only tool that is mostly OS integration (notification access, gateway, camera control) → native Kotlin + Compose
  - You already have a working web app and need it on phones this week → Capacitor
  - Users are on iPhone and you won't use the App Store → PWA with Web Push
  - Pixel-identical branded UI on all platforms with a Dart team → Flutter (+ Shorebird for OTA)
  - Kotlin team adding iOS to an Android app → Kotlin/Compose Multiplatform

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **React Native + Expo** | React components rendered to native views; Expo adds the SDK, config plugins, Expo Router and expo-updates. | MIT | library | Cross-platform apps built by a TypeScript/React developer, with OTA | The app is mostly heavy native integrations on one platform |
| **Flutter** | Google's Dart UI toolkit that draws every pixel with its own engine (Impeller) on Android, iOS, desktop and web. | BSD-3-Clause | library | Design-heavy apps that must look identical everywhere, by Dart teams | You want to share code with React web apps |
| **Native Kotlin (Jetpack Compose) / Swift (SwiftUI)** | Platform SDKs and official UI toolkits, one codebase per platform. | Apache-2.0 (Android/Compose), proprietary toolchain (Apple) | library | Single-platform utilities and apps that live on OS integrations | You need iOS, Android and web from one team |
| **Kotlin Multiplatform + Compose Multiplatform** | Shared Kotlin logic (KMP) and optionally shared Compose UI on Android, iOS and desktop. | Apache-2.0 | library | Kotlin/Android-first teams adding iOS | Your web and backend contracts are TypeScript and you want OTA |
| **Capacitor (Ionic)** | Wraps your existing web app in a native WebView shell with a plugin bridge to native APIs. | MIT | library | Turning an existing web app into an installable Android/iOS app quickly | Native feel and smooth gestures are core to the product |
| **PWA (installable web app)** | A web app with a manifest and service worker, installed to the home screen; Web Push on iOS 16.4+ home-screen apps. | web standards | both | iOS users without the App Store; simple companion apps | You need deep OS integration or reliable background work |

## Pros and cons

- **React Native + Expo** (very mature; Expo SDK 58 (React Native 0.88, 2026-10), New Architecture only since SDK 55, Hermes V1 default since SDK 56)
  - Pros: Same language, React model and many packages as your web apps; Zod contracts and API clients shared in a monorepo · Release builds run fully locally (`expo prebuild` + Gradle, or `eas build --local`); EAS cloud is optional · expo-updates speaks an open protocol, so OTA works against your own server, with end-to-end code signing of update manifests · react-native-web gives a web export of the same screens (usable inside an Electron desktop shell too)
  - Cons: Yearly upgrade treadmill (3 SDKs a year); native modules occasionally lag · OTA lanes are tied to runtimeVersion: a JS fix never reaches an older APK lane · Some UI polish (lists, gestures, animation) needs Reanimated/Gesture Handler expertise · iOS builds still need a Mac and an Apple developer account
- **Flutter** (very mature; 3.41 stable 2026-02 with quarterly releases)
  - Pros: Pixel-identical UI on all platforms; excellent animation performance · Strong tooling and a single, coherent widget set · Shorebird adds OTA code push for Dart code
  - Cons: Dart: no code sharing with your React web apps or TypeScript backend contracts · Shorebird is a hosted service (paid tiers); self-hosting OTA is not its normal path · Custom-drawn widgets can feel non-native; web output is heavy
- **Native Kotlin (Jetpack Compose) / Swift (SwiftUI)** (very mature)
  - Pros: Full access to every OS feature (notification listeners, foreground services, widgets, Health Connect) with no bridge · Best performance and smallest APKs; first to support new OS releases
  - Cons: Two codebases for two platforms; no OTA for code (store or APK updates only) · No sharing with web UI
- **Kotlin Multiplatform + Compose Multiplatform** (mature; Compose for iOS stable since 1.8.0 (2025-05), 1.11.x line in 2026, web still beta)
  - Pros: Native-feeling Android with shared iOS UI; easy to drop to platform code · Good for Kotlin teams and gradual adoption inside existing native apps
  - Cons: No OTA code updates · Smaller library ecosystem than RN or Flutter; iOS build times and tooling still rougher · No sharing with a TypeScript web stack
- **Capacitor (Ionic)** (mature; Capacitor 8 (2025-12), 8.x through 2026, v9 announced)
  - Pros: Reuses the React + Vite web app almost unchanged · Ready-made plugins for files, share, clipboard, notifications, filesystem, biometrics · Web assets can be updated OTA (self-hosted live updates are possible)
  - Cons: WebView UI: scrolling, gestures and keyboard feel less native · Performance ceiling for long lists and heavy animation
- **PWA (installable web app)** (mature on Android/Chromium; iOS supports install and Web Push but with fewer APIs)
  - Pros: No store, no APK, no signing; updates are instant · The only store-free route to iPhones; Web Push works without Firebase on your own VAPID keys · Same code as the web app; offline with a service worker and IndexedDB/OPFS
  - Cons: No background services, notification listener, health data or BLE on iOS · iOS evicts storage of unused web apps and limits background sync · Needs HTTPS (secure context) even on a private network

## Traps

- Android developer verification: from 2027 globally (2026-09 in Brazil, Indonesia, Singapore, Thailand), certified Android devices block APKs whose package name and signing key are not registered to a verified developer, even outside Play; register early (a free hobbyist tier caps installs at about 20 devices), otherwise users need the 'unverified developers' advanced flow with a 24-hour wait or ADB
- Losing or rotating the APK signing key: Android refuses the update and every user must uninstall; back up the keystore offline
- OTA lanes: expo-updates only accepts bundles whose runtimeVersion matches the installed APK, so fixes never reach old lanes; when the updater itself is broken, only a new APK helps
- Unsigned OTA manifests: anyone who can reach or spoof the update URL can push code; enable expo-updates code signing and keep the private key out of the repo
- `expo prebuild --clean` resetting versionCode or native edits; keep the build script as the only entry point
- Self-updater APK downloads need REQUEST_INSTALL_PACKAGES, a verified checksum or signature, and HTTPS; never install from an unauthenticated URL
- Staying on an old Expo SDK until upgrades stack up; Expo supports only recent SDKs and native modules drop old ones
- Mixing JS-only OTA with native changes: a new native module needs a new APK and runtimeVersion
- Reaching for .NET MAUI, Xamarin (end of support 2024) or Cordova for new apps

## Sources

- [How to upgrade to Expo SDK 58](https://expo.dev/blog/how-to-upgrade-to-sdk-58), 2026-10
- [Expo SDK 56 changelog (Hermes V1 default, Expo UI stable)](https://expo.dev/changelog/sdk-56), 2026-05
- [Expo: custom updates server](https://docs.expo.dev/distribution/custom-updates-server/), 2026
- [Expo: code signing for updates](https://docs.expo.dev/eas-update/code-signing/), 2026
- [Flutter 3.41 stable announcement](https://groups.google.com/g/flutter-announce/c/UUY4W0tHtuM), 2026-02
- [Shorebird docs](https://docs.shorebird.dev/overview), 2026
- [Jetpack Compose](https://developer.android.com/compose), 2026
- [Compose Multiplatform 1.8.0: iOS stable](https://blog.jetbrains.com/kotlin/2025/05/compose-multiplatform-1-8-0-released-compose-multiplatform-for-ios-is-stable-and-production-ready/), 2025-05
- [Capacitor releases](https://github.com/ionic-team/capacitor/releases), 2026-05
- [WebKit: Web Push for web apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/), 2023-02
