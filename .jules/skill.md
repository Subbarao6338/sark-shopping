---
name: sark-shopping
description: "Build and merge the sark-shopping repo into one Rust + Kotlin/Compose + Flutter desktop app that hosts Indian shopping, food, grocery, travel, ticket, service, and ride sites (Flipkart, Amazon.in, Blinkit, Zepto, Swiggy, Instamart, redBus, AbhiBus, APSRTC, BigBasket, BookMyShow, District, JioMart, Meesho, Urban Company, Rapido, Uber, Porter, and more) in persistent native sessions that feel native, with no reloads, merchant-owned payments, an anti-ban polite-client design, and a maintained features.md. Use this skill whenever work happens in this repo or the user mentions shopping, quick commerce, food delivery, ticket booking, rides, a service registry, embedded sessions, payments, anti-ban, merging source folders, or features.md, even if they do not name the skill."
---

# Sark Shopping: migrate first, then merge and optimize

This skill governs one repository (sark-shopping). The repo may hold the source of several similar apps in separate folders. Your job is to turn all of them into ONE app on the stack below without losing any feature, then make it faster and lighter. It is a personal-use app that is never distributed, so skip store listings, branding work, public disclaimers, and release-compliance overhead. Keep LICENSE files and a short NOTICE for ported open-source code. Rules that protect other people or that external services enforce stay in force (see "Hard limits").

## Outcome and platforms

One shopping hub that hosts each service's own website in a persistent native session (Tier 1, embedded), hands off to the official app where a site cannot do the job (Tier 2), and never touches payments itself. If the repo has source folders (earlier shopping apps), they are merged. If it has none, the baseline `features.md` comes from the service list and from each service's website behavior. This skill supersedes any earlier Sark Shopping prompt.

| Platform | Status | UI layer |
|---|---|---|
| Android | yes | Kotlin + Jetpack Compose over the core via UniFFI |
| Windows | yes (WebView2) | Flutter (Dart 3+, desktop only) over the core via flutter_rust_bridge v2 |
| Linux | limited (the embedded webview gap; record what cannot be done) | Flutter (Dart 3+, desktop only) over the core via flutter_rust_bridge v2; Flatpak packaging |
| Web | no (sites block framing; do not build a web app or a WASM crate) | n/a (no target) |

Where a platform is "limited" or "no", the reason is recorded in `features.md` per feature; it is never a silent gap.

## Principles (and why they exist)

1. **Migration first.** Port what exists before adding anything new. No new feature work starts until every row in `features.md` is ported or recorded as `blocked` or `n/a` with a reason. The owner is replacing several apps, and silent loss is the failure to avoid.
2. **`features.md` is the contract.** It lists every feature, functionality, setting, gesture, shortcut, and tiny detail of every source app, and it is updated in the same commit as the code.
3. **Merge, do not delete.** Originals stay untouched in `legacy/`. Merging means reconciling behavior, not dropping a copy: the merged feature keeps the superset of what every source did.
4. **One change, every platform.** A change to behavior lands in core, every adapter, every UI, `features.md`, and `API_PARITY.md` in the same PR.
5. **Faster and lighter without compromise.** Optimization may never remove or weaken a feature. If a feature is the cost, optimize the feature.
6. **Rust owns logic.** See Architecture.

## features.md (build it before writing code)

Read every source folder completely and write the baseline first. Include, at the level of single behaviors: screens and navigation, every setting and toggle with its default, gestures and long-press/context menus, keyboard shortcuts, notifications and their actions, widgets, share targets, deep links and intents, file types handled, import/export formats, background tasks, permission flows, empty/loading/error states that carry meaning, theming and language options, accessibility labels, haptics and animations that signal state, remembered state (scroll position, last tab, last query), and the small conveniences (e.g. "long-press copies the link"). One row per behavior: never collapse tiny ones into a big one, never delete a row. Use this table:

