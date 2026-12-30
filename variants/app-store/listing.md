---
description: Write the App Store listing per locale (name, subtitle, keywords, description, promotional text, What's New) in asc's metadata layout, plus the answer sheet for everything else App Store Connect asks — App Privacy, privacy manifest, age rating, export compliance, content rights, pricing, DSA, review notes
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(date*), Bash(mkdir*), Bash(ls*), Bash(cat*), Bash(cp*), Bash(wc*), Bash(test*), Bash(find*), Bash(python3*), Bash(plutil*), Bash(curl -sI*), Bash(curl -s -o /dev/null*), Bash(asc metadata*)
---

# Listing — store text and every App Store Connect declaration

Writes the two things App Store Connect needs before **Add for Review** turns blue:

1. **The text, per locale**, in the layout `asc metadata push` reads
   (`docs/store/<app>/appstore/metadata/`), with every budget enforced by script.
2. **`docs/store/<app>/appstore/connect.md`** — the answer sheet: App Information, App
   Privacy, age rating, export compliance, content rights, pricing and availability, the EU
   DSA status, App Review Information and the notes. `/app-store:connect` and
   `/app-store:release` transcribe it; nothing there is decided twice.

It also completes the app's `PrivacyInfo.xcprivacy`, because Apple compares the privacy
label, the manifest and what the binary does — a mismatch is the most common rejection.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--locale <a,b>` | Locales to write. Default: the app's shipped languages that App Store Connect supports. |
| `--version <x.y.z>` | Version folder for version-level text. Default: `MARKETING_VERSION`. |
| `--notes` | Only What's New for the current version (an update). |
| `--from <file>` | Take answers from a brief / PRD / the Android twin's `listing.md` and `console.md`. |
| `--push` | After writing, `asc metadata push --dry-run`, then (asked) push. |

## Absolute rules

- **Budgets are hard**, checked by script, not by eye:

  | Field | Limit | Level |
  |---|---|---|
  | Name | 30 chars | app-info |
  | Subtitle | 30 chars | app-info |
  | Keywords | **100 bytes**, comma-separated, no spaces | version |
  | Promotional text | 170 chars | version |
  | Description | 4,000 chars | version |
  | What's New | 4,000 chars | version |
  | Review notes | 4,000 chars | connect.md |

- **No other platform anywhere** — "Android", "Google Play", "Play Store", "Galaxy" in any
  field, caption or screenshot (2.3.10). Write "other phones" or "the web".
- **No Apple trademarks in name or subtitle** (iPhone, iPad, Mac, Apple Watch, Apple);
  description may say "for iPhone and iPad".
- **No unearned claims**: "#1", "best", awards, rating counts, "free" when anything is paid,
  prices (they differ per storefront), time-limited offers in fixed text.
- **Every claim true in this build** — no "coming soon", no feature behind a flag.
- **Keywords**: no competitor or brand names, no word already in name/subtitle, no plurals of
  words already there, no "app", "iphone", category name or "free".
- **Declarations are answered from the code**, then marked as such. A question the code
  cannot answer (trader status, regulated industry, whether content is licensed) is asked
  once with the recommended answer.
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Gather

1. The app: target, bundle id, version/build, device family, deployment target, languages.
2. `publisher.yml` → `apple:` (seller, support/marketing/privacy URLs, copyright, review contact, dsa).
3. Latest `docs/store/<app>/appstore/keywords.*.md` (run `/app-store:keywords` first when none).
4. PRD / README for what the app does; the Android twin's `docs/store/<app>/listing.md` and
   `console.md` when they exist (`--from`) — reuse facts, rewrite the copy (Play's 80-char
   short description is not a subtitle).
5. `docs/store/<app>/appstore/out/` from `/app-store:enhance` (to copy) and existing
   `metadata/` (to keep what the owner edited).

## Step 2 — Write the text per locale

For each locale, in this order:

- **Name**: from the keywords report's recommended set; check uniqueness by searching the
  exact name (`itunes.apple.com/search?entity=software&term=`) — an exact match, even a dead
  app, blocks creation in App Store Connect, so keep a second option in `connect.md`.
- **Subtitle**: the benefit in plain words with the next keywords, not a slogan.
- **Keywords field**: per the keywords report Step 3, filled toward 100 bytes, per locale
  (each locale has its own 100 bytes — translate and re-research, do not copy English).
- **Promotional text**: what is new or seasonal; the only field changeable without review.
- **Description**: first 2–3 lines carry the pitch (the rest is behind "more"); short
  paragraphs and plain bullets (•); features that exist; for subscriptions the auto-renew
  disclosure and links to Terms of Use (Apple's standard EULA
  `https://www.apple.com/legal/internet-services/itunes/dev/stdeula/` or the app's own) and
  the privacy policy.
- **What's New**: for an update, plain sentences about what changed for the user. For 1.0 the
  field is hidden.
- **Support URL** (required, must load and show a way to contact), **Marketing URL**
  (optional for Apple, **required in every locale when the app shows AdMob ads**: it is the
  "Developer Website" where AdMob looks for `app-ads.txt` — `apple.marketing_url` from
  `publisher.yml`, the publisher's own domain; see `/app-store:admob` Step 6), **Privacy policy URL** (required, per locale allowed).

## Step 3 — Files

```
docs/store/<app>/appstore/
  metadata/app-info/<locale>.json              {"name","subtitle","privacyPolicyUrl"}
  metadata/version/<version>/<locale>.json     {"description","keywords","promotionalText","supportUrl","marketingUrl","whatsNew"}
  listing.md                                   human-readable copy of all of the above + the keyword rationale
  connect.md                                   Step 6
```

Write JSON with `python3 -c 'import json,sys; …'` (never hand-escaped). Then check budgets:

```sh
python3 -I - docs/store/<app>/appstore/metadata <<'EOF'
import json, sys, pathlib
root = pathlib.Path(sys.argv[1]); bad = 0
lim = {"name": 30, "subtitle": 30, "promotionalText": 170, "description": 4000, "whatsNew": 4000}
banned = ("android", "google play", "play store")
for f in sorted(root.rglob("*.json")):
    d = json.load(open(f, encoding="utf-8"))
    for k, v in d.items():
        if not isinstance(v, str): continue
        n = len(v.encode()) if k == "keywords" else len(v)
        cap = 100 if k == "keywords" else lim.get(k)
        flag = cap is not None and n > cap
        if k == "keywords" and (", " in v or " ," in v): flag = True
        if any(b in v.lower() for b in banned): flag = True
        bad += flag
        print(f"{'FAIL' if flag else 'ok  '} {f.relative_to(root)} {k} {n}/{cap}")
sys.exit(1 if bad else 0)
EOF
```

`curl -s -o /dev/null -w '%{http_code}' <url>` for support, marketing and privacy URLs: each
must be **200** after redirects, and the page title must be the app's (a site that answers
200 with its home page for any path hides a typo).

## Step 4 — Screenshots

Copy `out/<slot>/<locale>/*` to `docs/store/<app>/appstore/screenshots/<locale>/<slot>/`
(keeping the order prefix). The API's display types still carry old names: the large iPhone
set uploads as `APP_IPHONE_67`, the medium one as `APP_IPHONE_61`, iPad 13" as
`APP_IPAD_PRO_3GEN_129`, **both iPhone Duo slots together as `APP_IPHONE_DUO`** (copy
`duo-outer` and `duo-inner` into one `screenshots/<locale>/duo/` folder, order kept), Apple
Watch as `APP_WATCH_SERIES_10` (416×496) or `APP_WATCH_ULTRA` (422×514) — confirm the mapping
with `asc screenshots sizes --all` before an upload, never guess it. Creative assets:
`out/creative/<locale>/*.png` → `docs/store/<app>/appstore/creative/<locale>/`. Every file: no alpha (`sips -g hasAlpha` → `no`), 1–10 per slot. Missing slots are listed in `connect.md` under
"Release readiness".

## Step 5 — Scan for the declarations

Grep the app (and `Package.resolved` / `Podfile.lock` for SDKs):

| Look for | Means |
|---|---|
| `URLSession` to own backend, analytics/crash SDKs (Firebase, Sentry, Crashlytics), ads SDKs (GoogleMobileAds), RevenueCat, auth | data collected — which types, linked to identity or not, used for tracking or not |
| `ATTrackingManager`, IDFA, `SKAdNetworkItems` | tracking → `NSUserTrackingUsageDescription`, label "Used to Track You" |
| Account creation / login | account deletion in-app required (5.1.1(v)); Sign in with Apple when a third-party login exists (4.8) |
| StoreKit products | IAP list with ids, types, prices → `connect.md`; Restore button present |
| `NS*UsageDescription` keys | each permission and its purpose string (specific, localized) |
| User-generated content, chat, sharing to others | age-rating UGC + report/block/moderation (1.2) |
| AI generation / third-party AI API | explicit consent sheet naming the provider before data is sent (5.1.2(i)); age-rating answers for generated content |
| Location sharing with others, dating/romance features | the age-rating questions added in Nov 2026 (Dating → 18+) |
| Web views of arbitrary sites | "Unrestricted web access" (age rating) |
| Encryption beyond HTTPS / Apple crypto | export compliance documentation |

Then complete `PrivacyInfo.xcprivacy` (`NSPrivacyCollectedDataTypes` per type with
`Linked`, `Tracking`, `Purposes`; `NSPrivacyTracking`; `NSPrivacyTrackingDomains`;
`NSPrivacyAccessedAPITypes` with reasons) and `plutil -lint` it. Every bundled SDK should
ship its own manifest; an SDK without one is listed as a risk (ITMS-91061).

## Step 6 — `connect.md`

```markdown
# <App> — App Store Connect answer sheet (<date>)

## App record
Platform: iOS · Bundle ID: … · SKU: <slug>-ios · Primary language: … · Name fallback: …

## App Information
Category: primary … / secondary … · Content Rights: does not contain third-party content | contains and has rights
Age rating — every question with its answer and the code evidence:
  Parental controls / age assurance in app: …
  Unrestricted web access: … · User-generated content: … · Messaging & chat: … · Advertising: …
  Social media capabilities: … · Shared location: … · Dating & relationships: …
  Violence (cartoon/realistic/graphic) … · Sexual content / nudity … · Profanity … · Horror …
  Alcohol, tobacco, drugs … · Medical / wellness … · Gambling (simulated/real), contests, loot boxes …
  Result: 4+ | 9+ | 13+ | 16+ | 18+
Made for Kids: no (or the Kids band + parental gate)

## App Privacy (label) — must equal PrivacyInfo.xcprivacy
Data types collected: … (per type: linked yes/no, tracking yes/no, purposes)
Data not collected: … · Privacy policy URL: … · Privacy choices URL: (optional)

## Pricing and Availability
Price: Free | tier … · Territories: all | … · Available in new territories: yes
Tax category: (default, ask when the app sells e-books, news, etc.)

## In-app purchases / subscriptions
| Product id (= code) | Type | Reference name | Display name per locale | Price | Review screenshot | Review note |

## Export compliance
ITSAppUsesNonExemptEncryption = NO (HTTPS and Apple crypto only) — or the documentation needed.

## EU Digital Services Act
Status: trader | non-trader (account-level, Business section). Trader → address, phone, email shown publicly.

## App Review Information
Contact: <first> <last>, <phone>, <email> · Sign-in required: no | demo account …
Notes (≤ 4,000 chars, counted):
  1. What it does, for whom (2–3 sentences).
  2. How to reach every feature, exact button names; where Settings and account deletion are.
  3. Demo data / codes; nothing needs credentials (or the working account).
  4. External services the app or its server uses, and what for (backend, AI provider, analytics).
  5. Regional differences: none | …
  6. Regulated industry / third-party content: none | …
  7. IAP: each product id, price, where it is offered, where Restore is.
  Moderation (report, block, response time) and AI consent when they apply.
Attachment: screen recording on a real device of the submitted build (recommended for a first submission).

## Version release
Manual (first release) | Automatic | Scheduled … · Phased release for updates: yes

## Decisions taken without asking
- …

## Release readiness
- [ ] Support / privacy URLs 200 · [ ] screenshots per required slot per locale (iPhone, **iPhone Duo**, iPad, Watch when shipped) · [ ] header + search-results assets per locale · [ ] IAP review screenshots …
```

Count the notes: `python3 -c "import sys;print(len(open(sys.argv[1]).read()))" notes.txt`.

## Step 7 — Report

Per locale: name / subtitle / keywords bytes / description length, budget result, URL
checks. Declarations found (privacy types, permissions, IAP, age-rating drivers). Questions
left for the owner. Next: `/app-store:connect <app>`.

## Step 8 — `--push` (optional)

```sh
asc metadata push --app <APP_ID> --version <x.y.z> --platform IOS --dir docs/store/<app>/appstore/metadata --dry-run --output table
```

Show the plan; push without `--dry-run` only after the owner says so (it changes the live
product page for app-info fields such as the name and subtitle of a live app — those only
change with the next approved version, but the draft is shared with everyone on the team).

## Re-runs

Keeps the owner's edits in `metadata/`; rewrites only fields the run was asked to change.
`--notes` after every version bump.
