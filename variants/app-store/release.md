---
description: Cut an App Store release — preflight, archive, upload with the API key, wait for processing, TestFlight, attach the build (and first IAPs), validate, and Submit for Review. Also handles updates to a live app with phased release.
allowed-tools: Read, Edit, Glob, Grep, Bash(date*), Bash(cat*), Bash(ls*), Bash(cp*), Bash(mkdir*), Bash(grep*), Bash(find*), Bash(du*), Bash(git fetch*), Bash(git log*), Bash(git status*), Bash(git check-ignore*), Bash(xcodegen*), Bash(xcodebuild*), Bash(xcrun simctl*), Bash(xcrun altool*), Bash(codesign*), Bash(plutil*), Bash(sips*), Bash(strings*), Bash(swift test*), Bash(asc builds*), Bash(asc publish*), Bash(asc release*), Bash(asc review*), Bash(asc submit*), Bash(asc validate*), Bash(asc versions*), Bash(asc status*), Bash(asc testflight*), Bash(asc iap*), Bash(asc subscriptions*), Bash(asc metadata*), Bash(asc localizations list*), Bash(curl -s*)
---

# Release — from source to "Waiting for Review"

`/app-store:connect` stops before anything that ships. This is the other half, and
**running it is the owner's explicit go-ahead to upload and submit**: archive, upload, add
the build to TestFlight, attach it to the version, and press **Submit for Review** (with
the first IAPs when there are any). Nothing else is implied: no new testers the owner did
not name, no price change, no release to the public — on approval a Manual release waits for
`/app-store:review <app> --release`.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--testflight` | Stop after the build is processed and available to the internal group. No submission. |
| `--no-review` | Do everything up to Submit, then stop and hand the button to the owner. |
| `--build <n>` | Use an already uploaded build number instead of archiving. |
| `--phased` | Update only: phased release over 7 days (default on for updates when `connect.md` says so). |
| `--products` | Only attach first-time IAPs/subscriptions to the version's submission (Step 6). |

## Absolute rules

- **Only a build that passed Step 1.** A build number is used up the moment it is uploaded,
  even if processing fails — never reuse one.
- **Every app ships iPhone Duo–compatible** (owner rule, 2026-12-21): the Step 1 Duo gate
  passes and the version carries an iPhone Duo screenshot set. A failing Duo check is a stop
  like any other — never "ship now, adapt later".
- **Never cancel, remove or replace a submission that is waiting** unless the owner asks:
  each one puts the app at the back of the queue.
- **One review submission per version.** Inspect before creating
  (`asc review status --app <APP_ID>`); continue a draft rather than making a second.
- **Every mutating `asc` command: `--dry-run` first**, then `--confirm` when the plan
  matches. Stop at the first failing gate; never ship a partial release.
- **Never print the `.p8`**, never commit `ExportOptions.plist` with a team-specific secret
  (team id is fine), never commit `build/`.
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Preflight (local)

1. `git fetch` + `git status`: clean tree on the branch to ship; upstream not ahead.
2. **Version and build**: `MARKETING_VERSION` higher than the live version for an update (or
   equal to the open version); `CURRENT_PROJECT_VERSION` higher than every build uploaded for
   it — `asc builds list --app <APP_ID> --version <x.y.z> --output table`. Bump in
   `project.yml`/xcconfig (app and every extension equal), commit.
3. `xcodegen generate`; tests: `swift test` (packages) and `xcodebuild test` on a Simulator.
4. Toolchain: Xcode 26+ (`xcodebuild -version`), deployment target ≥ iOS 13.
5. Static checks — each a stop when it fails:
   - Info.plist: `ITSAppUsesNonExemptEncryption`, every `NS*UsageDescription` the code's
     frameworks need (an SDK linking Photos/Camera/Location needs the string even if unused —
     ITMS-90683), launch screen, iPad orientations when iPad is supported.
   - `PrivacyInfo.xcprivacy` present in the target, `plutil -lint` OK, reasons for every
     Required Reason API (`grep -r "UserDefaults\|@AppStorage\|creationDate\|modificationDate\|systemUptime\|volumeAvailableCapacity"`).
   - App icon 1024 without alpha.
   - **App with AdMob ads** (`GADApplicationIdentifier` in the Info.plist): `marketingUrl` set
     in every locale of the version, and `https://<its domain>/app-ads.txt` answers 200 with
     the publisher's line (`/app-store:admob` Step 6). Live versions lock the field.
   - No `Android`, `Google Play`, `Play Store`, `TODO`, `lorem`, `coming soon` in user-facing
     strings (`Localizable.xcstrings`, `.strings`, SwiftUI literals).
   - Account creation → in-app deletion exists; third-party login → Sign in with Apple; IAP →
     Restore Purchases button and the product ids equal App Store Connect's.
   - A rating request (`AppStore.requestReview` / `SKStoreReviewController`) after a real
     success, once — not a blocker, but a launch without one is a missed loop; say so.
   - Debug hooks from `/app-store:capture` sit inside `#if DEBUG`.
