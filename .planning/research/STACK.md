# Stack Research

**Domain:** Physics-based mobile TODO app (iOS + Android, cross-platform)
**Researched:** 2026-03-12
**Confidence:** MEDIUM-HIGH — core stack verified against official docs and recent releases; physics-blob rendering patterns verified via Expo official blog

---

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Expo (SDK 55) | 55.0.x | Cross-platform build toolchain + managed workflow | Current stable release (Jan 2026). SDK 55 ships with RN 0.83, drops Legacy Architecture entirely, and bundles all required libraries as first-class Expo SDK packages. Managed workflow sufficient for this app — no custom native modules required. |
| React Native | 0.83.x | Mobile runtime (iOS + Android) | Bundled with Expo SDK 55. New Architecture is now mandatory (not opt-in), which is required for Reanimated v4 and unlocks JSI-based direct thread communication essential for physics-to-render sync. |
| TypeScript | 5.x | Language | Ships with Expo. Type safety is essential for shared-value / worklet code where silent type errors cause animation bugs. |
| React Native Reanimated | 4.2.x | UI-thread animations, spring physics, shared values | v4 runs worklets directly on the UI thread with no bridge round-trip. `withSpring()` provides tunable mass/stiffness/damping for blob squish. `withDecay()` handles post-fling velocity. v4 is the only maintained version as of 2026 — v3 is frozen. Requires New Architecture (already mandatory in Expo 55). |
| React Native Gesture Handler | 2.30.x | Native gesture recognition (drag, long-press, swipe) | Official Software Mansion library, deep integration with Reanimated. `Gesture.Pan()` fires on UI thread in sync with Reanimated shared values — essential for zero-lag drag. `Gesture.LongPress()` triggers blob expand animation. `Gesture.Fling()` handles swipe-up to add task. |
| @shopify/react-native-skia | 2.5.x | GPU-accelerated 2D canvas rendering | The only React Native solution that lets you draw arbitrary shapes (blob circles with Bezier deformation) at 60/120 FPS without going through the native view system. Runs on the UI thread, syncs directly with Reanimated shared values. Bundled in Expo SDK 55. |
| matter-js | 0.20.0 | 2D rigid body physics simulation | Industry standard JS physics engine, runs on the JS thread, provides circular body simulation, collision detection, velocity/restitution (bounce) coefficients, and constraint-based springs. Pairs with Skia via Reanimated shared values as the sync bridge. No native build required. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| react-native-worklets | 0.8.x | Worklet runtime for Reanimated v4 | Required by Reanimated 4 — the worklet implementation was extracted into this package. Install alongside Reanimated 4, update Babel config to use `react-native-worklets/plugin`. |
| expo-haptics | SDK 55 bundled | Tactile feedback on collision, complete, long-press | Use the Expo SDK bundled version. Fires iOS Taptic Engine impact/notification events and Android vibration. Call on every collision event and blob expand — haptics are central to the "feels good" UX goal. |
| react-native-mmkv | 4.x (Nitro Module) | Synchronous local storage for task persistence | 30x faster than AsyncStorage, synchronous (no async/await), and encrypted. Task data is simple key/value. MMKV v4 is a Nitro Module — fully compatible with New Architecture. No cloud sync needed (per project scope). |
| @types/matter-js | 0.20.x | TypeScript types for matter-js | matter-js ships without types. Install separately. Types are current as of 4 months ago. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Expo CLI | Project scaffolding, dev server, OTA updates | `npx create-expo-app --template`. Use `expo start` for development. |
| EAS Build | Native binary production builds | Required to produce App Store / Play Store binaries from managed workflow. Free tier available for personal projects. |
| Flipper / React Native DevTools | Performance profiling | Use the React Native DevTools (built into Metro in RN 0.83) to profile JS thread vs UI thread load during physics loop. |
| Reactotron | State/storage inspection | Optional but useful for debugging MMKV reads during development. |

---

## Installation

```bash
# Bootstrap project
npx create-expo-app@latest puyo-todo --template blank-typescript
cd puyo-todo

# Core animation + gesture stack
npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler

# Skia canvas renderer
npx expo install @shopify/react-native-skia

# Physics engine (plain npm — no native build needed)
npm install matter-js @types/matter-js

# Haptics (already in Expo SDK, but explicit install for types)
npx expo install expo-haptics

# Local storage
npm install react-native-mmkv
```

```bash
# babel.config.js — update plugins after installing worklets
# Change: 'react-native-reanimated/plugin'
# To:     'react-native-worklets/plugin'
```

