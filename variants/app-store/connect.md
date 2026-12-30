---
description: Set the app up in App Store Connect from the answer sheet — app record, App Information and age rating, App Privacy (published), pricing and availability, in-app purchases, and the version page (metadata, screenshots, review details) — through asc where the public API reaches and the user's signed-in Chrome where it does not; stops before any build or submission
allowed-tools: Read, Glob, Grep, Bash(date*), Bash(cat*), Bash(ls*), Bash(find*), Bash(python3*), Bash(curl -s -o /dev/null*), Bash(asc apps*), Bash(asc bundle-ids*), Bash(asc app-setup*), Bash(asc metadata*), Bash(asc screenshots*), Bash(asc review details*), Bash(asc versions*), Bash(asc pricing*), Bash(asc iap*), Bash(asc subscriptions*), Bash(asc validate*), Bash(asc localizations*), Bash(asc encryption*), Bash(asc search*), Bash(asc capabilities*), Bash(asc auth status*)
---

# Connect — App Store Connect, from "New App" to "ready for a build"

Transcribes what `/app-store:listing` decided (`docs/store/<app>/appstore/connect.md`,
`metadata/`, `screenshots/`) into App Store Connect. Prefers the **`asc` CLI** (official API
with the team key: deterministic, verifiable, no clicking); uses **Claude in Chrome** in the
browser where the owner is signed in for what the public API cannot do: creating the app
record, App Privacy, and account-level pages. Without `asc`, everything goes through Chrome.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--only record\|info\|privacy\|pricing\|products\|version` | One part (Steps 3–8). Default: all, in order. |
| `--locale <a,b>` | Locales for the version page. Default: every folder in `metadata/`. |
| `--update` | The app exists; change only what differs from the local files. |
| `--no-asc` | Do everything through Chrome. |

## Absolute rules

- **Transcribe, don't decide.** Every value comes from `connect.md`, `metadata/` or
  `screenshots/`. A question with no written answer is asked, not guessed. No `connect.md`
  → stop and run `/app-store:listing <app>`.
- **The invocation is consent to what setting the app up requires** — creating the app
  record, saving App Information, age rating, App Privacy (and pressing its **Publish**),
  pricing/availability, creating IAP products, saving the version page. **Nothing else**: no
  agreement acceptance, no bank, tax or DSA trader entry, no user or key management, no build
  upload, no Add for Review / Submit. Those are the owner's or `/app-store:release`'s.
- **Every `asc` write runs `--dry-run` first** when the command offers it; read the plan,
  then run it. Read back after every write (`asc … view/list`, or reload the page).
- **Never sign in** — not in Chrome, not with `asc web auth login`. A signed-out browser or a
  different team is an owner stop.
- **Never type a password, bank detail, tax id or personal phone number** other than the
  review contact written in `connect.md`.
- Browser rules: pick the browser with the owner if several are connected, new tab, close it
  at the end. Run `date +%Y-%m-%d` for the date.

## Step 0 — How App Store Connect behaves in the browser

- Pages are a single-page app; after navigation wait for the main heading, then read with
  `get_page_text` / `find`. Match fields **by label text, never by position** — Apple adds
  questions (age rating gained social-media, shared-location and dating questions in 2026).
- Most sections have their own **Save** (top right). App Privacy has **Save** per data type
  *and* a page-level **Publish** — saved answers are a draft until published, and the submit
  button later refuses with "an Admin must provide information about the app's privacy
  practices". Apple's wording says an **Admin** (or the Account Holder) publishes; if Publish
  is missing or refused for the signed-in role, that is an owner stop.
- Keep each `javascript_tool` call short; after a timeout re-read the state before acting.
- Dialogs (age rating, new IAP) hold their own Done/Create; the page Save is separate.
- After every Save: reload and read the values back.

## Step 1 — Inputs and access

1. `connect.md`, `metadata/`, `screenshots/`, `publisher.yml` `apple:`.
2. `asc auth status --validate` (skip with `--no-asc`). Failed → the API key or agreements;
   owner stop with the exact reason.
3. `asc apps list --bundle-id <id> --output json` → `APP_ID` when the record exists.

## Step 2 — Account state (read only)

Open `https://appstoreconnect.apple.com/business` and read:

- **Free Apps Agreement** active (always needed); **Paid Apps Agreement** active when the
  app has a price or IAP — StoreKit returns **no products** while it is not, in the sandbox
  too, so reviewers see an empty paywall (2.1 rejection).
- Bank account and tax forms status (needed for Paid Apps).
- **EU DSA status** set (trader / non-trader). Not set → the app cannot be offered in the EU.

Anything missing is an owner action: list it with the exact page, continue with what does
not depend on it.

## Step 3 — App record (`--only record`)

Skip when `APP_ID` exists.

