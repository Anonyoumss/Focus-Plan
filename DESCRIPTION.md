# DESCRIPTION.md — All user prompts, organized

Every directive the user gave across sessions, grouped by theme so any
agent can pick up intent. Latest state: see `PROJECT_STATE.md`.

## Origin / product vision
- "A responsive web app (PWA) that matches the feature set of Pomofocus
  and Tomato … with a standout study-tracking layer on top."
- Merge pomofocus.io + Tomato features: timer modes, tasks/topics,
  statistics, plus goals: categories, tasks with min/max sessions,
  cadence, standardized-test goals (GAT, SAAT, STEP, KFUPM Early SAAT,
  SAT, ACT, IELTS, TOEFL, Duolingo, custom), score loop, streaks
  (3+ pomodoros/day), badges, coins/points/store, friend groups,
  leaderboards. EN + AR full RTL.
- Material 3 Expressive for web; native-quality on each OS.

## Native apps
- "Make a native app, no Capacitors, for Windows, Linux, macOS and
  Android … optimize them to run offline 100% locally and still have
  the login backend when there is Internet."
- "The Linux wrapper is just a UI built from scratch? … build it in
  native local libraries like SwiftUI Liquid Glass, Material 3
  Expressive, Qt6 … offline 100% locally and still able to use Firebase."
- "Make the native apps 100% and publish them all."
- "Continue till you make it all 100% … run natively online and still
  be able to use Firebase … whatever language — Java, Flutter or Swift —
  i want the smoothest experience and ready to install."
- "Remake the release and build an appimage and deb … make sure all
  features, animation, Material 3 design is there."
- "Native Linux GTK was cut down — it works offline, Capacitor is
  enough" → GTK app removed; Linux ships web-bundle desktop builds.
- macOS: real Liquid Glass (`glassEffect` on macOS 26+, vibrancy
  fallback), both Apple Silicon and Intel DMGs.

## Reference repos to mine
- "Look at Pomofocus (github.com/bermarte/pomofocus) and Tomato
  (github.com/nsh07/Tomato) — their features, app behaviour, UI,
  animations, sound library — and add it all into ours. Make ours easy
  to use. A better landing page and more."
- "Fork pomofocus and Tomato repos … even if they USE GPL License we
  write that in our license folder. We use whatever good code we find.
  Desktop, Web and Android all, and also the Backend. Do not stop until
  all is perfect."
- "For similar projects: LiquidTomato, TomatoBar, GlassPomodoro —
  Liquid Glass pomodoro apps on macOS."
- Action taken: vendored Tomato into `native-app/` (GPL-3.0, license
  kept); studied Pomofocus features/sounds; added `THIRD-PARTY-LICENSES.md`.

## Android-specific
- "Bro android app is cooked — no animations, not all features, login
  not working, app crashing when trying to open a timer / adding a task.
  Look at Tomato's codebase, fork it, take its code."
- "You can spin up emulators like waydroid or Anbox on my laptop or I
  can plug in my phone with ADB — just make sure the rest of the OSes
  work fine."
- "You can give me detail and launch KVM android on GUI for me to test."
- Result: `android-native/` (minimal Kotlin) superseded by `native-app/`
  (Tomato KMP); emulator was later removed for disk space.

## macOS-specific
- v0.5.2 crash: Firebase `Firestore.firestore()` before
  `FirebaseApp.configure()` → fixed (lazy init, v0.6.1).
- v0.6.x crash: `L.tr` dictionary literal duplicate `"longBreak"` key →
  EXC_BAD_INSTRUCTION on launch → fixed (v0.6.3). User confirmed testing
  on Intel MacBook Pro, macOS 26.5.

## Web / landing / UX
- "Fix web app and resolve merge conflicts — some files were edited by
  AI Studio and are missing your work. Push. Where are the releases for
  the new apps? Build them and release them and the rest of the tasks."
- "Polish the website."
- "A better landing page and more."
- "Use Apple and Android and Google UI and Accessibility Guidelines to
  revamp the UI for android, windows, ios, mac and linux and web —
  deploy and build." → a11y pass in v0.7.0 (focus-visible, skip link,
  aria-current, role=timer).
- "Bro clear any large unused tools u installed like android Emulator —
  instead use a free cloud emulator — I am running out of storage."
  → system-images/AVD/emulator deleted (~6.8GB freed).
- "The other day there was 18 [GB free] — what did you install?"
  → accounted: SDK/JDK/Gradle caches; emulator stuff removed.

## Backend / accounts
- Firebase: Google sign-in, Firestore sync, rules + emulator tests.
- Native-app sync added via dev.gitlive SDK (anonymous auth initially).
- Still needed: Android OAuth client + SHA-1 registration, macOS
  `GoogleService-Info.plist` secret — owner steps in Firebase console.
- "The Backend you do not stop until all is perfect."

## Process demands
- "Do not stop until you have it all done / all is perfect."
- "Build, deploy and Publish it for macOS, Android and web — all native
  100%."
- Releases: user expects real downloadable artifacts per version, not
  just CI success.
- Testing: user provides crash logs and device feedback; agent should
  test on emulator/ADB when possible and report honestly.

## Explicitly deferred by user
- "Actually I want 0 License in my project — leave it for now, we will
  add them later." → license files stay as-is; GPL attribution already
  documented where required.
