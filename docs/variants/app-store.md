# App Store — screenshots, listing, App Store Connect and App Review for an iOS app

> **Kenapa berkas ini tidak ada di dalam `variants/<nama>/`?** Claude Code memperlakukan
> **setiap** `.md` di folder command sebagai sebuah command — sebuah `README.md` di sana akan
> muncul sebagai `/<nama>:README` di daftar skill. Dokumentasi varian karena itu hidup di
> `docs/variants/`. Jangan dipindahkan kembali.

The iOS counterpart of the [Play Store variant](play-store.md). It takes one app target of an
Xcode project (XcodeGen `project.yml` or a plain `.xcodeproj`) and produces everything App
Store Connect asks for, then carries the build through TestFlight and App Review.

Two engines, chosen per step:

- **[`asc`](https://github.com/rorkai/App-Store-Connect-CLI)** — the App Store Connect CLI on the
  official API with a team key. Metadata, screenshots, builds, validation, submission and
  review status go through it: deterministic, `--dry-run` first, read back after.
- **Claude in Chrome**, in the browser where you are signed in, for what the public API
  cannot do: creating the app record, App Privacy (and its Publish), messages from App
  Review, and account pages. Without `asc`, every step falls back to Chrome.

## Commands

| Command | What it does |
|---|---|
| `/app-store:doctor` | Xcode 26+, Simulator runtime and store-size Simulators, XcodeGen, `asc`, the API key file (exists, outside the repo — never opened), Node + Playwright, and the project's team, ids, versions, deployment target. Read-only; `--fix` for project-local fixes. |
| `/app-store:signing <app>` | Team, bundle id, capabilities (code ↔ entitlements ↔ App ID), automatic signing through the API key, `ITSAppUsesNonExemptEncryption`, privacy-manifest basics; proves the Release export signs `Apple Distribution` with an App Store profile. |
| `/app-store:admob <app>` | AdMob iOS app + one unit per format the code loads; ids in the git-ignored `Config.xcconfig`; `GADApplicationIdentifier`, `SKAdNetworkItems`, ATT and UMP before any ad; `app-ads.txt` + the Marketing URL AdMob verifies the app by; `--gdpr` messages. |
| `/app-store:capture <app>` | Simulator captures per locale at native store sizes — iPhone 6.3" (required), 6.9", iPhone Duo outer + inner (every app), iPad 13", Apple Watch (with a Watch app), plus landscape UI for the header/search assets — with Apple's clean status bar; screens reached by deep link, DEBUG launch argument or UI test; every capture looked at. |
| `/app-store:enhance <app>` | Framed, captioned screenshots at exact slot sizes, JPEG without alpha. Shares `docs/store/_tools/render.mjs` and `theme.yml` with `/play-store:enhance`, so both stores look like one product. |
| `/app-store:keywords <app>` | LazyASO's method on App Store data: demand from App Store search hints, holders from the iTunes Search API, odds, go/maybe/skip/long-tail; drafts name, subtitle and the 100-byte keywords field. Python standard library, no account. |
| `/app-store:listing <app>` | Metadata per locale in `asc`'s layout, budgets checked by script, URLs checked, `PrivacyInfo.xcprivacy` completed, and `connect.md`: age rating (incl. the 2026 questions), App Privacy, pricing, IAPs, export compliance, EU DSA, review contact and notes answering Apple's usual 2.1 questions up front. |
| `/app-store:connect <app>` | App Store Connect from that answer sheet: record, App Information, age rating, App Privacy **published**, pricing and availability, IAPs, version page. Stops before builds and submission. |
| `/app-store:release <app>` | Preflight (versions, manifest, purpose strings, banned words, new-user smoke test, iPad window), archive, upload, processing, TestFlight internal, attach the build and first IAPs, `asc validate`, **Submit for Review** — running it is the go-ahead. |
| `/app-store:review <app>` | Reads the real status, plans fixes per guideline (metadata vs new build), drafts replies; `--send` sends and resubmits, `--expedite` drafts the request, `--release` releases an approved Manual version. |
| `/app-store:ship <app>` | All of the above in order, stopping only where the owner must act. |
| `/app-store:aso <app>` | Read-only audit: indexed fields, keyword bytes, policy risk, locales, screenshots, rating prompt; competitors via the iTunes lookup API. |

## Pipeline

```
/app-store:ship Retrova               # or step by step:
/app-store:doctor
/app-store:signing Retrova
/app-store:keywords Retrova --names    # -> docs/store/Retrova/appstore/keywords.<date>.<cc>.md
/app-store:listing Retrova             # -> appstore/metadata/{app-info,version/<v>}/<locale>.json + connect.md
/app-store:capture Retrova             # -> appstore/raw/<slot>/<locale>/NN-id.png
/app-store:enhance Retrova             # -> appstore/out/<slot>/<locale>/NN-id.jpg
/app-store:listing Retrova             # copies out/ into appstore/screenshots/
/app-store:connect Retrova
/app-store:release Retrova --testflight
/app-store:release Retrova
/app-store:review Retrova              # status, replies, then --release on approval
/app-store:aso Retrova
```

## What the machine needs

| Tool | Required by | Notes |
|---|---|---|
| macOS + **Xcode 26+** | capture, signing, release | App Store Connect refuses older SDKs since 28 Apr 2026; deployment target iOS 13+ since 9 Sep 2026. Expect Xcode 27 / iOS 15+ from April 2027. |
| iOS Simulator runtime + iPhone 17 / 17 Pro Max + iPad Pro 13-inch | capture | `doctor --fix` creates the Simulators. |
| XcodeGen | projects with `project.yml` | `brew install xcodegen` |
| App Store Connect API key (`.p8`, App Manager) | signing, release, connect | Account Holder or Admin creates it once; kept outside the repo. |
| `asc` | connect, release, review (recommended) | `brew install asc`; without it the same steps run through Chrome. |
| Node 18+ + Playwright | enhance | project-local, `doctor --fix`. |
| Python 3 | keywords, listing, aso | standard library only. |

## App Store asset specs the commands target

| Asset | Spec |
|---|---|
| iPhone screenshots | Required: **6.3" Dynamic Island medium, 1206×2622** (or 1179×2556). Optional 6.9": 1320×2868 / 1290×2796 / 1260×2736. 1–10 per slot per locale, PNG/JPEG, **no alpha**. |
| iPad screenshots | Required if the app runs on iPad: **13", 2064×2752** (or 2048×2732). |
| iPhone Duo | One `APP_IPHONE_DUO` set: outer 1398×2034, inner 2853×2007 landscape (2007×2853 portrait also accepted). Apple: required from April 2027 for apps built with the iOS 27.1 SDK; **this plugin: every app, from its first submission**, with a Duo compatibility gate in `/app-store:release`. Earns the "Made for iPhone Duo" badge. |
| Apple Watch | Required when the app ships a Watch app: 416×496 (Series 10/11 46mm) or 422×514 (Ultra). |
| Header / search results (iOS 27+) | Header 21:9 3840×1646 PNG (safe 1646×661 at 1097,493) · search 3:2 3840×2560 PNG/JPEG (safe 2168×1030 at 836,765) · or one universal 16:9 5244×2950 PNG (safe 1402×962 at 1921,660). No alpha; short localized text only; 4+ content. |
| App icon | 1024×1024 PNG in the asset catalog, no alpha (optionally a layered Icon Composer `.icon`). |
| App preview video | Optional, 15–30 s, per slot. |
| Text | Name 30 · Subtitle 30 · Keywords 100 bytes · Promotional text 170 · Description 4,000 · What's New 4,000 · Review notes 4,000. |

Sizes come from Apple's Screenshot specifications page; App Store Connect's version page is
the final word on which slots are required for an app.

## Document layout

```
docs/store/<app>/
  theme.yml                   <- shared with /play-store:enhance when an Android twin exists
  appstore/
    screens.yml               <- which screens to capture and how to reach them
    captions.<locale>.yml     <- headline (+ highlight) per screen, per language
    theme.yml                 <- optional App Store-only overrides
    raw/<slot>/<locale>/      <- untouched Simulator PNGs (with alpha)
    out/<slot>/<locale>/      <- final JPEGs at exact slot sizes
    screenshots/<locale>/<slot>/  <- what gets uploaded
    metadata/app-info/<locale>.json
    metadata/version/<version>/<locale>.json
    listing.md                <- human-readable copy + keyword rationale
    connect.md                <- App Store Connect answer sheet + decisions + readiness
    keywords.<date>.<cc>.md   <- /app-store:keywords reports
    aso.<date>.md             <- /app-store:aso reports
    review-history.md         <- every status and Apple message, dated
    replies/<date>.md         <- drafted replies to App Review
docs/store/_tools/            <- render.mjs, templates (shared), appstore_odds.py
```

## Prior art

Read while designing this variant (December 2026), with what was taken from each:

- [rorkai/app-store-connect-cli-skills](https://github.com/rorkai/app-store-connect-cli-skills)
  — the `asc` skill set: dry-run before `--confirm`, `asc validate` / `review doctor` as the
  readiness gate, one review submission per version, web-session work kept separate.
- [davit-khaburdzania/app-store-review-skill](https://github.com/davit-khaburdzania/app-store-review-skill)
  and [templetongroup/app-store-review](https://github.com/templetongroup/app-store-review) —
  first-hand review lessons: read App Store Connect before trusting notes, answer the 2.1
  questions in the notes up front, reviewers test on iPad and decline every prompt, App
  Privacy needs Publish, Paid Apps Agreement or wrong product ids mean an empty paywall, ask
  for ratings from day one.
- [allexp1/app-store-kit](https://github.com/allexp1/app-store-kit) — screenshot slots read
  from Apple's page (6.3" required, Simulator PNGs carry alpha), iPhone Duo from April 2027.
- [ZestfulPulse/ios-app-store-submit](https://github.com/ZestfulPulse/ios-app-store-submit),
  [artbyjazi/app-store-approval](https://github.com/artbyjazi/app-store-approval) — pre-submit
  rejection-risk checks folded into `/app-store:release` Step 1.
- [adamlyttleapps/claude-skill-aso-appstore-screenshots](https://github.com/adamlyttleapps/claude-skill-aso-appstore-screenshots),
  [appeeky/aso-skills](https://github.com/appeeky/aso-skills) — ASO and screenshot practice;
  here the render pipeline stays shared with `/play-store:enhance` instead.