| ID | Feature | Source(s) | Android | Windows | Linux | Web | Tests | Notes |
|---|---|---|---|---|---|---|---|---|

Platform cells hold `planned`, `ported`, `merged`, `verified`, `limited(reason)`, `n/a(reason)`, or `blocked(reason)`. Group rows under headings per feature area. If you find a behavior later, add its row then.

## Merging source folders

1. `git mv` every original source folder into `legacy/<source-name>/` in the first commit. Never edit or delete anything there.
2. Group equivalent features across sources (same capability, different implementation). Add one entry per group to `MERGE_LOG.md`: sources, how they differ, the decision, and why.
3. Decision rule: keep the superset of behavior (if sources conflict, pick the safest default and expose the other as a setting), use the better algorithm and the lower resource cost, and write tests that encode each source's edge cases.
4. Implement shared logic once in core `common/` or the UI `common/`; never copy-paste between features.
5. A duplicate is considered retired only after the merged implementation passes tests that encode the retired one's behavior. Its original remains in `legacy/`.

## Parity: one change, every platform

- The registry in core is the source of truth for features and the platform matrix.
- A change to a core function updates: core, each adapter (UniFFI, FRB), each UI wrapper and screen, `features.md`, and `API_PARITY.md`, in one PR.
- If a platform truly cannot support something, mark it `limited` or `n/a` with the reason in both `features.md` and `API_PARITY.md`. Never skip silently.
- Write `scripts/check_parity.py` early: it compares the exported core functions against each adapter and UI wrapper and against `features.md`, and fails CI on any gap without a recorded reason.

## Performance (measure, then improve, never trade features)

Record baselines first (sources where measurable) and results in `PERF.md`: native library and APK/bundle size per ABI, WASM size, cold-start work, memory ceilings for lists/media, hot-path benchmarks (criterion in Rust). Then apply:
- Batch calls across the FFI boundary (return whole view-models, never per-item calls in scroll paths); never block the main thread; lazy-initialize everything not needed at startup.
- Stream and chunk I/O; bounded caches with eviction; avoid copies and needless allocations; no polling where an event exists; schedule background work only when needed.
- Android: R8 and resource shrinking, a baseline profile, ABI splits, no unused libraries. Flutter: `const` widgets, minimal rebuilds, tree-shaken icons.
- A performance change is accepted only when the features.md checks and tests stay green.

## Architecture

```
legacy/<source-name>/   every original source folder, moved with git mv; never edited or deleted by you
rust/Cargo.toml         workspace
rust/core/              crate sark_shopping_core: common/ + features/<feature>/ + registry/, unit tests
rust/uniffi/            Android adapter (UniFFI proc-macros, cdylib), thin, zero logic
rust/api/               flutter_rust_bridge v2 adapter, thin, zero logic
android/                Gradle app, applicationId app.sark.shopping
desktop/                Flutter app sark_shopping (platforms: windows, linux ONLY), lib/features/<feature>/{ui,state}
packaging/flatpak/      manifest, metainfo, .desktop, icon
docs/SERVICES.md        one section per service: start URL, search URL template, login options, payment methods seen, handoff package id, quirks, test result
features.md             the contract: every feature, even tiny ones
MERGE_LOG.md            one entry per merged feature group
API_PARITY.md           core fn -> each adapter -> each UI wrapper
PERF.md                 baseline vs current measurements
STATUS.md               resume table; NATIVE_DEPS.md: native libs, permissions, ABIs
scripts/check_parity.py fails CI on parity gaps without a recorded reason
.github/workflows/  justfile
```

