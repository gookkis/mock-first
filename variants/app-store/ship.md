---
description: After the owner has tried and approved the iOS app, run the whole App Store pipeline in order — signing, privacy page, AdMob, keywords, listing, iPhone, iPhone Duo, iPad and Watch captures, screenshots and header/search-results assets, App Store Connect setup, upload, TestFlight, Submit for Review — stopping only where the owner must act
allowed-tools: all
---

# Ship — Xcode project to "Waiting for Review", in one pass

The store half of a new iOS app, after the owner said the app is good. Each step is its own
command; this one fixes the order, carries the state between them, and keeps going without
asking — invoking `/app-store:ship` is the owner's approval for every step below, including
the upload and **Submit for Review** in `/app-store:release`. It does not release an approved
version to the public (`/app-store:review <app> --release` does, on purpose). Updates to a
live app use `/app-store:release` directly.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--from <step>` | Resume at `signing`, `privacy`, `admob`, `keywords`, `listing`, `capture`, `enhance`, `connect`, `release`. Default: the first step whose output is missing. |
| `--until <step>` | Stop after that step. |
| `--testflight` | Passed to `/app-store:release`: stop at TestFlight, no submission. |
| `--ask` | Each sub-command asks where it would ask. |

## Rules

- Autonomy as in `/play-store:ship` when that variant is installed, else: recommended options,
  and every decision recorded in `docs/store/<app>/appstore/connect.md` under "Decisions
  taken without asking".
- **Owner-only stops** — explain, give the exact action, continue with whatever does not depend on it:
  - Apple Developer Program membership, agreements, bank, tax, **EU DSA trader status**
    (App Store Connect → Business). Only the Account Holder can do these.
  - Creating the App Store Connect API key (Account Holder / Admin) — `/app-store:doctor` prints how.
  - Chrome not signed in to App Store Connect / AdMob, or signed in to the wrong team. Never sign in.
  - App Privacy Publish refused for the signed-in role.
  - Questions with legal weight the code cannot answer (regulated industry, third-party
    content rights, age-rating edge cases): ask once with the recommended answer.
  - A git push the permission system denies: print the exact command.
- Run `/app-store:doctor` first.

## Order

| # | Step | Command | Done when |
|---|---|---|---|
| 1 | Signing | `/app-store:signing <app>` | Release export signed `Apple Distribution`, App Store profile, capabilities match |
| 2 | Privacy page | `/portfolio:privacy <app>` when the publisher's site is the portfolio site, else the owner's page | `apple.privacy_url` and the support URL return **200** with the app's title |
| 3 | AdMob | `/app-store:admob <app> --gdpr` | real ids in the Release Info.plist; ATT + UMP before ads; `app-ads.txt` answers 200 and `marketingUrl` is set for every locale. Skip when no ads |
| 4 | Keywords | `/app-store:keywords <app> --names` | a report per storefront; name/subtitle/keywords drafted |
| 5 | Listing + answer sheet | `/app-store:listing <app>` | metadata within budget per locale; `connect.md`; privacy manifest complete |
| 6 | Captures | `/app-store:capture <app>` | `raw/iphone63`, `raw/iphone69`, `raw/duo-outer` + `raw/duo-inner` (always — every app ships Duo-ready), `raw/ipad13` (if iPad), `raw/watch` (if a Watch app), `raw/creative` per locale, every image looked at |
| 7 | Screenshots | `/app-store:enhance <app>` then re-run `/app-store:listing <app>` to copy them | exact sizes, no alpha, captions match screens; header + search-results PNGs with key art inside the safe area |
| 8 | App Store Connect | `/app-store:connect <app>` | record, App Information, age rating, App Privacy **published**, pricing, IAPs Ready to Submit, version page; `asc validate` blocks only on the build |
| 9 | Release | `/app-store:release <app>` (`--testflight` passes through) | build VALID, in TestFlight internal, attached with first IAPs, **Waiting for Review** |
| 10 | Record | — | commit store docs and metadata (no `.p8`, no `Config.xcconfig`, no `build/`) after a secret scan; push per `publisher.yml` `git`; progress notes updated |

Rebuild after step 3 — a build made before the AdMob ids carries test ids.

## Report

One table: step → result → ids/paths → owner action left. Then what comes next: the first
review (often a 2.1 information request for a new account — `/app-store:review <app> --reply`),
release on approval with `/app-store:review <app> --release`, link AdMob to the live listing
and verify it (`/app-store:admob` Step 6.3),
and `/app-store:aso <app>` after the first week.