1. Bundle id registered: `asc bundle-ids list --identifier <id>`; absent →
   `asc bundle-ids create --identifier <id> --name "<App>" --platform IOS` (or let
   `/app-store:signing`'s archive register it).
2. Chrome: `https://appstoreconnect.apple.com/apps` → **+** (opens a menu) → **New App** →
   Platforms: tick **iOS** · Name (from `connect.md`) · Primary Language · Bundle ID (select
   the exact id) · SKU · User Access **Full Access** → **Create**.
3. "The app name you entered is already being used" → the fallback name from `connect.md`;
   none written → ask. Never add random suffixes.
4. Read `APP_ID` (the number in the URL, `asc apps list --bundle-id`) and write it into the
   project's git-ignored `Config.xcconfig` (`APP_STORE_ID = …`) so the rate/share links work,
   and into `connect.md`.

## Step 4 — App Information (`--only info`)

- Name/subtitle/privacy URL per locale: `asc metadata push … --dir metadata` covers
  `app-info/` (Step 8 runs it once for both levels).
- Category (primary/secondary), Content Rights: `asc search "app info categories"` /
  `asc app-setup info set --help` for the current command; else Chrome → App Information.
- **Age rating**: Chrome → App Information → Age Rating → **Edit** (or the `asc` command
  `asc search "age rating"` finds). Answer every question by its label from `connect.md`,
  including the newer ones (social media capabilities, shared location, dating &
  relationships). Read the resulting rating back and compare with `connect.md`; a
  difference is a stop.

## Step 5 — App Privacy (`--only privacy`)

Chrome → App Privacy:

1. Privacy Policy URL (and Privacy Choices URL when written) → Save.
2. **Get Started / Edit** → "Do you or your third-party partners collect data from this
   app?" → Yes/No from `connect.md`. For each data type: tick it, Save, then per type answer
   *used for* (purposes), *linked to identity*, *used for tracking*.
3. Review the summary cards against `connect.md` (and `PrivacyInfo.xcprivacy`) one by one.
4. **Publish** → confirm. Reload: the page must show the published label, not "Draft".

## Step 6 — Pricing and Availability (`--only pricing`)

- Price: Free or the tier/price in `connect.md` (`asc pricing --help`; base country = the
  owner's, other storefronts auto-equalized — never hand-set them).
- Availability: `asc pricing availability create --app <APP_ID> --territory <list or all>
  --available true --available-in-new-territories true` for a new app (falls back to Chrome
  → Pricing and Availability when the API refuses the bootstrap); `edit` for changes.

## Step 7 — In-app purchases and subscriptions (`--only products`)

Only products the code queries (grep `Product.products(for:`, the `.storekit` file's
`productID`s). Each must match **exactly** — a typo means an empty paywall in review.

1. Consumable / non-consumable: `asc iap create --help`, then create with reference name,
   product id, type; add the localization (display name ≤ 30, description ≤ 45) per locale;
   price (base country, auto-equalize); **review screenshot** (a capture of the paywall from
   `/app-store:capture`, e.g. `raw/iphone63/<locale>/NN-paywall.png` converted to JPEG); review
   note. Read back: state **Ready to Submit**.
2. Subscriptions: group first (`asc subscriptions --help`), group localization, then each
   subscription with duration, price, localization, review screenshot. Read back.
3. Family Sharing, offer codes, introductory offers only when `connect.md` says so.
4. **A first IAP or subscription must go to review together with an app version** —
   `/app-store:release` attaches them. Do not submit them here.

## Step 8 — Version page (`--only version`)

1. Version exists: `asc versions list --app <APP_ID> --platform IOS`; for a new version of a
   live app, create it (`asc versions create --help`) with the `MARKETING_VERSION`.
2. Text: `asc metadata push --app <APP_ID> --version <x.y.z> --platform IOS --dir docs/store/<app>/appstore/metadata --dry-run --output table`,
   then without `--dry-run`. Read back with `asc metadata pull` into a temp folder and diff.
   **App with AdMob ads: every locale must read back a `marketingUrl`**
   (`asc localizations list --version <VERSION_ID> --output json`); one empty locale is a stop.
   The field is locked once the version is live, so a miss costs a new version, build and
   review. While the version is *Waiting for Review* it can still be set, and the version keeps
   its place in the queue: `asc localizations update --id <LOC_ID> --marketing-url <url>`.
3. Screenshots per locale and slot: `asc screenshots validate --path <dir>` then
   `asc screenshots upload` (see `--help` for the version-localization and display-type
   flags; display types as in `/app-store:listing` Step 4). Order = file order. Read back with
   `asc screenshots list`. The iPhone Duo set (`--device-type IPHONE_DUO`) is required for
   every app (owner rule); the Watch set when the app ships a Watch app.
   **Creative assets** (`creative/<locale>/header.png`, `search.png` or `universal.png`):
   `asc asset-library images upload --app <APP_ID> --file <png>` (waits for processing), then
   per version localization `asc asset-library placements create --version-localization-id <LOC_ID> --image-id <IMG_ID> --placement-type PRODUCT_PAGE_HEADER_ASSET --placement-group DEFAULT_PROFILE`
   and `… --placement-type APP_STORE_SEARCH_RESULTS_ASSET …` (the universal image goes into
   both). Read back with `asc asset-library placements list --version-localization-id <LOC_ID>`.
   They are reviewed with the version. Then open App Store Connect's **Preview** (version
   page → Header and Search Results) and look at every device and orientation: nothing
   important cropped.
4. Copyright, App Review Information (contact, sign-in, notes from `connect.md`):
   `asc review details-for-version` / `details-create` / `details-update` (`--help`).
   Attach the screen recording in Chrome when `connect.md` has one.
5. Version release option: Manual for a first release (Chrome → version page → "App Store
   Version Release", or the `asc` command `asc search "release type"` finds).
6. Readiness: `asc validate --app <APP_ID> --version <x.y.z> --platform IOS --output table`
   and `asc screenshots coverage --app <APP_ID> --version <x.y.z>` (every required set per
   locale, iPhone Duo and Watch included). The only expected blocker now is "no build". List
   every other one with the step that fixes it.
7. Game Center (when the app uses it): every achievement needs an image in **every**
   localization (`asc game-center achievements images upload --localization-id …`; reuse the
   existing image — an image already present cannot be uploaded again), and
   `com.apple.developer.game-center` must be in **every** app executable of the build (Watch
   app included). App Store Connect only reports these when the version is added to a review
   submission.

## Step 9 — Report

Table: part → done / owner action / blocked, with ids (APP_ID, IAP ids) and what was read
back. Owner actions as an exact list (page + what to do). Next: `/app-store:release <app>`.
