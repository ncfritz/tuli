# 0001. Tuli's stack

- **Status:** Accepted
- **Date:** 2026-12-25
- **Plan:** [docs/plans/fire-tv](../plans/fire-tv/README.md)

## Context

Tuli is a TV client for Audiobookshelf (ABS). The first device is a Fire TV
Cube, which runs Fire OS: Android underneath, installing APKs, so a
sideloaded build works. Amazon's newer devices run Vega OS, which is Linux
with React Native as its app framework and takes apps only from the Amazon
Appstore. Tuli should run on the Cube now without closing the door on Vega.

It also has to:

- play long m4b audiobooks in the background, with chapters, speed and a
  sleep timer, and report progress to ABS play sessions;
- be driven entirely by a D-pad remote, with clear focus;
- talk to servers on personal networks, often behind a private CA;
- keep the code that is not about the device (the ABS client, session
  sync, chapter maths) testable without a TV.

## Decision

### Platform and framework

- **Fire OS first, Vega later.** The first app is an Android app for Fire
  OS, built and sideloaded as an APK.
- **React Native 0.83 through react-native-tvos** (0.83.10-1 to start), so
  TV focus, the D-pad and the Android TV launcher work out of the box.
  Vega OS apps are also React Native 0.83, so the same language, components
  and packages carry over.
- **The New Architecture with bridgeless mode.** 0.83 requires it, and so
  does `@rntp/player`.
- **TypeScript in strict mode** everywhere.

### Repository

- **pnpm workspaces**, with `node-linker=hoisted` so Metro resolves
  packages without symlink workarounds, and a catalog for shared
  third-party versions. Internal packages use `workspace:*`; nothing uses
  `latest`.
- Layout:
  - `apps/firetv/`: the Fire OS app, its `android/` project and the Fire
    OS adapters;
  - `packages/abs/`: the typed ABS client;
  - `packages/core/`: play-session sync, chapter maths, the sleep timer,
    and the `Player`, `SecureStore` and `Trust` interfaces;
  - `packages/ui/`: the theme, glass surfaces, backdrops and focus
    primitives.
- **Vitest** tests the packages; **Jest** (the React Native preset) tests
  the app. `pnpm check` runs typecheck, lint and tests across the
  workspace.

### Audio

- **`@rntp/player` v5** plays audio on Fire OS: background playback, media
  session and remote controls, and chapter-aware seeking over m4b.
- It sits behind the `Player` interface in `packages/core`. Nothing outside
  the app's adapter imports it.
- Its licence is free for personal and non-commercial use and needs a
  commercial licence otherwise. Tuli is personal for now; the interface
  keeps the player replaceable if that changes.

### Device services behind interfaces

- `SecureStore` (tokens and API keys) and `Trust` (user-trusted CAs) are
  interfaces in `packages/core`, with Fire OS implementations in
  `apps/firetv`. Custom CAs are trusted at run time through a native module
  that feeds React Native's `OkHttpClientProvider`, the image loader and
  the player, never baked in at build time.

### How Vega slots in

A Vega app would be a second app beside `apps/firetv` (say `apps/vega`)
using the same `abs`, `core` and `ui` packages. It supplies its own
adapters: a `Player` on `@amazon-devices/react-native-w3cmedia`, plus
`SecureStore` and `Trust` on Vega's APIs. Nothing in the packages changes.

## Consequences

- One codebase covers Fire OS now and is the right shape for Vega; the
  Vega port is adapters and packaging, not a rewrite.
- Bridgeless New Architecture rules out libraries that still need the old
  bridge. Each new native dependency has to be checked for it.
- react-native-tvos trails upstream React Native slightly; upgrades wait
  for its matching release.
- Hoisted node_modules gives up pnpm's strict isolation, so undeclared
  imports are caught by lint rather than by the resolver.
- Commercial use of Tuli would need a `@rntp/player` licence or another
  `Player` implementation.
- Vega apps can't be sideloaded, so testing on Vega needs the Vega Virtual
  Device or an Appstore build.
