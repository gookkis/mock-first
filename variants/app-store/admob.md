---
description: Create the AdMob iOS app and one ad unit per format the code loads, through the user's signed-in Chrome, then wire the ids, SKAdNetwork list, App Tracking Transparency and consent (UMP) into the iOS build, prove the Release build carries real ids, and set up app-ads.txt verification (Marketing URL)
allowed-tools: Read, Edit, Glob, Grep, Bash(date*), Bash(cat*), Bash(grep*), Bash(ls*), Bash(find*), Bash(git check-ignore*), Bash(xcodegen*), Bash(xcodebuild*), Bash(plutil*), Bash(/usr/libexec/PlistBuddy*), Bash(curl -s*), Bash(asc versions list*), Bash(asc localizations*)
---

# AdMob (iOS) — app, ad units, ATT, SKAdNetwork, consent

The iOS twin of `/play-store:admob`. An iOS app is a **separate** AdMob app from its Android
twin (own app id `ca-app-pub-…~…`, own ad units), even with the same name.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--gdpr` | Also attach the app to the published GDPR consent message and the IDFA explainer message (Step 7). |
| `--no-build` | Skip Step 5. |

## Absolute rules

- **Only formats the code loads** (grep `GADBannerView`/`BannerView`, `InterstitialAd`,
  `RewardedAd`, `AppOpenAd`, `NativeAd`). No unit "for later".
- **Never sign in or sign up** in AdMob; a sign-up page or another account is an owner stop.
  Never touch payments, policy appeals or account settings.
- **Debug uses Google's test ids** — app `ca-app-pub-3940256099942544~1458002511`, units per
  Google's iOS test-ad list. Real ids only in Release, through the git-ignored
  `Config.xcconfig`, so a development build never serves real ads (invalid-traffic risk).
- **No ad request before consent and ATT are resolved.** Ads load after the UMP flow and
  after `ATTrackingManager.requestTrackingAuthorization` has returned (or was not shown).
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Read the app

Bundle id, ad formats loaded and where, the SDK (Swift Package `GoogleMobileAds`, UMP
`UserMessagingPlatform` — bundled in recent SDKs), whether a consent flow and an ATT prompt
exist, the App Store id if the app is live.

## Step 2 — AdMob app

Chrome → `https://admob.google.com` → Apps → **Add app** → Platform **iOS** → "Is the app
listed on a supported app store?" **No** before release (link it to the App Store listing
after it is live), **Yes** + search when live → name → user metrics on → Add. Read back the
app id. An existing iOS app with this name → reuse it.

## Step 3 — Ad units

One per format, named `<App> <format> iOS`, default settings. Read back each id.

## Step 4 — Wire the ids

1. `Config.xcconfig` (git-ignored — confirm with `git check-ignore`):
   `ADMOB_APP_ID = ca-app-pub-xxx~yyy`, `ADMOB_BANNER_ID = …` (one per unit);
   `Base.xcconfig` holds the test ids as defaults for Debug.
   Note: in xcconfig `//` starts a comment — ids have none, but URLs would need `/$()/`.
2. Info.plist (via `project.yml` `info.properties` in XcodeGen):
   - `GADApplicationIdentifier` = `$(ADMOB_APP_ID)`;
   - `SKAdNetworkItems` = Google's current list plus the third-party buyers' ids Google
     publishes (copy the list from Google's iOS quick-start, do not trim it);
   - `NSUserTrackingUsageDescription` — specific: "Your data is used to show you more relevant
     ads. Ads keep <App> free." Localized.
   - Unit ids read from Info.plist keys (`ADMOB_BANNER_ID` = `$(ADMOB_BANNER_ID)`), not
     hard-coded.
3. Code order at launch: UMP `ConsentInformation.shared.requestConsentInfoUpdate` → present
   form if required → ATT request (iOS 14.5+, only when the app tracks) →
   `MobileAds.shared.start` → load ads only when `canRequestAds`.

## Step 5 — Prove it (skip with `--no-build`)

Archive Release (as `/app-store:release` Step 2), then
`plutil -p <archive>/Products/Applications/<App>.app/Info.plist | grep -E "GADApplicationIdentifier|ADMOB|NSUserTracking"`:
the real app id, never `3940256099942544`. Debug build: the test id.

## Step 6 — app-ads.txt and the Marketing URL (every app with ads)

AdMob verifies an app through `app-ads.txt` on the developer website named in its store
listing; until then "Apps won't be able to fully serve ads"
(https://support.google.com/admob/answer/14538460). On the App Store that website is the
version page's **Marketing URL** (https://support.google.com/admob/answer/9363762), **not**
the Support URL and not a field in App Information.

1. The file: `curl -s -w '\n%{http_code}\n' https://<domain>/app-ads.txt` → 200 and the line
   `google.com, pub-<publisher id>, DIRECT, f08c47fec0942fa0`, with the same `pub-` number as
   the app id. AdMob uses only the host name: it drops `www.`, ignores the path and tries at
   most one subdomain level. Missing → owner action: publish it at the root of the site.
2. The field: `apple.marketing_url` from `publisher.yml` (e.g. `https://example.com`, without
   `/app-ads.txt`) as `marketingUrl` in **every** locale of `metadata/version/<version>/`.
   By version state:
   - *Prepare for Submission*: `/app-store:connect <app> --only version` pushes it.
   - *Waiting for Review*: `asc localizations update --id <LOC_ID> --marketing-url <url>` per
     locale; the version stays in the queue (checked 2026-12-28). Never pull the submission.
   - *Ready for Distribution*: locked. It needs a new version with a new build and a review;
     the code may be the same (`/app-store:release <app>`).
3. After that version is live: the App Store page shows **Developer Website**
   (`sellerUrl` in `https://itunes.apple.com/lookup?id=<APP_ID>`). Then AdMob → Apps → the
   app, linked to its App Store listing → App settings → **Verify app** → **Check for
   updates**. A crawl can take 24 hours; on low traffic, longer.

## Step 7 — Messages (`--gdpr`)

AdMob → Privacy & messaging → **European regulations** message: add this app to the
published message (create it once per account if none — the owner reviews the text); **IDFA
explainer** message (shown before the ATT prompt): add the app. Publish. Read back.

## Step 8 — Report and hand-off

App id, unit ids per format, app-ads.txt and Marketing URL state, where they live, Info.plist keys, ATT + UMP order, Release
check result. Then the declarations this creates — `/app-store:listing` must reflect them:
App Privacy (Identifiers → Device ID; Usage Data → Advertising data, Product interaction;
Diagnostics; "Used to Track You" when ATT is requested), `PrivacyInfo.xcprivacy`
(`NSPrivacyTracking` true + Google's tracking domains when tracking), age rating
"Advertising" yes. Link AdMob to the App Store listing once the app is live, then verify it (Step 6.3).
