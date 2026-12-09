# Components & styling

Clients decision, as of 2026-11. Back to the [Clients index](../clients.md). Re-verify versions, licences and prices before committing.

*How should an app get its components and styling: a full kit, headless primitives with your own styles, or fully bespoke, and what about React Native?*

Split the problem into three layers: design tokens (colours, spacing, type, radius as variables), behaviour (accessible dialogs, menus, comboboxes, focus handling) and looks. On the web the 2026 default is Tailwind CSS 4 for looks plus shadcn/ui copied into the repo on Base UI or Radix for behaviour, all driven by one token file. On React Native, bespoke primitives on a shared token package is a sound choice; Unistyles 3 or Uniwind are the libraries worth adding, Tamagui is not.

## Recommendation

- **Default:** Tailwind CSS 4 + shadcn/ui (on Base UI) for the web; bespoke primitives on a token package for React Native
- **Runner-up:** Tailwind 4 + React Aria Components (web); Unistyles 3 under your RN primitives (mobile)
- **Switch when (most common):** Data-grid admin → MUI X or Mantine; strict a11y or i18n dates → React Aria; Tailwind classes on mobile → Uniwind
- **Why:**
  - Tailwind 4 plus hand-rolled components is common; adding Base UI via shadcn only for dialogs, menus, selects and comboboxes fixes accessibility without changing the look
  - Base UI is stable since 2026-02 with a funded team, while Radix's pace slowed
  - Universal kits such as Tamagui have shown long RC churn, few maintainers and compilers that fight upgrades; bespoke primitives plus tokens carry no such risk
  - One token source (JSON or TS) can emit Tailwind theme CSS variables and the RN theme object, so web and mobile stay on brand together
- **Choose otherwise when:**
  - Data-grid-heavy enterprise admin → MUI with MUI X, or Mantine
  - Fast solo internal dashboard where looks matter less → Mantine
  - Strict accessibility or complex i18n date input → React Aria Components
  - You want the same Tailwind classes on mobile → Uniwind (Expo) with React Native Reusables
  - RN app needs themes, breakpoints and variants without re-renders → add Unistyles 3 beneath your primitives

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Tailwind CSS 4 + shadcn/ui** | Utility CSS plus a CLI that copies accessible, unstyled-then-styled component source (on Base UI or Radix) into your repo. | MIT (Tailwind, shadcn/ui) | library | Most React web apps, especially ones that need a custom, non-template look | You need a huge set of complex data widgets out of the box (see MUI/Mantine) |
| **Headless primitives: Base UI / Radix / React Aria** | Unstyled, accessible behaviour components you style yourself (Base UI from the MUI/Radix authors, Radix from WorkOS, React Aria from Adobe). | MIT (Base UI, Radix), Apache-2.0 (React Aria) | library | Bespoke design systems on the web that must still be accessible | You want finished components today with no styling work |
| **MUI (Material UI)** | Complete Material Design component library plus MUI X (data grid, charts, date pickers). | MIT (core); MUI X Pro/Premium commercial | library | Internal enterprise tools that need advanced data grids fast | You want a distinctive, premium look |
| **Mantine** | Batteries-included React component and hooks library with CSS modules styling. | MIT | library | Fast, good-looking internal dashboards by one developer | You are already all-in on Tailwind |
| **Chakra UI v3 / Ark UI / Park UI** | Chakra v3 rebuilt on Ark UI (state machines) and Panda CSS; Ark is the headless layer. | MIT | library | Multi-framework design systems | React-only and Tailwind-based |
| **CSS Modules / vanilla-extract + design tokens** | Scoped plain CSS (Modules) or type-safe zero-runtime CSS-in-TS (vanilla-extract), fed by a token file. | MIT | library | Long-lived design systems with a dedicated designer | You iterate fast with agents and want copyable components |
| **React Native: bespoke primitives + theme tokens** | Your own Text/Stack/Button/Card/Dialog on plain React Native StyleSheet, reading a typed token package. | your code | library | Apps with a strong custom look and a long life | You need many standard widgets quickly |
| **React Native: Unistyles 3** | StyleSheet replacement with themes, breakpoints and variants computed in C++ (Nitro Modules), no re-renders on theme change. | MIT | library | Adding typed themes and variants to bespoke RN primitives | You want Tailwind class names shared with the web |
| **React Native: NativeWind / Uniwind (+ React Native Reusables)** | Tailwind class names on React Native; Reusables is shadcn/ui ported to RN on top. | MIT | library | Teams that want one Tailwind vocabulary across web and mobile | You already have a working token-driven RN primitive set |
| **React Native: Tamagui** | Universal (web + native) style system and UI kit with an optimising compiler. | MIT | library | Teams committed to one universal component tree for web and native | You value boring, predictable upgrades |

## Pros and cons

- **Tailwind CSS 4 + shadcn/ui** (very mature; Tailwind 4.3 2026-05; shadcn defaults new projects to Base UI since 2026-07, Radix still supported)
  - Pros: You own the component code: restyle anything, no fighting a theme API, no vendor lock · Accessibility (focus traps, keyboard nav, ARIA) comes from Base UI/Radix instead of hand-rolled code · Tokens live in CSS variables via Tailwind 4's theme directive, so dark mode and brand themes are one file · The most common stack in AI-generated code; agents produce idiomatic results with it
  - Cons: The default shadcn look is everywhere; it reads 'generic' unless you change tokens, radius, type and density · Copied code does not auto-update; upstream fixes need a manual diff · Radix→Base UI migration has silent behaviour changes (tab activation, menus staying open)
