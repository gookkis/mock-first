---
description: Wire the app for App Store distribution — team, bundle ID and capabilities, automatic signing through the App Store Connect API key, encryption and privacy-manifest basics — and prove a Release archive signs with an Apple Distribution identity
allowed-tools: Read, Edit, Write, Glob, Grep, Bash(date*), Bash(cat*), Bash(ls*), Bash(mkdir*), Bash(grep*), Bash(git check-ignore*), Bash(xcodegen*), Bash(xcodebuild*), Bash(codesign*), Bash(security find-identity*), Bash(plutil*), Bash(/usr/libexec/PlistBuddy*), Bash(asc bundle-ids*), Bash(asc certificates list*), Bash(asc profiles list*), Bash(find*)
---

# Signing — team, bundle ID, automatic signing, verified archive

On iOS there is no upload key to make: Apple issues the **Apple Distribution** certificate
and an **App Store** provisioning profile. With the App Store Connect API key, `xcodebuild`
creates and renews both itself (`-allowProvisioningUpdates`). What can still go wrong — and
is cheapest to catch here — is the team, the bundle ID, a capability the App ID lacks, or a
build that quietly signs with a development identity.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. App target name, or the project folder for a one-app repo. |
| `--verify` | Only Step 5. Changes nothing. |
| `--manual` | The project uses manual signing (an existing team practice). Check it, do not convert it. |

## Absolute rules

- **Never change the bundle ID of an app that already has an App Store Connect record.**
  It would be a different app. Check with `asc apps list --bundle-id <id>` or ask.
- **Secrets never enter git.** Team ID and App Store ID go in a git-ignored
  `Config.xcconfig` (pattern: `Base.xcconfig` includes `#include? "Config.xcconfig"`, and a
  committed `Config.example.xcconfig` documents the keys). Key ID, Issuer ID and the `.p8`
  path live in `publisher.yml` or the environment — never in the repo.
- **Never revoke a certificate.** Revoking breaks every other app and machine using it.
  When the account has hit the certificate limit, list them and let the owner choose.
- **Never print or open the `.p8`.**
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Inputs

1. `publisher.yml` `apple:` block (schema in `/app-store:doctor`). Missing `team_id` → ask once.
2. The target from `project.yml` / `xcodebuild -list -json`: bundle id
   (`PRODUCT_BUNDLE_IDENTIFIER`), entitlements file, `Info.plist` (generated or file),
   capabilities in use.

## Step 2 — Build settings

For the app target (and every extension/widget target embedded in it):

| Setting | Value |
|---|---|
| `DEVELOPMENT_TEAM` | `apple.team_id`, via `$(DEVELOPMENT_TEAM)` from `Config.xcconfig` |
| `CODE_SIGN_STYLE` | `Automatic` (unless `--manual`) |
| `CODE_SIGN_IDENTITY` | unset, or `Apple Development` — automatic signing swaps in Apple Distribution on export. Never hard-code `iPhone Distribution` with Automatic. |
| `PRODUCT_BUNDLE_IDENTIFIER` | the app's id; extensions `<app id>.<suffix>` |
| `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` | present on every target and equal across app + extensions (mismatch = upload warning ITMS-90473) |
| `ENABLE_BITCODE` | absent (removed from the toolchain) |

In an XcodeGen project change `project.yml` / the xcconfigs, never the generated
`.xcodeproj`; then `xcodegen generate`.

## Step 3 — Bundle ID and capabilities

1. Capabilities the code needs: read the entitlements file and grep for their APIs —
   Push (`registerForRemoteNotifications`), iCloud / CloudKit, App Groups
   (`containerURL(forSecurityApplicationGroupIdentifier:`), Sign in with Apple
   (`ASAuthorizationAppleIDProvider`), In-App Purchase (StoreKit — no entitlement needed now),
   App Attest (`DCAppAttestService`), Associated Domains, HealthKit, Push to Talk…
2. Each must be in the entitlements file **and** enabled on the App ID. Automatic signing
   enables most of them on the first archive; App Groups and iCloud containers must exist
   first. With `asc`: `asc bundle-ids list --identifier <id>`, `asc bundle-ids create …`
   when absent. Otherwise the owner enables them at developer.apple.com → Identifiers.
3. An entitlement with no matching code is removed (an unused Push entitlement draws an
   App Review question).

## Step 4 — Info.plist and manifest basics

Fix here, because each one otherwise costs an upload round trip:

- `ITSAppUsesNonExemptEncryption = NO` when the app only uses HTTPS / Apple crypto (almost
  always). Then TestFlight and review never stop on "Missing Compliance".
- `CFBundleDisplayName` set; `UILaunchScreen` (or a launch storyboard) present.
- iPad support (`TARGETED_DEVICE_FAMILY` contains 2) without `UIRequiresFullScreen` needs all
  four `UISupportedInterfaceOrientations~ipad` (ITMS-90474).
- App icon: `AppIcon` with one **1024×1024 PNG without alpha** (`sips -g hasAlpha`).
- `PrivacyInfo.xcprivacy` in the app target, declaring every Required Reason API the code
  uses (UserDefaults → `CA92.1`, file timestamps → `C617.1`, system boot time → `35F9.1`,
  disk space → `E174.1`) — a missing entry comes back as ITMS-91053 after upload.
  `/app-store:listing` Step 5 fills its data-collection part.

## Step 5 — Verify

1. `xcodegen generate` when there is a `project.yml`.
2. Archive (as `/app-store:release` Step 2 does), with the key flags:
   `xcodebuild archive -scheme <scheme> -configuration Release -destination 'generic/platform=iOS'
   -archivePath build/<app>.xcarchive -allowProvisioningUpdates
   -authenticationKeyPath <p8> -authenticationKeyID <id> -authenticationKeyIssuerID <issuer>`.
3. Export locally (ExportOptions with `destination` = `export`, see `/app-store:release`) and
   check the app inside the `.ipa` / export folder:
   - `codesign -dvv <App>.app 2>&1 | grep Authority` → first line `Apple Distribution: <seller> (<team>)`;
   - `security cms -D -i <App>.app/embedded.mobileprovision` → `ProvisionsAllDevices` absent,
     no `ProvisionedDevices` (an ad-hoc or development profile has devices), `TeamIdentifier` = team;
   - entitlements: `codesign -d --entitlements :- <App>.app` match Step 3, `get-task-allow` false.
4. Errors to stop on and explain: "No Accounts" / "No profiles for …" (key lacks access or
   the bundle id is registered in another team), "maximum number of certificates" (owner
   chooses one to revoke), "Personal development teams … do not support" (free team).

## Step 6 — Report

Team, bundle ids (app + extensions), capabilities (code ↔ entitlements ↔ App ID), signing
identity of the export, profile type, encryption flag, privacy manifest present (yes/no),
archive path. Next: `/app-store:listing <app>` (or `/app-store:release <app>` for an update).