---

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| React Native + Expo | Flutter + Flame/Forge2D | Flutter compiles to ARM with no JS bridge and genuinely outperforms RN for compute-heavy physics. Choose Flutter if: the team knows Dart, or if you need >50 physics bodies simultaneously at 120 FPS. For this app (< 20 blobs, React JS team), Expo is faster to ship. |
| React Native + Expo | Native Swift/Kotlin | Only when you need platform-specific physics APIs (e.g., Apple's SceneKit spring constraints). Overkill for this scope. |
| matter-js | Planck.js (Box2D port) | Planck.js has a more accurate Box2D simulation and better TypeScript types natively. Use it if matter-js performance degrades with >30 bodies or if you need joints/revolutes. API is more verbose. |
| matter-js | react-native-physics | Tiny npm package with minimal maintenance. Only 20 GitHub stars. Do not use. |
| @shopify/react-native-skia | React Native SVG | SVG doesn't run on the UI thread. Animated SVG shapes go through the bridge, causing jank. Skia is the correct choice for physics-synced rendering. |
| @shopify/react-native-skia | Expo GL / Three.js | WebGL/Three adds 3D overhead for a 2D blob app. Skia is simpler, faster, and purpose-built for 2D. |
| react-native-mmkv | AsyncStorage | AsyncStorage is async and 30x slower. Fine for settings, wrong for task state that physics loop reads on every frame tick. |
| expo-haptics | react-native-haptic-feedback | expo-haptics is bundled in Expo SDK and sufficient for impact + notification patterns. The @mhpdev alternative is 2x faster in benchmarks but requires native linking. Only upgrade if haptic call latency becomes measurable. |
| Reanimated v4 | Reanimated v3 | v3 is frozen — no new React Native version support. Do not start a new project on v3. |

---

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| React Native's built-in `Animated` API | Runs on JS thread by default; physics sync causes dropped frames during Matter.js simulation tick. No `withSpring` physics tuning. | React Native Reanimated v4 |
| react-native-game-engine | Adds a game loop abstraction layer on top of Reanimated/Skia; creates a third thread-sync problem. Designed for full games, not a physics-augmented app. The project also has low maintenance signals. | Direct Matter.js + Skia + Reanimated integration (as documented on the Expo blog) |
| CSS Animations / React Native Animated (Reanimated v4 CSS feature) | The new CSS animations feature in Reanimated 4 is useful for declarative transitions but not for physics-engine-driven per-frame position updates. | `useSharedValue` + `withSpring` + Skia Canvas props |
| React Native Paper / NativeWind UI overlaid on Skia canvas | You cannot mix native view components inside a Skia `<Canvas>`. Blob objects must be pure Skia. Standard RN views for the swipe-up modal/form input are fine outside the canvas. | Keep canvas and UI layers strictly separated |
| SQLite / WatermelonDB | Relational DB overhead for a simple task list with title + detail fields. Architectural complexity not justified. | react-native-mmkv |

---

## Stack Patterns by Variant

**Physics loop architecture (the core pattern):**

```
requestAnimationFrame loop (JS thread)
  → Matter.Engine.update(engine, 1000/60)
  → for each blob: sharedValue.value = body.position  ← Reanimated bridge
    → Skia Canvas reads sharedValue on UI thread
    → Renders blob at new position at 60 FPS
```
This pattern is validated by the Expo official blog post (February 2025).

**If blob count exceeds ~30 objects:**
- Move to Planck.js instead of matter-js (Box2D is more performant for dense simulations)
- Or offload the physics tick to a Web Worker via `react-native-workers` (experimental in 2026)

**If targeting 120 Hz ProMotion displays:**
- Replace `requestAnimationFrame` with Reanimated's `useFrameCallback` hook, which fires on the UI thread at the display's native refresh rate, eliminating JS-thread scheduling latency

**Swipe-up modal (task input form):**
- Use a standard React Native `<Modal>` or Expo Router bottom sheet — not a Skia element
- Animate entry with `withSpring` on a shared value controlling `translateY`

---

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| react-native-reanimated@4.x | react-native@0.76+ (New Architecture only) | v4 requires New Architecture. Expo SDK 55 (RN 0.83) satisfies this. |
| react-native-worklets@0.8.x | react-native-reanimated@4.x | Required peer dep for Reanimated 4. Install both together. |
| @shopify/react-native-skia@2.5.x | expo@55 | Bundled in Expo SDK 55. Do not manually install a mismatched version. Use `npx expo install`. |
| matter-js@0.20.0 | Any JS runtime | Pure JS, no native peer deps. Works fine in React Native's Hermes engine. |
| react-native-mmkv@4.x | New Architecture only | MMKV v4 is a Nitro Module requiring New Architecture. Matches Expo SDK 55. |
| react-native-gesture-handler@2.30.x | expo@55 | Use `npx expo install` to get the version pinned to SDK 55. Gesture Handler 3 (hook-based API) is in beta — do not use for production yet. |

---

## Sources

- https://expo.dev/blog/build-2d-game-style-physics-with-matter-js-and-react-native-skia — Matter.js + Skia + Reanimated architecture pattern (Expo official, Feb 2025) — HIGH confidence
- https://expo.dev/changelog/sdk-55 — Expo SDK 55 release notes, RN 0.83, New Architecture mandatory — HIGH confidence
- https://docs.swmansion.com/react-native-reanimated/docs/guides/migration-from-3.x/ — Reanimated v4 breaking changes, New Architecture requirement — HIGH confidence
- https://www.npmjs.com/package/react-native-reanimated — v4.2.2 current version — HIGH confidence
- https://www.npmjs.com/package/react-native-gesture-handler — v2.30.0 current, GH v3 in beta — HIGH confidence
- https://www.npmjs.com/package/@shopify/react-native-skia — v2.5.1 current version — HIGH confidence
- https://www.npmjs.com/package/matter-js — v0.20.0, published 2 years ago, stable — HIGH confidence
- https://shopify.engineering/webgpu-skia-web-graphics — Skia vNext WebGPU roadmap, 2025 — MEDIUM confidence
- https://github.com/mrousavy/react-native-mmkv — MMKV v4 Nitro Module, performance claims — HIGH confidence
- https://www.thedroidsonroids.com/blog/flutter-vs-react-native-comparison — Flutter vs RN 2025 comparison — MEDIUM confidence (blog, not official)
- https://docs.swmansion.com/react-native-reanimated/docs/guides/compatibility/ — Reanimated compatibility table — HIGH confidence

---

*Stack research for: Puyo TODO — physics-based mobile task app*
*Researched: 2026-03-12*