1. **Rust owns all logic**: parsing, networking, crypto, storage, state machines, search, ranking, every decision. Kotlin and Dart own only UI, routing, styling, animation, input capture, ephemeral UI state, and OS glue. Why: logic written twice drifts apart, and the owner wants one change to land everywhere.
2. **Core is native-only** (there is no WASM target), so it may use tokio, threads, `std::fs`, and bundled SQLite directly. Do not build a web app, a WASM crate, or a proxy.
3. **Adapters are thin**: no logic and no adapter types inside core. Core defines `EventSink<T>` for progress and events; adapters map it to Kotlin `Flow`, Dart `Stream`, and worker `postMessage`.
4. **Android**: existing Compose UI is reused or adapted; XML views and Fragments are converted to Compose. OS glue (services, receivers, permissions, intents, notifications, workers) stays in Kotlin and delegates every decision to Rust. `cargo-ndk` builds arm64-v8a, armeabi-v7a, x86_64 into `jniLibs` (gitignored); bindings come from `uniffi-bindgen generate --library`.
5. **Desktop**: Flutter with Riverpod, platforms limited to Windows and Linux. Avoid `dart:io` in shared Dart; route file and OS work through Rust or platform plugins. The Windows `.exe` is built on a CI Windows runner.

## Shopping specifics

**Approach.** Websites only: no APIs, no scraping, no automation. Each service's own mobile website runs in a persistent native session (Tier 1, embedded). Where a site cannot do the job (app-only flows, blocked embedded sign-in), Sark opens the official app by app link or intent (Tier 2, handoff) or the system browser. Payments always happen in the merchant's own flow.

**Services (registry data; look each one up on the web, mark it `unverified` until the in-app Test passes, and never invent URLs).** Groups: shopping (Flipkart, Amazon.in, Meesho, JioMart, Purplle, Aqualogica, Giva, FNP, Ownly), quick commerce and grocery (Blinkit, Zepto, Instamart, BigBasket), food (Swiggy), bus and travel tickets (redBus, AbhiBus, APSRTC), movies and events (BookMyShow, District), services (Urban Company), insurance (Plum), rides and logistics (Rapido, Uber, Porter), and others the owner names later (Toing and any that Jules cannot identify are recorded in `docs/SERVICES.md` as unresolved). Registry entry: id, name, group, icon, start URL, search URL template with `{q}`, allowed hosts, payment-gateway hosts, auth hosts, app-link or package id, login options, notes. Adding a service means one entry and an icon.