- **Headless primitives: Base UI / Radix / React Aria** (Base UI 1.0 stable 2026-02 (35 components, npm package base-ui/react); React Aria very mature; Radix mature but slower since its original team left)
  - Pros: Gets the hard 20% right (focus, keyboard, screen readers, positioning) while you keep full visual control · React Aria has the strongest accessibility and i18n (date pickers, RTL, locale formats) · Base UI is actively developed by a funded team; MUI Base is deprecated in its favour
  - Cons: You still write all styles and variants · Radix's pace slowed after maintainers left; prefer Base UI or React Aria for new code
- **MUI (Material UI)** (very mature; core v7.x, MUI X v8)
  - Pros: Largest set of finished components; MUI X Data Grid is best in class · Good for dense enterprise admin UIs
  - Cons: Looks like Google Material unless heavily themed · Emotion CSS-in-JS runtime and theme API are heavy to customise · Best grid features are paid
- **Mantine** (mature; 9.x since 2026-04 (requires React 19.2+), active monthly releases)
  - Pros: 120+ components, forms, dates, notifications, charts and hooks in one coherent kit · No CSS-in-JS runtime; clean defaults; very productive for a solo developer
  - Cons: Mostly maintained by one person · Its own styling system next to Tailwind is awkward
- **Chakra UI v3 / Ark UI / Park UI** (mature; v3 since late 2024, many teams still on v2)
  - Pros: Ark UI's state machines also target Vue, Solid and Svelte · Good theming story
  - Cons: v2→v3 was a near-rewrite; ecosystem split · Less momentum than shadcn/Base UI in 2026
- **CSS Modules / vanilla-extract + design tokens** (mature; stable, low churn)
  - Pros: No class soup; designers can read the CSS · vanilla-extract gives typed tokens and themes at build time
  - Cons: More files and naming; slower to iterate than utilities · Fewer copy-paste component sources
- **React Native: bespoke primitives + theme tokens** (the pattern most large RN apps end up with)
  - Pros: Zero dependency risk on the New Architecture upgrade treadmill · Full control over look, motion and haptics; no 'kit' look · Tokens can be generated for web CSS variables from the same source
  - Cons: You own accessibility props, focus and variants · More upfront code than a kit
- **React Native: Unistyles 3** (stable 3.0 since 2025-07; New Architecture only (RN 0.78+))
  - Pros: Keeps the StyleSheet API, so it slots under bespoke primitives · Theme switch without React re-renders; variants and breakpoints built in
  - Cons: Native module, so a new APK is needed to adopt it · Small team
- **React Native: NativeWind / Uniwind (+ React Native Reusables)** (NativeWind v4 stable on Tailwind 3, v5 (Tailwind 4) still preview; Uniwind 1.x supports Tailwind 4 but Expo-only)
  - Pros: Same class vocabulary as the web app · Reusables gives shadcn-like components on mobile
  - Cons: NativeWind v5 not stable in 2026; v4 pins you to Tailwind 3 · Extra build-time layer to debug
- **React Native: Tamagui** (2.x stable after a long RC run (40+ release candidates); mostly one maintainer)
  - Pros: One component set for RN and web with compile-time flattening · Rich theme system
  - Cons: Steep, unusual API and compiler setup that breaks on upgrades · Long RC cycles and bus factor · Debugging style resolution is hard; agents generate poor Tamagui code

## Traps

- Shipping shadcn defaults unchanged: it looks like every other AI-built app; change tokens, radius, type scale and density first
- Hand-rolling dialogs, dropdowns and comboboxes: focus traps, Escape handling and screen readers are where custom code fails
- Defining colours only for the light theme; fix both themes from one token ramp (a dark theme once had inverted severity colours for weeks)
- A token outside the defined ramp silently resolves to nothing in Tailwind 4; lint for unknown tokens
- Picking a universal web+native kit (Tamagui, gluestack) to save time and then paying it back on every RN/Expo upgrade
- Starting a new RN project on NativeWind v4 and getting pinned to Tailwind 3
- Emoji as icons and touch targets under 44 pt in RN; use an icon set (lucide) and a minimum hit area in the primitive

## Sources

- [shadcn/ui switch from Radix to Base UI default (secondary write-up)](https://blog.openreplay.com/shadcn-ui-radix-base-ui-switch/), 2026-07
- [Tailwind CSS 4.2 (InfoQ)](https://infoq.com/news/2026/04/tailwind-css-4-2-webpack), 2026-04
- [MUI: 2026 and beyond (Base UI stable, MUI Base deprecated)](https://mui.com/blog/2026-and-beyond/), 2026-02
- [Base UI v1 (InfoQ)](https://infoq.com/news/2026/02/baseui-v1-accessible/), 2026-02
- [React Aria](https://react-spectrum.adobe.com/react-aria/), 2026-11
- [Mantine 9.0.0 changelog](https://mantine.dev/changelog/9-0-0/), 2026-04
- [Chakra UI v3 docs](https://chakra-ui.com/docs/get-started/migration), 2026
- [vanilla-extract](https://vanilla-extract.style/), 2026
- [React Native StyleSheet](https://reactnative.dev/docs/stylesheet), 2026
- [Unistyles v3.0.0 release](https://github.com/jpudysz/react-native-unistyles/releases/tag/v3.0.0), 2025-07
- [gluestack-ui v5 upgrade guide (NativeWind v5 preview, Uniwind)](https://gluestack.io/ui/docs/guides/more/upgrade-to-v5), 2026-03
- [React Native Reusables](https://www.reactnativereusables.com), 2026
- [tamagui 2.0.0 on npm (newreleases)](https://newreleases.io/project/npm/tamagui/release/2.0.0), 2026
