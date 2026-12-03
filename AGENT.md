# AGENT.md — Context for AI agents working on Focus Plan

Read this first, then `AGENTS.md` (binding product/design rules),
`PROJECT_STATE.md` (current architecture + bugs + next steps),
`README.md`, `CODEBASE.md`, `FEATURE_PARITY.md`, `DECISIONS.md`.

## What this project is
Focus Plan M3E: a pomodoro timer + study tracker. Web PWA is the
primary product; native apps exist for Android (two implementations),
macOS, and desktop shells for Windows/Linux/macOS.

## Hard rules (do not violate)
- `AGENTS.md` is authoritative: Material 3 Expressive design, EN/AR RTL,
  framework-free logic in `src/lib` + Vitest, no secrets in repo,
  Spark plan only, honest FEATURE_PARITY labels ("Verified in browser" /
  "Unit tested only" / "Compiled only").
- Never claim a feature works without runtime verification.
- Never commit secrets. Firebase web config is public but stays in env.
- `native-app/` is GPL-3.0 (vendored Tomato). Do not relicense or strip
  its LICENSE. See `native-app/LICENSE`, `THIRD-PARTY-LICENSES.md`.
- User said: leave license files as they are for now; add licenses later.
- Product/design decisions are already made — don't ask UX questions;
  pick the Google/Material option and log it in `DECISIONS.md`.

## Repo map (short)
- `src/` — React+TS web app (PWA), all business logic in `src/lib`
- `android/` — Capacitor wrapper (full feature set, `app-debug.apk`)
- `native-app/` — KMP/Compose native app (Tomato-derived), Firebase via
  dev.gitlive in `shared/.../cloud/FocusCloudSync.kt`
- `native/macos/` — SwiftUI app, Liquid Glass (`LiquidGlass.swift`)
- `desktop/` — Tauri 2 shell (Windows/Linux/macOS web bundle)
- `extension/` — Chrome/Firefox companion
- `firestore.rules` + rules tests (40 tests)
- `e2e/` — Playwright specs
- `.github/workflows/` — all CI; tag `v*` builds + publishes everything

## Environment notes (this machine)
- No system JDK; portable JDK at `~/jdk`. Android SDK at
  `~/android-sdk` (platform-tools/build-tools/platforms only — the
  emulator was deleted to free disk). Local Gradle builds:
  `JAVA_HOME=$HOME/jdk ANDROID_HOME=$HOME/android-sdk ./gradlew ...`
- Disk is tight (~9GB free). Don't reinstall emulator images without
  asking; user prefers cloud/device testing.
- No macOS hardware here — macOS builds are CI-only, never runtime-tested.

## Workflow conventions
- Work in small diffs; extend, don't rebuild.
- Before finishing: `npm run lint`, `typecheck`, unit tests, `build`,
  relevant Playwright specs; report failures honestly.
- Push to `main`, tag `vX.Y.Z` to release; verify `gh release view`.

## Open asks from the user (standing)
"Do not stop until all is perfect": native 100% parity, backend/Firebase
everywhere, polished UI/animations/sound across Android, desktop, web,
macOS, Linux, Windows — all built, deployed, published.