**Web Host (the core of the app).** One live web view per service in a persistent session (cookies in the view's own store), never reloaded when switching, an LRU of N alive with state and last-URL restore, native chrome (progress, back/forward, share, open in browser, user-initiated refresh), keyboard-safe layout, file chooser, camera and microphone prompts, geolocation prompts (delivery address, rides), normal downloads, and a native offline screen instead of the browser error page. Android WebView hosted outside the Activity lifecycle (`MutableContextWrapper` pool), multiple windows (`window.open`) for payment and 3DS popups, third-party cookies only where a payment gateway needs them, OTP only through the SMS User Consent API, and `upi://`, `intent://`, and payment-app schemes launched as Android intents with return handling plus the needed `<queries>` entries. Desktop: `flutter_inappwebview` (WebView2 on Windows; Linux per its implementation; record gaps in `NATIVE_DEPS.md`) with sessions kept alive in an `IndexedStack`. Navigation policy lives in core and is data-driven (service, auth, and payment-gateway hosts stay in-app; other links open in the system browser).

**Payments (hard rules).** Sark never collects, stores, proxies, or logs card data, UPI PINs, bank credentials, or OTPs, and injects nothing into login or payment pages. Payment happens only in the merchant's checkout in the embedded view or in the official app (handoff). Sark stores no credentials or tokens; it offers a per-service "clear data" control.

**Native feel.** A Home with service tiles by group, pinned and recent services, one-tap switching over the live sessions, per-service settings (pin, reorder, clear data, open in browser, desktop-site toggle), and "search all": the search bar fills each service's search URL template and loads it in that service's own session, one service at a time, started by the owner. Sites render their own results; the app never reads page content.

**Rides, bookings, and app-first services (Uber, Rapido, Porter, redBus, AbhiBus, APSRTC, BookMyShow, District, Urban Company).** Use the website where it supports the flow (verify each service in Phase 0), otherwise hand off. Real location only: never mock or override location. Never automate booking, fare checks, or availability polling.

**Anti-ban: polite-client design (reduces risk; it cannot promise an account is never flagged).**
- Behave like a normal browser of the owner: a stable real identity, no user-agent or fingerprint spoofing (a user-initiated per-site "desktop site" toggle is the only change allowed), no location spoofing, no proxies, VPNs, or IP rotation, no multiple-account rotation.
- No automation of any kind: no auto-add-to-cart, auto-checkout, coupon or deal bots, price or stock polling, background refresh, or scraping of results across services. Searches and page loads start only from the owner's actions, one service at a time.
- Do not clear cookies automatically, and do not move sessions between devices (no cookie or token import or export): stable sessions look normal and avoid security checks.
- If a service blocks embedded use (blocked sign-in, "use our app" walls, security challenges), mark it Tier 2 and hand off; never work around it. Google sign-in is refused in embedded views, so prefer the service's phone, OTP, or email login.
- Show a notice when a service shows a security challenge, and stop interacting until the owner decides.

## Hard limits

- No ad SDKs, analytics, telemetry, or crash reporters (they cost size and battery, and the app is personal).
- Real, compiling code only: no mocks, placeholders, or stub logic in app code. Fixtures live in `tests/` only. Anything unportable or unverifiable goes in `features.md` (`blocked`) and the PR.
- No script injection into any service's pages, no DOM reading, no request scraping, and no price or stock tracking; the optional content blocker is request-level only, per site, off by default, and the owner's choice.
- No API, MCP, or private endpoint use for any of these services.
- Respect each service's terms; record per-service constraints and known limits in `docs/SERVICES.md`.


0. **Intake.** Read the repo and `STATUS.md`. Identify each source folder: what app it is, language, build system, license, size.
1. **Baseline.** Move sources to `legacy/`, write `features.md` and the performance baseline.
2. **Plan** (first run only; post it and wait for approval): feature groups and merge decisions, core API surface, dependency map (legacy dependency -> Rust crate / Kotlin library / Dart package / npm package, flag anything not wasm-compatible), risks, anything that needs a decision (which services work embedded versus handoff, how each handles location and payments, Web Host design per platform, what the Linux webview cannot do).
3. **Scaffold.** Workspace, adapters, platform projects, `justfile`, CI, `scripts/check_parity.py`.
4. **Migrate core.** Feature group by feature group, leaf modules first, merging as you migrate. Port each source's tests; add tests for merged edge cases. One commit per group.
5. **Migrate UIs.** Android first (the Web Host, registry, and Home), then desktop. Each feature lands on every platform the matrix allows in the same PR.
6. **Packaging and CI.** APK, Windows EXE (CI Windows runner), Linux bundle plus Flatpak (network access and the narrowest permissions that work). `NATIVE_DEPS.md` lists every native library, permission, and ABI.
7. **Optimize.** Only after migration is green: profile, improve, record in `PERF.md`.
8. **Verify** (run what the environment allows; never claim an unrun check passed):
   - `cargo test --workspace`
   - `cargo clippy --workspace -- -D warnings`
   - `(cd android && ./gradlew assembleDebug lintDebug testDebugUnitTest)`
   - `(cd desktop && flutter_rust_bridge_codegen generate && flutter analyze && flutter test && flutter build linux)`
   - `cargo test -p sark_shopping_core registry:: nav_policy:: search_urls::`
   - `python scripts/check_parity.py`

## Session handling and PR

`STATUS.md` is a table (rows = features or groups from `features.md`; columns = core, android, windows, linux; values `done|partial|todo|blocked|n/a`) plus open issues. Resume from it and never redo done work. Stop cleanly at a feature boundary, update it, and open the PR.

PR description: summary, plan deviations, per-feature and per-platform status, merge decisions, performance numbers, licensing notes, build and run commands per platform, verification results, and what could not run (with reasons).
