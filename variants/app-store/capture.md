---
description: Build the app for the iOS Simulator and capture raw App Store screenshots per locale on iPhone 6.9", iPhone 6.3" and iPad 13" — clean status bar, each screen reached by deep link, launch argument or UI test, every capture looked at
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
| `ipad13` | iPad 13" | iPad Pro 13-inch (M5) / (M4) | **2064×2752** (2048×2732 older) | **Required if the app runs on iPad** |

Per Apple's Screenshot specifications page (read via app-store-kit, 2026-10-14). Blog posts
from 2025–26 still call 6.9" the required size; trust the slots App Store Connect marks
required on the version page over either. Apple scales the provided sets down for every
smaller device. From **April 2027**, apps built with the iOS 27.1 SDK also need **iPhone Duo**
sets (outer 1398×2034, inner 2007×2853) — add a slot here when a Duo Simulator ships.

Simulator PNGs carry an **alpha channel**, and App Store Connect refuses screenshots with
alpha. `raw/` keeps the original; `/app-store:enhance` (JPEG) removes it, and `--style plain`
converts too.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. App target name, or the project folder for a one-app repo. |
| `--locale <a,b>` | Locales to capture. Default: `locales:` in `screens.yml`, else every `.lproj` / String Catalog language the app ships. |
| `--device <iphone63\|iphone69\|ipad13>` | Only these slots. Repeatable. Default: `iphone63`, `iphone69`, and `ipad13` unless the app is iPhone-only (`TARGETED_DEVICE_FAMILY` = `1`). |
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
  `AppStore 6.3`, `AppStore 6.9`, `AppStore 13` and reuse them.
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
```

Up to **10** screens; the first three carry the listing (they show in search results).
Order = App Store order.

## Step 4 — Simulators

1. `xcrun simctl list devices available -j` → find or create each slot:
   `xcrun simctl create "AppStore 6.3" com.apple.CoreSimulator.SimDeviceType.iPhone-17-Pro <runtime>`
   (pick the device type id from `xcrun simctl list devicetypes`).
2. Boot: `xcrun simctl boot <udid>`; wait with `xcrun simctl bootstatus <udid> -b`.
3. Clean look:
   ```sh
   xcrun simctl status_bar <udid> override --time "9:41" --dataNetwork wifi --wifiMode active \
     --wifiBars 3 --cellularMode active --cellularBars 4 --batteryState charged --batteryLevel 100
   xcrun simctl ui <udid> appearance light
   ```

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

## Step 7 — Wrap up

1. `xcrun simctl status_bar <udid> clear` and shut down the Simulators this run booted.
2. Write `raw/<slot>/<locale>/index.json`: file names in order, device name, runtime,
   pixel size, date.
3. Report a table: slot × locale → captured / failed (reason). Next: `/app-store:enhance <app>`.

## Re-runs

Overwrites `raw/`. Simulators are reused. Change `screens.yml` and re-run with `--screen`
to redo one.
