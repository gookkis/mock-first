---
description: Follow a submission through App Review — read the real status, answer "Information Needed" and rejections per guideline, decide metadata fix vs new build, draft the reply, resubmit, request an expedited review, and release an approved version
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(date*), Bash(cat*), Bash(ls*), Bash(grep*), Bash(find*), Bash(python3*), Bash(asc review*), Bash(asc submit status*), Bash(asc status*), Bash(asc versions*), Bash(asc builds*), Bash(asc validate*), Bash(asc metadata*)
---

# Review — status, replies, resubmission, release

App Review is a conversation. This command reads where it stands **in App Store Connect**
(never from notes or memory), turns Apple's message into a fix plan per guideline, writes the
reply, and — on approval — releases a Manually-released version when the owner says so.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| empty | Status + the latest message from Apple, and what to do. |
| `--reply` | Draft the answer to Apple's latest message (Step 4). |
| `--send` | Send the drafted reply and resubmit (Step 5). The owner's go-ahead for that one reply. |
| `--expedite "<reason>"` | Prepare the expedited review request (Step 6). |
| `--release` | Release an approved, Pending Developer Release version to the App Store (Step 7). |

## Absolute rules

- **Read App Store Connect first, every time** — `asc review status`, `asc status`, or the
  page `https://appstoreconnect.apple.com/apps/<APP_ID>/distribution/reviewsubmissions`.
  Write what you read (status, version, build, date) into `review-history.md`.
- **Anything sent to Apple speaks for the developer.** Replies, expedite requests, appeals
  and the release are sent only with `--send` / `--release` / explicit owner approval in this
  conversation. Otherwise they are drafts.
- **Never build a fix for a rejection that has not happened.** Fix what Apple named, then walk
  the reviewer's path again (`/app-store:release` Step 1.6) so the next review finds nothing new.
- **Do not cancel a waiting submission** to "speed things up". It loses its place.
- Replies: English unless the reviewer wrote otherwise; first person singular; calm, short,
  numbered per guideline; what changed, in which build, how to verify. Never argue, never
  claim something the build does not do. Notes stay ≤ 4,000 characters.
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Status

```sh
asc review status --app <APP_ID> --version <x.y.z> --platform IOS --output table
asc review history --app <APP_ID> --version <x.y.z> --paginate --output table
```

| Status | Meaning | Next |
|---|---|---|
| Waiting for Review | in the queue | wait; after ~4 days or a real deadline, Step 6 |
| In Review | a reviewer has it | wait; watch server logs if the app has a backend — they show what the reviewer reached |
| Unresolved Issues / Rejected | message in App Review | Steps 2–5 |
| Metadata Rejected | only listing text/images | fix metadata, no new build |
| Pending Developer Release | approved, Manual release | Step 7 when the owner says go |
| Ready for Distribution | live | record it, set up the next version |

## Step 2 — Read the message

Chrome → the submission → App Review messages (`asc` does not read message bodies). Copy the
full text, the guideline numbers, attachments' descriptions and the device Apple used into
`docs/store/<app>/appstore/review-history.md` under a dated heading.

## Step 3 — Plan per guideline

| Guideline | Usual cause | Fix |
|---|---|---|
| 2.1 Information Needed | new account; reviewer could not reach a feature | answer the questions; add a device screen recording; copy the answers into Review Notes |
| 2.1 App Completeness | crash, empty paywall (Paid Apps Agreement not active, wrong product ids), backend down, demo account broken | fix; new build if code |
| 2.3 / 2.3.10 Accurate Metadata | claims the build lacks; other platforms named; screenshots not the app | metadata (no build) |
| 2.3.6 Age rating | rating lower than content (incl. images, user content) | answer the questionnaire again (no build) |
| 3.1.1 / 3.1.2 IAP / Subscriptions | outside payment; missing auto-renew terms, EULA, Restore | build and metadata |
| 4.0 / 4.2 Design, Minimum Functionality | thin wrapper, too little native value | build |
| 4.3 Spam | near-duplicate of another app | differentiate or merge — talk to the owner |
| 4.8 Login Services | third-party login without Sign in with Apple | build |
| 5.1.1 Data Collection | forced sign-up, vague purpose strings, label vs behaviour, no in-app account deletion | build + App Privacy |
| 5.1.2 Data Use & Sharing / third-party AI | data sent to an AI or other party without an in-app consent naming it | build |
| 5.2.x IP | trademarks in name/subtitle (iPhone, other brands) | metadata |

Say for each item: metadata-only or new build, and the exact files/commands
(`/app-store:listing`, `/app-store:connect --only …`, code change + `/app-store:release`).
A rejected version accepts a new build without losing its queue position.

## Step 4 — Draft (`--reply`)

Write `docs/store/<app>/appstore/replies/<date>.md`:

```text
Hello,

Thank you for the review. In build <x.y.z> (<n>) I have:

Guideline <n> – <title>
- <what changed>. To verify: <exact steps with button names>.

Guideline <m> – …

<If Apple misread the app: the steps that show the behaviour, quoting the guideline's own words.>

If anything else needs changing, I would be grateful to hear about all remaining issues at once.

Best regards,
<first name>
```

For a 2.1 information request, answer every numbered question in order, and copy the
answers into Review Notes (`/app-store:connect --only version`) so the next reviewer sees
them too.

## Step 5 — Send and resubmit (`--send`)

1. Fixes in place: new build attached (`/app-store:release <app> --no-review` handles
   upload + attach) or metadata pushed; `asc validate` clean.
2. Chrome → the submission → reply box → paste the draft → **Send**. Read it back in the thread.
3. Resubmit: a reply alone does not resubmit. Version page → **Update Review** (or the
   submission's edit) → **Resubmit to App Review**; or `asc review submit … --dry-run` then
   `--confirm` when the CLI shows the existing submission.
4. Status → `review-history.md`. After a rejection the next review is often slower (days to two weeks).

## Step 6 — Expedited review (`--expedite`)

Only for a real reason (a critical bug fix in production, a dated event). Draft the request
for `https://developer.apple.com/contact/app-store/?topic=expedite` (app, version, reason in
two sentences); the owner sends it, or it is sent with explicit approval. At most two per
version; too many get later ones refused.

Appeal (App Review Board) only when the owner decides the rejection is wrong after a calm
reply did not help; draft it the same way.

## Step 7 — Release (`--release`)

Pending Developer Release → `asc versions --help` for the release command (or Chrome →
version page → **Release This Version**). With phased release, confirm it is on. Read back:
**Ready for Distribution**. Then:

- `APP_STORE_ID` in `Config.xcconfig` (rate and share links), the store URL
  `https://apps.apple.com/app/id<APP_ID>` into `connect.md` and the portfolio/site.
- Builds that waited during review go out as the next version.
- `/app-store:aso <app>` after the first week of data.
