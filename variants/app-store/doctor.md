---
description: Check that every tool the App Store commands need is installed — Xcode 26+, Simulator runtimes, XcodeGen, asc, the API key, Node + Playwright (read-only)
allowed-tools: Read, Glob, Grep, Bash(echo*), Bash(which*), Bash(ls*), Bash(test*), Bash(uname*), Bash(date*), Bash(sw_vers*), Bash(xcodebuild -version*), Bash(xcodebuild -list*), Bash(xcode-select -p*), Bash(xcrun simctl list*), Bash(xcodegen --version*), Bash(asc --version*), Bash(asc auth status*), Bash(node*), Bash(npm*), Bash(npx*), Bash(fastlane*), Bash(python3 --version*), Bash(cat*), Bash(find*), Bash(git check-ignore*)
---

# Doctor — dependency check for the App Store commands

Run this before any other `/app-store:*` command. It verifies the machine and the project
and prints the exact install command for whatever is missing. macOS only: Apple ships the
iOS toolchain for nothing else.

## Arguments

| Argument | Meaning |
|---|---|
| empty | Full check: system + project + Simulators + App Store Connect access. |
| `--system` | Only machine-level tools. |
| `--project` | Only the project checks. |
| `--fix` | After the report, offer the **safe, project-local** fixes (see "Fixes"). Never runs a system installer. |

## Absolute rules

- **Read-only by default.** No installs, writes or env changes without `--fix`.
- **Never read, print or copy a `.p8` key.** Test that the file exists; that is all.
- **Never guess a version.** Run the tool; a tool that does not run is MISSING.
- **Never run `brew`, `xcodes`, `softwareupdate` or `xcodebuild -downloadPlatform`.** Print
  the command for the owner.
- One failing check does not stop the others. Report once at the end.
- `uname -s` must be `Darwin`; otherwise stop with "the App Store commands need a Mac".
- Run `date +%Y-%m-%d` for the date in the header.

## Step 1 — Publisher settings

Read `~/.claude/mock-first/publisher.yml` (shared with the Android variants). The App Store
commands use an `apple:` block; missing keys are WARN, not MISSING:

```yaml
apple:
  team_id: ABCDE12345                     # 10 characters, Membership details page
  seller: Example Studio                  # the seller name shown on the App Store
  asc_key_id: XXXXXXXXXX                  # App Store Connect API key (App Manager role)
  asc_issuer_id: 00000000-0000-0000-0000-000000000000
  asc_key_path: ~/.appstoreconnect/private_keys/AuthKey_XXXXXXXXXX.p8   # path only, never the key
  support_url: https://example.com/support/
  marketing_url: https://example.com      # developer website; its domain serves /app-ads.txt (AdMob)
  privacy_url: https://example.com/apps/{slug}/privacy-policy/
  review_contact: { first: Ana, last: Example, phone: "+62 812 0000 0000", email: review@example.com }
  copyright: "{year} Example Studio"
  dsa: trader                             # trader | non-trader (EU Digital Services Act)
  testflight_group: Internal              # existing internal TestFlight group
```

## Step 2 — System tools

| # | Tool | How to check | Pass condition |
|---|---|---|---|
| S1 | macOS | `sw_vers -productVersion` | runs |
| S2 | Xcode | `xcodebuild -version` | **Xcode 26 or later** — App Store Connect has refused builds from older SDKs since 28 Apr 2026. From April 2027 the floor is expected to become Xcode 27 / iOS 27 SDK; say so when the date is past 2027-03. |
| S3 | Active developer dir | `xcode-select -p` | points inside `Xcode*.app`, not `/Library/Developer/CommandLineTools` (that has no `simctl`, no SDKs) |
| S4 | iOS Simulator runtime | `xcrun simctl list runtimes` | an iOS runtime matching the Xcode major version |
| S5 | Store-size Simulators | `xcrun simctl list devicetypes` | one iPhone **6.9"** (iPhone 17 Pro Max / 16 Pro Max / 16 Plus), one **6.3"** (iPhone 17 / 17 Pro / 16 Pro), one **iPad 13"** (iPad Pro 13-inch (M5/M4) or iPad Air 13-inch), **iPhone Duo** (device type `iPhone-Duo` **and** its own runtime — `xcrun simctl list runtimes -j`, the iOS runtime whose `supportedDeviceTypes` has "iPhone Duo"; required for every app, owner rule), and an **Apple Watch** type + a **watchOS runtime** when the project has a watchOS target. WARN when only the type exists and no device was created — `/app-store:capture` creates it. MISSING runtime → print `xcodebuild -downloadPlatform iOS` / `watchOS` for the owner. |
| S6 | Python 3 | `python3 --version` | 3.9+ (`/app-store:keywords`, `/app-store:listing` budget checks) |
| S7 | Node.js + npm | `node --version`, `npm --version` | Node 18+ (`/app-store:enhance`) |

### Optional

| # | Tool | How to check | Needed by |
|---|---|---|---|
| O1 | XcodeGen | `xcodegen --version` | projects with a `project.yml` (required there, see P2) |
| O2 | asc | `asc --version` | metadata push, build upload, validate, submit, review status. Without it the same steps run through `xcodebuild` + Chrome. Recommended. |
| O3 | fastlane | `fastlane --version` | only if the project already uses `fastlane deliver` |