6. **iPhone Duo compatibility** (owner rule — every app). Apple: from the iOS 27.1 SDK apps
   fill the whole Duo display, toolbars and tab bars stand vertical under the status bar, and
   a fold resizes the app mid-session; layouts built on device assumptions stretch, clip or
   misplace content. Each item is a stop:
   - **No screen-size or device assumptions** —
     `grep -rnE 'UIScreen\.main|UIWindow\(frame|UIDevice\.current\.orientation|statusBarOrientation|interfaceOrientation|userInterfaceIdiom|horizontalSizeClass *== *\.regular|bounds\.(width|height) *== *[0-9]' --include='*.swift'`.
     Every hit is replaced as Apple prescribes: view/window bounds (`GeometryReader`,
     `onGeometryChange`) instead of `UIScreen.main`; width vs height of the view instead of
     orientation; size classes or available space instead of idiom; `UIWindow(windowScene:)`;
     `traitCollection.displayScale` / `@Environment(\.displayScale)`. A hit that is not layout
     (e.g. a haptics check) gets a one-line comment saying why it stays.
   - **No `UIRequiresFullScreen`** and no portrait-only lock that keeps the inner display
     letterboxed: `UISupportedInterfaceOrientations` allows every orientation the iPad layout
     allows.
   - Size-dependent work lives where it re-runs on resize (`viewDidLayoutSubviews`,
     `viewWillTransition(to:with:)`, SwiftUI geometry), so fold/unfold keeps state and layout.
   - Xcode 27.1+ ships an agent skill for this: `xcrun agent skills export` then "get my app
     ready for iPhone Duo" — run it when the grep finds anything; it finds most issues, not all.
   - **Run it**: the Release build on the `AppStore Duo` Simulator, closed (outer display) and
     open (inner) — `simctl io … screenshot --display=<id>` for each; open the images. The
     inner display must show the regular-width layout filling the screen (no phone column with
     empty sides); the outer must keep every control clear of the vertical status bar. Toggle
     open/closed once mid-game in Device Hub: same screen, same state after the resize.
   - The version has an **iPhone Duo** set (`asc screenshots list` shows `APP_IPHONE_DUO`);
     missing → `/app-store:capture <app> --device duo-outer --device duo-inner`, then enhance
     and connect.
7. **Release smoke test**: build Release for the Simulator
   (`xcodebuild -configuration Release -destination 'platform=iOS Simulator,name=…'`), install,
   walk the main flow as a brand-new user, decline every permission prompt (features must stay
   reachable with a way to enable them), and on iPad if supported (iPadOS 26 windows the app —
   check nothing hides under the window controls). Backend reachable from the reviewer's
   network (no VPN-only, no IP allowlist).

## Step 2 — Archive

```sh
xcodebuild archive -scheme <scheme> -configuration Release \
  -destination 'generic/platform=iOS' -archivePath build/<App>.xcarchive \
  -allowProvisioningUpdates \
  -authenticationKeyPath <p8> -authenticationKeyID <key id> -authenticationKeyIssuerID <issuer>
```

## Step 3 — Upload

`build/ExportOptions.plist` (write once; `build/` is ignored):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>method</key><string>app-store-connect</string>
  <key>destination</key><string>upload</string>
  <key>teamID</key><string>TEAMID</string>
  <key>signingStyle</key><string>automatic</string>
  <key>uploadSymbols</key><true/>
  <key>manageAppVersionAndBuildNumber</key><false/>
</dict></plist>
```

```sh
xcodebuild -exportArchive -archivePath build/<App>.xcarchive \
  -exportOptionsPlist build/ExportOptions.plist -exportPath build/export \
  -allowProvisioningUpdates \
  -authenticationKeyPath <p8> -authenticationKeyID <key id> -authenticationKeyIssuerID <issuer>
