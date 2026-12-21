---
description: Build the app for the iOS Simulator and capture raw App Store screenshots per locale on iPhone 6.9", iPhone 6.3", iPhone Duo (outer and inner display), iPad 13" and Apple Watch, plus the UI captures the header and search-results creative assets are built from — clean status bar, each screen reached by deep link, launch argument or UI test, every capture looked at
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(date*), Bash(mkdir*), Bash(ls*), Bash(cat*), Bash(test*), Bash(find*), Bash(sleep*), Bash(xcodegen*), Bash(xcodebuild*), Bash(xcrun simctl*), Bash(xcrun xcresulttool*), Bash(sips*), Bash(plutil*), Bash(python3*)
---

# Capture — raw App Store screenshots from the Simulator

Builds a Debug build for the Simulator, boots one Simulator per store size, gives it Apple's
clean status bar (9:41, full battery, full signal), opens every screen listed in
`docs/store/<app>/appstore/screens.yml` in every locale, and saves the native-resolution PNG.
Raw output only: framing and captions are `/app-store:enhance`.

Simulator captures are at the device's native pixels, which are exactly App Store
screenshot sizes — no resizing.

| Slot | Apple's name | Simulator | Pixels (portrait) | Status |
|---|---|---|---|---|
| `iphone63` | iPhone, Dynamic Island **medium** (6.3") | iPhone 17 / 17 Pro (or 16 Pro) | **1206×2622** (1179×2556 older) | **Required** |
| `iphone69` | iPhone, Dynamic Island large (6.9") | iPhone 17 Pro Max (or 16 Pro Max) | 1320×2868 (1290×2796 older) | Optional, recommended — the biggest iPhones show it unscaled |
| `duo-outer` | iPhone Duo, outer display (closed) | iPhone Duo (runtime `iOS 27.x … iPhone19-4`), `--display=1` | **1398×2034** | **Required — owner rule: every app ships Duo-ready** |
| `duo-inner` | iPhone Duo, inner display (open) | iPhone Duo, `--display=3` | **2853×2007** (landscape when open) | **Required — owner rule** (both displays go into the one iPhone Duo set) |
| `ipad13` | iPad 13" | iPad Pro 13-inch (M5) / (M4) | **2064×2752** (2048×2732 older) | **Required if the app runs on iPad** |
| `watch` | Apple Watch | Apple Watch Series 11 (46mm) → 416×496, or Ultra 3/4 (49mm) → 422×514 | **416×496** | **Required when the app ships a Watch app** — App Store Connect refuses to add the version to a review submission without it (`WATCH_*` screenshot missing), although `asc validate` passes |

Per Apple's Screenshot specifications page (re-read 2026-12-21). Apple requires one iPhone
set (Dynamic Island medium) and iPad 13" for iPad apps, and scales those down for smaller
devices. **iPhone Duo** is its own set (`APP_IPHONE_DUO`, 1–10 images, either display, portrait
or landscape), with no fallback from other iPhone sets: Apple makes it required from **April
2027 for apps built with the iOS 27.1 SDK or later**, and a Duo set earns the product page's
"Made for iPhone Duo" badge. **Owner rule: every app this plugin ships is Duo-compatible and
carries a Duo set from its first submission**, so capture both Duo displays always.

Simulator PNGs carry an **alpha channel**, and App Store Connect refuses screenshots with
alpha. `raw/` keeps the original; `/app-store:enhance` (JPEG) removes it, and `--style plain`
converts too.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. App target name, or the project folder for a one-app repo. |
| `--locale <a,b>` | Locales to capture. Default: `locales:` in `screens.yml`, else every `.lproj` / String Catalog language the app ships. |
| `--device <iphone63\|iphone69\|duo-outer\|duo-inner\|ipad13\|watch\|creative>` | Only these slots. Repeatable. Default: `iphone63`, `iphone69`, `duo-outer`, `duo-inner`, `ipad13` unless the app is iPhone-only (`TARGETED_DEVICE_FAMILY` = `1`), `watch` when the project has a watchOS app target, and `creative`. |
| `--screen <id>` | Only this screen. Repeatable. |
| `--appearance light\|dark` | Default `light`. |
| `--no-build` | Reuse the last Simulator build in `build/dd`. |

## Absolute rules

- **Debug-only hooks.** If a screen can only be reached by a launch argument the app reads,
  that code sits inside `#if DEBUG` and never changes Release behaviour.
- **Demo data, never personal data.** Seed through a launch argument
  (`-StoreDemoData YES`) or the UI test; never sign in with the owner's account.
- **Never use a status bar or a device that is not Apple's.** The capture shows the
  Simulator's own status bar after `simctl status_bar override`.
- **Look at every capture** with the Read tool: blank, half-loaded, a spinner, an alert, a
  keyboard, English text in another locale, placeholder content, a debug overlay, or any
  mention of Android / Google Play is a failed capture. Fix and recapture.
- Never erase or delete a Simulator the owner created. Create new ones named
  `AppStore 6.3`, `AppStore 6.9`, `AppStore Duo`, `AppStore 13`, `AppStore Watch` and reuse
  them.
- **A layout that does not adapt is a failed capture**, not a framing problem: content
  letterboxed in the middle of the Duo's inner display, clipped under the vertical status bar
  on the outer display, or stretched — stop and fix the app (see `/app-store:release` Step 1,
  "iPhone Duo compatibility"), then recapture.
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Resolve the app

1. `project.yml` → `xcodegen generate`. Then `xcodebuild -list -json` for the scheme.
2. Bundle id, URL schemes (`CFBundleURLTypes`), device family, shipped languages
   (`*.lproj`, `Localizable.xcstrings` `"sourceLanguage"` + keys' languages).
3. Shared branding: if `docs/store/<app>/screens.yml` exists (from `/play-store:capture` on the
   Android twin), read its screen ids and order — the App Store set should tell the same story.

## Step 2 — How each screen is reached

In this order of preference:

1. **Deep link** — the app handles a URL (`onOpenURL`, `scene(_:openURLContexts:)`):
   `xcrun simctl openurl <udid> "<scheme>://<path>"`.
2. **Launch argument** — the app reads `UserDefaults.standard.string(forKey: "StoreScreen")`
   at launch (inside `#if DEBUG`) and opens that screen with demo state. When missing and the
   screen cannot be reached otherwise, add this hook (one small switch in the root view),
   with the owner's go-ahead the first time.
3. **UI test** — a `StoreScreenshotsUITests` test in the UI-test target taps its way to each
   screen and writes `XCUIScreen.main.screenshot().pngRepresentation` to
   `ProcessInfo.processInfo.environment["STORE_SHOT_DIR"]/<id>.png` (the Simulator writes to
   the Mac's file system). Run with `xcodebuild test -only-testing:<UITests>/StoreScreenshotsUITests
   -destination 'platform=iOS Simulator,id=<udid>'` and `TEST_RUNNER_STORE_SHOT_DIR=<abs dir>`.
   Use this for flows (a result after a purchase, a filled form).

## Step 3 — The screens manifest

`docs/store/<app>/appstore/screens.yml` — written on first run from the app's main
screens (PRD / mockups / tab bar), then the owner's to edit:

```yaml
locales: [en-US, id]
appearance: light
demo_args: ["-StoreDemoData", "YES"]       # passed on every launch
screens:
  - id: home
    via: arg                               # arg | url | uitest
    value: home                            # -StoreScreen home
  - id: result
    via: url
    value: "retrova://result/demo"
  - id: paywall
    via: uitest
    value: testPaywall
    devices: [iphone63, iphone69]          # optional: skip iPad for this one
watch:                                     # only when the app ships a Watch app
  - id: keeper
    value: keeper                          # the Watch app reads -StoreDemoData / -StoreScreen too
creative:                                  # UI for the header / search-results assets
  - id: game
    device: iphone69                       # reuse that slot's capture (default), or ipad13
    orientation: portrait                  # landscape needs the Simulator rotated in Device Hub
```

Up to **10** screens; the first three carry the listing (they show in search results).
Order = App Store order.

## Step 4 — Simulators

1. `xcrun simctl list devices available -j` → find or create each slot:
   `xcrun simctl create "AppStore 6.3" com.apple.CoreSimulator.SimDeviceType.iPhone-17-Pro <runtime>`
   (pick the device type id from `xcrun simctl list devicetypes`).
   - **iPhone Duo**: `xcrun simctl create "AppStore Duo" com.apple.CoreSimulator.SimDeviceType.iPhone-Duo <runtime>`
     — it runs only on its own runtime (`xcrun simctl list runtimes -j`: the iOS runtime whose
     `supportedDeviceTypes` lists "iPhone Duo", e.g. `com.apple.CoreSimulator.SimRuntime.iOS-27-2-iPhone19-4`).
     Missing → `/app-store:doctor` (S5).
   - **Apple Watch**: `xcrun simctl create "AppStore Watch" com.apple.CoreSimulator.SimDeviceType.Apple-Watch-Series-11-46mm <watchOS runtime>`.
     No watchOS runtime installed → owner action (`xcodebuild -downloadPlatform watchOS`, several GB).
2. Boot: `xcrun simctl boot <udid>`; wait with `xcrun simctl bootstatus <udid> -b`.
3. Clean look:
   ```sh
   xcrun simctl status_bar <udid> override --time "9:41" --dataNetwork wifi --wifiMode active \
     --wifiBars 3 --cellularMode active --cellularBars 4 --batteryState charged --batteryLevel 100
   xcrun simctl ui <udid> appearance light
   ```

4. **iPhone Duo displays.** `xcrun simctl io <udid> enumerate` lists the screens; the
   outer display is 1398×2034 (`--display=1` on Xcode 27.3) and the inner 2853×2007
   landscape (`--display=3`) — match by size, not by number. The device boots **closed**: the app shows
   on the outer display and the inner one is black. `simctl` has no fold command (Xcode 27.3),
   and powering a screen off with `simctl io … screenConfig power off` does not open it: the
   owner opens the device once in **Device Hub** (`/Applications/Xcode.app/Contents/Applications/DeviceHub.app`,
   the device's posture control) and closes it again for the outer set. Capture every outer
   screen first, then ask once for "open", then every inner screen.
5. The Mac's own region leaks into the status bar clock ("09.41"):
   `xcrun simctl spawn <udid> defaults write -g AppleLocale en_US` before the first launch.

## Step 5 — Build and install (skip with `--no-build`)

```sh
xcodebuild build -scheme <scheme> -configuration Debug \
  -destination 'generic/platform=iOS Simulator' -derivedDataPath build/dd
xcrun simctl install <udid> build/dd/Build/Products/Debug-iphonesimulator/<App>.app
```

`build/` must be git-ignored.

## Step 6 — Capture

For each slot × locale × screen:

1. Launch fresh in the locale:
   `xcrun simctl launch --terminate-running-process <udid> <bundle> -AppleLanguages "(<lang>)" -AppleLocale "<lang>_<REGION>" <demo_args> -StoreScreen <value>`
   (`via: url` → launch, wait, then `simctl openurl`).
2. Wait for the screen to settle (`sleep 2`; longer for network or animation). Permission
   alerts must not show: pre-grant with `xcrun simctl privacy <udid> grant photos <bundle>`
   (camera cannot be granted — use a demo image path in DEBUG).
3. `xcrun simctl io <udid> screenshot --type=png docs/store/<app>/appstore/raw/<slot>/<locale>/<NN>-<id>.png`.
4. `sips -g pixelWidth -g pixelHeight` must match the slot table. Open the PNG and check it.

`via: uitest` screens: run the test once per slot × locale with
`-testLanguage <lang> -testRegion <REGION>` and move the files into the same names.

**iPhone Duo**: `--display=<outer|inner id>` on every `simctl io … screenshot`. Look for the
layout the inner display deserves (the app's regular-width / iPad-like layout), not a phone
column in the middle; on the outer display the status bar runs down the right edge and
toolbars/tab bars stand vertical below it — nothing may hide under it.

**Apple Watch**: build the watch scheme for `generic/platform=watchOS Simulator`, install the
`.app` into `AppStore Watch`, launch with the same demo arguments (the Watch app needs its own
`#if DEBUG` demo seed — it does not receive the iPhone's), and `simctl io … screenshot`.
`watch` is not translated per caption; capture it per locale like the rest.

**Creative** (`creative:` in `screens.yml`): the UI layer of the search-results asset.
Portrait (default) reuses the named slot's capture of that screen — nothing new is captured,
`/app-store:enhance` reads `raw/<device>/<locale>/NN-<id>.png`. Landscape needs a new capture:
`simctl` cannot rotate a Simulator (Xcode 27.3), so the owner rotates it once in Device Hub,
then one capture per locale goes to `raw/creative/<locale>/<id>.png` (`ipad13` 2752×2064 or
`duo-inner` 2853×2007).

## Step 7 — Wrap up

1. `xcrun simctl status_bar <udid> clear` and shut down the Simulators this run booted
   (close the Duo again in Device Hub if it was opened).
2. Write `raw/<slot>/<locale>/index.json`: file names in order, device name, runtime,
   pixel size, date.
3. Report a table: slot × locale → captured / failed (reason). Next: `/app-store:enhance <app>`.

## Re-runs

Overwrites `raw/`. Simulators are reused. Change `screens.yml` and re-run with `--screen`
to redo one.