## Step 3 — App Store Connect access

| # | Check | How | Pass condition |
|---|---|---|---|
| A1 | API key file | `test -s <apple.asc_key_path>` (expand `~`) | exists and is not empty. **Do not open it.** |
| A2 | Key outside the repo | the path is not inside the project; `git check-ignore` if it is | outside, or ignored. A key inside a tracked folder is a stop. |
| A3 | asc auth (if O2) | `asc auth status --validate` | `valid`. Failed often means the Program License Agreement needs re-accepting in the developer account — owner action. |

## Step 4 — Project (skip with `--system`)

| # | Check | How | Pass condition |
|---|---|---|---|
| P1 | Project shape | `project.yml`, `*.xcodeproj`, `*.xcworkspace`, `Package.swift` | at least one. Record which. |
| P2 | Generator | `project.yml` present → XcodeGen needed (O1); `.xcodeproj` must be git-ignored or regenerated before every archive | OK / WARN |
| P3 | App targets | `xcodebuild -list -json` (after `xcodegen generate` only with `--fix`) or read `project.yml` `targets:` with `type: application` | list: target, bundle id, `MARKETING_VERSION`, `CURRENT_PROJECT_VERSION`, deployment target |
| P4 | Deployment target | from P3 | **iOS 13+** (enforced at upload since 9 Sep 2026). WARN below iOS 15: expected floor from April 2027. |
| P5 | Team | `DEVELOPMENT_TEAM` in `project.yml` / `*.xcconfig` / `Config.xcconfig` | set, or `apple.team_id` in publisher.yml. A Personal Team (free Apple ID) cannot upload. |
| P6 | Secrets file ignored | `Config.xcconfig` (or any xcconfig holding ids) → `git check-ignore` | ignored |
| P7 | Playwright | `node_modules/playwright*/package.json`, a `chromium-*` folder under `~/Library/Caches/ms-playwright` | present (only `/app-store:enhance` needs it) |
| P8 | Store folder | `docs/store/<app>/` | informational |

## Step 5 — Report

```
App Store doctor — macOS 26.2, <date>

System
  ✅ S2  Xcode           26.2 (17C52)
  ✅ S4  iOS runtime     iOS 26.2
  ⚠️ S5  Simulators      iPhone 17 Pro Max ✓  iPhone 17 Pro ✓  iPad Pro 13-inch (M5) — type only, capture will create it
Optional
  ✅ O1  XcodeGen        2.44.1
  ❌ O2  asc             not found
App Store Connect
  ✅ A1  API key         ~/.appstoreconnect/private_keys/AuthKey_ABC123.p8 (exists)
Project  (retrova-ios)
  ✅ P3  Retrova         com.gookkis.retrova  1.0 (1)  iOS 16.0
  ✅ P5  Team            ABCDE12345 (Config.xcconfig)

Result: 0 required missing, 2 warnings.
Ready for:  /app-store:capture  /app-store:keywords  /app-store:listing  /app-store:release
Blocked:    /app-store:enhance (needs P7)
```

| Command | Requires |
|---|---|
| `/app-store:capture` | S2, S3, S4 (and O1 when P2 says so) |
| `/app-store:enhance` | S7, P7 |
| `/app-store:keywords`, `/app-store:aso` | S6 |
| `/app-store:listing` | S6 |
| `/app-store:signing`, `/app-store:release` | S2, S3, A1, P5 |
| `/app-store:connect` | Chrome signed in to App Store Connect (checked there) |

## Step 6 — Fix instructions (printed, never run)

- **Xcode 26+**: Mac App Store → Xcode, or `brew install xcodes && xcodes install --latest`;
  then `sudo xcode-select -s /Applications/Xcode.app` and open Xcode once to install components.
- **iOS runtime**: `xcodebuild -downloadPlatform iOS`.
- **XcodeGen**: `brew install xcodegen`.
- **asc**: `brew install asc`, then `asc auth login --name default --key-id <id> --issuer-id <issuer> --private-key <path>`
  (or set `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_PRIVATE_KEY_PATH`). Check flags with `asc auth login --help`.
- **API key**: App Store Connect → Users and Access → Integrations → App Store Connect API →
  Team Keys → **+**, role **App Manager**. Download the `.p8` once (Apple never offers it again),
  move it to `~/.appstoreconnect/private_keys/`, `chmod 600` it, and put Key ID + Issuer ID
  into `publisher.yml`. Only the Account Holder or an Admin can create a key.
- **Node**: `brew install node`.

## Fixes (`--fix` only)

Each after showing the command and asking:

1. P7 → `npm init -y` in `docs/store/` (if no `package.json`), `npm install -D playwright`,
   `npx playwright install chromium`.
2. P3 with a `project.yml` → `xcodegen generate` (regenerates the git-ignored project).
3. S5 → `xcrun simctl create "<name>" "<device type id>" "<runtime id>"` for each missing store size.

Everything else stays printed instructions.