```

Alternatives when that path fails: `destination` = `export`, then
`asc builds upload --app <APP_ID> --ipa build/export/<App>.ipa`, or
`xcrun altool --upload-app -f <ipa> -t ios --api-key <id> --api-issuer <issuer>` (altool reads
the key only from `~/.appstoreconnect/private_keys/`). Report upload errors verbatim.

## Step 4 — Processing and TestFlight

1. Wait for the build: `asc builds list --app <APP_ID> --version <x.y.z> --output table` until
   the new build number shows `VALID` (5–30 min). `INVALID` or an Apple email with an
   ITMS code: report the code and the fix (missing purpose string → Info.plist; ITMS-91053 →
   privacy manifest reason; ITMS-90717 → icon alpha), bump the build, back to Step 2.
2. Encryption: answered by the Info.plist key. If App Store Connect still asks, answer from
   `connect.md`.
3. Internal testing: add the build to `apple.testflight_group` from `publisher.yml`
   (`asc testflight groups list`, then the add command `asc testflight --help` shows). Never
   create a group or add testers the owner did not name. External groups need Beta App
   Review — only when asked.
4. `--testflight`: stop here and report.

## Step 5 — Attach and validate

```sh
asc release stage --app <APP_ID> --version <x.y.z> --build-id <BUILD_ID> \
  --metadata-dir docs/store/<app>/appstore/metadata --dry-run --output table
# plan matches → same command with --confirm
asc validate --app <APP_ID> --version <x.y.z> --platform IOS --output table
asc review doctor --app <APP_ID> --version <x.y.z> --platform IOS --output table
```

Update of a live app: `--copy-metadata-from <previous>` when the text did not change; What's
New for every locale is required. Every blocker is fixed through the command that owns it
(`/app-store:connect --only …`, `/app-store:listing --notes`) and validation re-run. Without
`asc`: Chrome → version page → Build → **+** → select, Save, and read the page's warnings.

## Step 6 — First IAPs / subscriptions (`--products`)

When `connect.md` lists products not yet approved, they must ride with this version:

- Subscriptions: `asc review submit … --subscription-group-id <id>` /
  `--subscription-id <id>` (Step 7) adds them.
- One-time IAPs: the version page no longer has an IAP section (App Store Connect, Dec 2026)
  and `asc review submit` sends the version alone. Build the submission by hand instead:
  `asc review submissions-create --app <APP_ID> --platform IOS` →
  `asc review items add --submission <SUB> --item-type appStoreVersions --item-id <VERSION_ID>` →
  `asc review items add --submission <SUB> --item-type inAppPurchaseVersions --item-id <IAP_VERSION_ID>`
  (`asc iap versions list --iap-id <IAP_ID>`) → `asc review items list --submission <SUB>` →
  (`items add` and `submissions-submit` have no `--dry-run`: `asc validate` with 0 blocking is
  the dry run; an item Apple refuses is reported and nothing is added) →
  `asc review submissions-submit --id <SUB> --confirm`. One submission: a draft that already
  exists is continued, never a second one created.
- Check every product reads **Ready to Submit** with a review screenshot first
  (`asc validate iap --app <APP_ID>`, `asc validate subscriptions --app <APP_ID>`).

## Step 7 — Submit

Unless `--no-review`:

```sh
asc review submit --app <APP_ID> --version <x.y.z> --build-number <n> --dry-run --output table
asc review submit --app <APP_ID> --version <x.y.z> --build-number <n> --confirm
```

Without `asc`: Chrome → version page → **Add for Review** → **Submit to App Review**.
Release option and phased release are read back from the version page first: Manual for
1.0 (from `connect.md`), phased for updates when asked.

Then `asc review status --app <APP_ID>` must read **Waiting for Review** (it may show Ready
for Review for a few minutes).

**Adding the version to a submission is the real gate** — Apple checks there what
`asc validate` does not, and lists every problem at once ("Associated errors"). Seen on a
first submission (2026-12-21), each with its fix:
- `A screenshot … is required … WATCH_SERIES_*` — the app ships a Watch app → `watch` slot in
  `/app-store:capture`, upload as `APP_WATCH_SERIES_10` (416×496) or `APP_WATCH_ULTRA`.
- `build is missing com.apple.developer.game-center key` although the iPhone app has it —
  **every** executable in the build is checked: add the entitlement to the Watch app (and any
  other app target) too, bump the build, re-archive. Confirm on Apple's side with
  `asc build-bundles list --build-id <id>` (entitlements per executable).
- `Achievement Localization … missing … Achievement Image` — every achievement needs an
  image (512×512 or 1024×1024) in **every** localization, not only the first.
Fix all of them, then add the version again.

## Step 8 — Report and record

Version, build, upload path, processing result, TestFlight group, products attached,
submission id and status, release option. Append one line to `docs/progress-report.md` (if
the project keeps one) and to `docs/store/<app>/appstore/review-history.md` (date, version,
build, "submitted"). What happens next: a plain first review usually takes about 1–2 days;
a first submission from a new account often gets "Guideline 2.1 – Information Needed"
(answer with `/app-store:review <app>`); follow with `/app-store:review <app>` for status.
