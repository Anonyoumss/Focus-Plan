# Focus Plan M3E — Project State

Last updated: 2026-12-03 · Latest release: **v0.7.0** (all CI green)

Focus Plan M3E is a pomodoro focus timer + goal-driven study tracker:
pomofocus.io-style timer modes with a study layer (categories, tasks with
session goals, standardized-test tracking, streaks, rewards) on top.
English + Arabic with full RTL. Firebase backend (Spark plan) for
accounts and sync.

---

## 1. Repository layout

| Path | What it is | Stack |
|---|---|---|
| `src/` | Web app (PWA) + all business logic | React, TypeScript, Vite, Tailwind, `@material/web`, Firebase JS SDK |
| `android/` | Capacitor Android wrapper of the web bundle | Capacitor |
| `native-app/` | **Native Android + desktop app** (vendored Tomato) | Kotlin Multiplatform, Compose Multiplatform, Room, dev.gitlive Firebase |
| `native/macos/` | Native macOS app | SwiftUI, Firebase iOS SDK, Liquid Glass |
| `desktop/` | Tauri 2 shell for Windows/Linux/macOS-Tauri | Rust + web bundle |
| `extension/` | Chrome + Firefox companion extension | WebExtension |
| `functions/` | Firebase backend extras | Cloud Functions (Blaze-gated where noted) |
| `firestore.rules` + `firestore.rules.test.ts` | Backend security | Firestore rules, emulator tests |
| `e2e/` | Playwright browser tests | Playwright |
| `.github/workflows/` | CI/CD | GitHub Actions |

### Build targets
- **Web/PWA**: `npm run build` → `dist/` → GitHub Pages deploy.
- **Android (Capacitor)**: full web feature set inside a native shell → `app-debug.apk`.
- **Android (native)**: `native-app/` KMP → `androidApp-foss-debug.apk` / `-play-`.
- **macOS native**: SwiftUI → `Focus.Plan-{x64,aarch64}.dmg` (Intel + Apple Silicon).
- **Desktop**: Tauri → Windows `.exe/.msi`, Linux `.deb/.AppImage`, macOS `.dmg/.app.tar.gz`.
- **Browser extension**: Chrome + Firefox zips.

Releases: tagging `v*` auto-builds everything and attaches assets to the
GitHub Release. Latest: https://github.com/Anonyoumss/Focus-Plan/releases/tag/v0.7.0

---

## 2. Feature status

### Web app (primary surface)
- Pomodoro modes: focus / short break / long break, duration config,
  session counting, end-timestamp persistence, reload recovery,
  exactly-once completion, keyboard shortcuts (Space/R/S/1/2/3/?/N),
  wake lock, notifications, haptics.
- Tasks: categories, min/max session goals, cadence (hourly/daily/
  weekly/monthly), ordering, active-task association, templates,
  import/export, deadlines + reminders.
- Test goals: catalog (GAT/Qudurat, SAAT, STEP, KFUPM Early SAAT, SAT,
  ACT, IELTS, TOEFL, Duolingo, custom), editable sections, target scores,
  study volume, score history, score-loop analysis, AI study-plan
  suggestions (Firebase AI Logic / server path, no client API key).
- Streaks: ≥3 focus sessions/day; badges; Focus Coins + Points;
  inventory/store; wallet transactions (rule-enforced).
- Social: Firebase friends, groups, shared sessions/tasks, member
  leaderboards, public-profile opt-in, privacy controls, awards,
  referral codes + landing pages.
- Audio: synthesized chime/bell/digital/woodblock/bowl presets, 4 tick
  styles, ambient beds (white noise, rain, binaural), custom audio
  upload — `src/lib/soundEngine.ts` (verified in real Chrome).
- Easter egg: Three.js game unlocked via badge or 4 sessions/day;
  jumping clock on Home.
- i18n: EN/AR full RTL, theme (system/light/dark), M3 Expressive tokens.

### Native Android (`native-app/`, Tomato-derived, GPL-3.0)
- Full Tomato feature set: topics with per-topic timer settings,
  statistics with heatmaps/charts, focus history, backup/restore,
  30+ locales, Material 3 Expressive, widgets, QS tile, DND, alarms.
- **FocusCloudSync** (`shared/.../cloud/FocusCloudSync.kt`): Firebase
  init + anonymous auth, topics → `users/{uid}/tasks`, completed
  pomodoros → `users/{uid}/sessionLogs`, tombstones on delete — shapes
  match `firestore.rules`.

### macOS native (`native/macos/`)
- SwiftUI app: timer, tasks, streaks, history, stats, EN/AR + RTL,
  system/light/dark, end-timestamp timer surviving app kill, JSON
  persistence, Firebase Auth (Google via ASWebAuthenticationSession) +
  Firestore sync of tasks/sessions.
