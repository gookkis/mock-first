---
description: Write the iOS privacy policy page on the site from what the iOS app actually does with data (permissions, SDKs, App Group, network, ads, purchases), plus the App Store Privacy answer sheet and the publisher.yml privacy_url
allowed-tools: Read, Glob, Grep, Write, Edit, Bash(date*), Bash(mkdir*), Bash(ls*), Bash(cat*), Bash(test*), Bash(curl -s*), Bash(git*), Bash(python3*)
---

# App Store privacy — a policy page that matches the iOS code

Apple requires a privacy policy URL for every app, and the App Store Privacy form must
match what the app and its SDKs do. The Android privacy page does not cover iOS: it names
Google Play, Android permissions and Android storage. This command writes the iOS version
from the code, shows the data inventory for confirmation, and only then writes the page on
the site and the answer sheet.

Result URLs: `<site_url>/apps/<slug>/ios/privacy-policy/` (Indonesian, the default locale) and
`<site_url>/en/apps/<slug>/ios/privacy-policy/` (English), trailing slash as the site uses. The
Android page at `/apps/<slug>/privacy-policy/` stays as it is, so the Play Console URL never moves.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. Xcode project folder or app name. |
| `--slug <slug>` | Page folder. Default: the portfolio entry's slug if one exists, else the app's lower-case name. |
| `--site <path>` | Path to the Astro site repo (`gookkis-web`). Default: `site_repo` in `~/.claude/portfolio.yml`. Stop if it is not set or the path does not exist. |
| `--template <path>` | Existing page to copy the structure from. Default: the newest `src/pages/apps/*/privacy-policy.astro` in the site. |
| `--contact <email>` | Contact address. Default: `publisher.yml` → `apple.review_contact.email`, else the template's address. |
| `--shared` | Rewrite the existing page so one page covers both platforms, after showing the diff. Default: a separate iOS page at `src/pages/apps/<slug>/ios/privacy-policy.astro` and `src/pages/en/apps/<slug>/ios/privacy-policy.astro`, with the Android page untouched. |

## Step 1 — Read the app's data use from the code

Scan, do not guess. Each finding cites the file it came from.

| Source | What to read | What it tells the policy |
|---|---|---|
| `farkle/Info.plist` and build settings (`INFOPLIST_KEY_*`) | usage descriptions, `GADApplicationIdentifier`, `NSUserTrackingUsageDescription`, `ITSAppUsesNonExemptEncryption` | ads, tracking prompt, encryption |
| `**/PrivacyInfo.xcprivacy` (app and every extension) | declared required-reason APIs (UserDefaults, file timestamps, …) and `NSPrivacyTracking` | what is read on device |
| `*.entitlements` | App Groups, iCloud, push, Siri, Live Activities | data shared between app and widget |
| `Package.resolved`, `Package.swift`, `Podfile.lock` | SDKs: GoogleMobileAds, UserMessagingPlatform, StoreKit, WidgetKit, ActivityKit, AppIntents, analytics or crash SDKs | advertising, consent, purchases, third-party recipients |
| Swift sources: `URLSession`, `Alamofire`, `UserDefaults`, `FileManager`, `Keychain`, `UIPasteboard`, `CLLocation`, `Contacts`, `Photos`, `AVCapture`, `ATTrackingManager`, `AppTrackingTransparency` | the calls that move data off the device or store it | collection, sharing, storage |
| `Monetization/`, `Purchases` / StoreKit files | purchases and what is kept about them | purchase history, entitlements |
| `*.storekit` | in-app purchase product ids | what is sold |

Also record what is **absent**: no account, no server, no analytics SDK, no tracking
prompt, no location, no contacts. Absence is a claim the policy makes, so verify it with
Grep before writing it.

## Step 2 — Show the inventory and wait for confirmation

Print one table: data type, where it comes from, stays on device or leaves it, who receives
it (Google for ads, Apple for purchases, nobody), purpose, and whether the user can refuse.
Ask the owner to confirm or correct each row. Do not write until they do.

## Step 3 — Write the policy page (both locales when the site has them)

Copy the structure of the site's existing privacy page (`--template`) so the site stays
consistent. Replace platform-specific wording:

- Say "iPhone and iPad" and "App Store", not "Android" and "Google Play".
- Describe the App Group only as "data shared between the app and its Home Screen widget on
  your device". It never leaves the device.
- Name Google's ad and consent SDKs with a link to Google's ad policy, and say which consent
  form the player sees (the UMP form, where the law requires it).
- State the purchase path: "purchases are handled by Apple; we never see payment details".
- Give the contact address and the date the page was last updated.

Write nothing to the site until the owner has seen the diff. Then commit in the site repo
with a message that names the app and the platform, and do not push unless asked.

## Step 4 — Write the App Store Privacy answer sheet

Write `docs/store/<app>/app-privacy.md` with one section per data type Apple asks about
(Contact Info, Identifiers, Usage Data, Diagnostics, Purchases, Other). For each: collected
yes or no, linked to the user, used for tracking yes or no, purpose. Then the top-level
answer, "Data Used to Track You": no unless the app asks for ATT and links data across apps.

Check `PrivacyInfo.xcprivacy` against the same inventory and list any mismatch as a blocker.

## Step 5 — Record the URL

Set `apple.privacy_url` in `~/.claude/mock-first/publisher.yml` to the page URL. Before
saving it, check the URL returns 200: `curl -s -o /dev/null -w '%{http_code}' <url>`. If it
returns anything else, the URL is not live yet, so write the value with a `# TODO: not live`
comment and say so in the report.

## Report

```
App Store privacy — <app>, <date>

Site        <site path>, branch <name>, commit <sha>
Pages       src/pages/apps/<slug>/ios/privacy-policy.astro, src/pages/en/apps/<slug>/ios/privacy-policy.astro
URLs        <site_url>/apps/<slug>/ios/privacy-policy/   HTTP <code>
            <site_url>/en/apps/<slug>/ios/privacy-policy/   HTTP <code>
Answers     docs/store/<app>/app-privacy.md
publisher   apple.privacy_url set
Blockers    <PrivacyInfo mismatches, pages not live, missing site path>
```

Stop and report instead of writing when the site repo is missing, the owner has not
confirmed the inventory, or the code has no `PrivacyInfo.xcprivacy` for the app or an
extension.