- Liquid Glass: real `.glassEffect(.regular.interactive())` on
  macOS 26+, `.ultraThinMaterial` fallback below.

### Desktop (Tauri) & Capacitor Android
- Same web bundle → full feature parity with web by construction.
- Tauri window vibrancy on macOS; Material styling elsewhere.

### Browser extension
- Popup + options for quick timer control, M3-styled.

---

## 3. Known bugs / gaps (honest list)

1. **Android native sign-in**: Google sign-in needs a registered
   Android app (package `com.focusplan.app` + SHA-1) and a Web OAuth
   client in Firebase/Google Cloud → `FP_FIREBASE_APP_ID`,
   `FP_WEB_CLIENT_ID`. Until then sign-in can't complete.
2. **Native-app Firebase**: uses anonymous auth and a placeholder
   `applicationId`; sync may stay OFFLINE at runtime until real app
   registration. Not runtime-verified on device.
3. **Native feature parity**: `native-app` lacks test catalog, store/
   coins, streak rules, referrals, AI planning, friends/groups — those
   exist only on web/Capacitor.
4. **macOS Firebase**: needs `MACOS_GOOGLE_SERVICE_INFO` secret +
   iOS/macOS OAuth client; compile-verified only, never run with real
   credentials.
5. **macOS crash fixes**: v0.6.1 (lazy Firestore) and v0.6.3 (duplicate
   dictionary key) fixed reported crashes — v0.6.3 Intel DMG needs
   user confirmation that the app now opens on macOS 26.
6. **Windows**: ships Tauri shell, no from-scratch native app.
7. **Linux**: ships Tauri/CAPACITOR web bundle; the GTK4 native app was
   removed (feature-reduced, SIGSEGV history).
8. **Licensing**: `native-app/` is GPL-3.0 (Tomato) — kept separate,
   documented in `native-app/LICENSE` + `THIRD-PARTY-LICENSES.md`.
   User wants license files left as-is for now.
9. **Runtime testing debt**: most binaries are CI-compiled only.
   Emulator was removed to free disk (~7GB); no on-device verification
   of v0.6.2+ native-app APK.
10. **Tauri version naming drift**: desktop installers still carry
    `0.3.0` in filenames (version source not synced to release tags).

---

## 4. Recent fixes (v0.4 → v0.7)

- v0.4.x: Android `java.time` API-26 crash → `Calendar`; keep-screen-on,
  haptics, timer animations; Firebase defaults.
- v0.5.x: GTK native app (later removed); Linux `.deb`/AppImage;
  macOS Liquid Glass; completion sound on Android.
- v0.6.0: vendored Tomato KMP codebase as the native Android app;
  CI SDK fix (`platforms;android-37.0`).
- v0.6.1: macOS instant-crash fix — `Firestore.firestore()` ran before
  `FirebaseApp.configure()`; now lazy + guarded.
- v0.6.2: Firebase cloud sync in `native-app` (anonymous auth);
  landing-page "Get the app" section (EN/AR).
- v0.6.3: macOS launch crash — duplicate `"longBreak"` key in `L.tr`
  dictionary literals (EXC_BAD_INSTRUCTION); renamed to
  `longBreakLength`, added missing strings.
- v0.7.0: accessibility pass — global `:focus-visible` M3 ring, skip
  link, `aria-current="page"`, `role="timer"`.

---

## 5. Next steps (priority order)

1. **Confirm v0.6.3 macOS DMG opens** on the user's Intel Mac (pending
   user test).
2. **Android OAuth setup** (user action in Firebase/Google Cloud):
   register Android app + SHA-1, create web OAuth client → set
   `FP_FIREBASE_APP_ID`/`FP_WEB_CLIENT_ID` → real Google sign-in in
   both Android apps.
3. **Runtime-test `native-app` APK** on a device or cloud emulator
   (Firebase Test Lab) — verify launch, timer, sync status.
4. **Port Focus Plan features into `native-app`**: categories,
   min/max goals, test catalog, streaks, store — or decide the
   Capacitor APK remains the "full" Android app.
5. Sync Tauri bundle version with release tags.
6. macOS: verify Liquid Glass on real hardware; add menu-bar extra if
   desired (TomatoBar-style).

---

## 6. Commands

```bash
npm install && npm run dev        # web dev server
npm run build                     # production build (dist/)
npm test                          # Vitest unit tests
npm run test:e2e                  # Playwright (needs dev server)
npm run lint && npm run typecheck # eslint + tsc
cd native-app && ./gradlew :androidApp:assembleFossDebug   # native APK
cd native/macos && swift build    # macOS app (needs macOS)
gh workflow run ...               # manual CI dispatch
```

Android local builds need `JAVA_HOME` (portable JDK in `~/jdk`) and
`ANDROID_HOME=~/android-sdk` (platform-tools/build-tools only —
emulator removed to save disk).
