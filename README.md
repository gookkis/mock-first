<p align="center"><img src="assets/logo.svg" width="88" alt=""></p>
<h1 align="center">Mock-First</h1>
<p align="center"><em>Agree on the screen before you write the code.</em></p>
<p align="center">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-plugin-6366F1">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
</p>

> Not about test mocks — this is about UI mockups. See [FAQ](#faq).

<p align="center">
  <img src="assets/mockup-example.jpg" width="820" alt="An approved Mock-First mockup: an export-to-CSV dialog with column checkboxes, a date range, and an include-headers toggle, shown over the invoice list it exports">
</p>
<p align="center"><sub>What <code>/mockup</code> produces: one self-contained HTML file you open in a browser and approve — <a href="docs/examples/export-dialog-approved.html">see the source</a>.</sub></p>

---

## The problem

Text PRDs get misread — what you wrote and what the model built from it can diverge, and
you usually only find out after the code is written. Plans that change mid-project leave
PRDs, task lists, and code quietly out of sync, with nothing telling you which task you
already checked off no longer matches reality.

## How it works

<p align="center">
  <img src="assets/lifecycle.svg" width="880" alt="Four commands move forward — /prd, /mockup, /break-task, /coding — while /revise handles every path backward and /review audits drift">
</p>

Four commands move the work forward. One command (`/revise`) handles every path backward —
new requirements, changed UI, changed scope — by reporting exactly what it will affect
*before* touching a single file.

**Existing project?** Run `/adopt` once first. It scans the project read-only, detects the
stack and build commands, marks screens that already exist as `[existing]` so they
never get turned into tasks, and writes a baseline — without touching your existing PRD,
docs, or code.

**Lost the thread halfway through?** Run `/review`. It audits the PRD against the code and
reports what's done, what's half-done, what's missing, what exists but isn't in the PRD, and
which docs now contradict reality — with evidence for each, and changes nothing. Use it when
you don't yet know what to change; use `/revise` once you do.

## Install

Add the marketplace once, then install the plugin you want:

```bash
/plugin marketplace add gookkis/mock-first
/plugin install mock-first@mock-first
```

That gives you `/mock-first:prd`, `/mock-first:mockup`, `/mock-first:break-task`,
`/mock-first:coding`, `/mock-first:revise`, `/mock-first:review` and `/mock-first:adopt`.

### The Android variants

The three variants ship as separate plugins from the same marketplace, and each one declares
the one below it as a dependency — so you install the top of the stack you need and the rest
comes with it:

| Install | You get | Pulls in |
| --- | --- | --- |
| `android-factory@mock-first` | `/android-factory:*` — `build-app` (a new app in one pass), the module-scoped deltas, plus `new-app` and `docs` | `mock-first` |
| `play-store@mock-first` | `/play-store:*` — signing, screenshots, listing, ASO, AdMob, Play Console setup, release, and `ship` to run them all | `android-factory`, `mock-first` |
| `portfolio@mock-first` | `/portfolio:*` — site entry, privacy policy, staleness report | `play-store`, `android-factory`, `mock-first` |

```bash
/plugin install portfolio@mock-first
# ✔ installed portfolio (+ 3 dependencies: play-store, android-factory, mock-first)
```

### The iOS variant

| Install | You get | Pulls in |
| --- | --- | --- |
| `app-store@mock-first` | `/app-store:*` — signing, Simulator screenshots, keywords, listing, App Store Connect setup, upload, TestFlight, Submit for Review, App Review replies, ASO, and `ship` to run them all | `mock-first` |

It stands alone (no Android plugin needed) and shares `docs/store/_tools/` and the theme with
`play-store` when an app has an Android twin. Details: [docs/variants/app-store.md](docs/variants/app-store.md).

`android-factory` **extends** `mock-first` rather than replacing it. Its commands are written
as deltas: `/android-factory:break-task` adds the dependency map, the scope prefixes and the
one-module-one-task-file rule on top of `/mock-first:break-task`, and takes its phase order
from `platforms/android.md` like everything else. The variant has no `mockup` command of its
own at all — `/mock-first:mockup` reads `INDEX.md` through the Android profile and writes
into the right `mockups/` folder by itself.

So: install `mock-first` alone for a single-module project, and `android-factory` for a
multi-module apps factory — it brings the base plugin with it.

Dependencies that were pulled in automatically are tracked as such. If you later remove the
plugin that needed them:

```bash
claude plugin prune          # lists what is now orphaned
claude plugin prune -y       # removes it
```

To update everything from the marketplace:

```bash
/plugin marketplace update mock-first
```

### Without the plugin system

You can also copy the command files into your global commands folder — they are plain
Markdown with no plugin-specific syntax:

```bash
mkdir -p ~/.claude/commands ~/.claude/platforms
cp commands/*.md ~/.claude/commands/
cp platforms/*.md ~/.claude/platforms/
```

Copy `platforms/` too — `/mockup`, `/break-task` and `/coding` read the profile for the
target platform from there when `${CLAUDE_PLUGIN_ROOT}` isn't set. Copied this way the
commands are invoked without a namespace: `/prd`, `/mockup`, and so on. Note that the variant
command files reference each other by namespace, so they are worth installing as plugins
rather than copying.

## 60-second walkthrough

1. `/prd` — answer a handful of questions one at a time; Claude offers up to 3 brainstormed
   options on the questions that matter (problem, features, scope, stack) and writes
   `docs/PRD.md`.
2. `/mockup` — Claude works out the target platform (web, mobile web, Android, iOS, or one of
   the three desktop OSes) from the PRD or the repo, then builds one self-contained HTML mockup of a screen at that
   platform's canvas and conventions (no variants to choose between — it picks a direction
   and says why). You open it in a browser; anything off gets fixed in the same file, then
   it's saved as `docs/mockups/<screen>-approved.html`.
3. `/break-task` — reads the approved mockups and PRD, breaks the work into a checklist at
   `docs/TASKS.md`.
4. `/coding` — works one task at a time: implement, build, show a short diff summary,
   wait for your OK, commit only the files that task touched, check the box.
5. Plans change? `/revise` — categorizes the change, reports impact (which tasks become
   outdated, which commits are affected) and waits for your decision before editing
   anything.

The same walkthrough in full, with the actual output at each step:
[docs/examples/walkthrough.md](docs/examples/walkthrough.md).

Every command with its arguments and an example: [docs/COMMANDS.md](docs/COMMANDS.md).

## Making a new Android app

With `play-store@mock-first` (or `portfolio@mock-first`) installed:

```bash
# 1. Build: PRD → mockups → tasks → code → quality pass → release smoke test.
#    Takes the recommended option at each gate and stops once, for you to try the app.
/android-factory:build-app "Offline sourdough timer with feeding log" --ref <existing-app> --locales en,de

# 2. Try it. Anything off → ask for the fix, or /mock-first:revise "<change>".

# 3. Publish: signing → privacy page → AdMob → listing → phone/7"/10" captures
#    → Console → release → in-app products. Stops only where you must act.
/play-store:ship <app>
```

| Step | Command | Useful options |
| --- | --- | --- |
| Check the machine (once) | `/play-store:doctor` | `--fix` |
| Build the app | `/android-factory:build-app "<brief>"` | `--ref <app>`, `--locales en,de`, `--name`, `--package`, `--in-factory app:<name>`, `--ask` |
| Publish everything | `/play-store:ship <app>` | `--from <step>`, `--until <step>`, `--track internal\|closed` |
| Redo one step | `/play-store:capture`, `enhance`, `listing`, `console`, `release` … | see [docs/COMMANDS.md](docs/COMMANDS.md) |

On first use, `build-app` creates `~/.claude/mock-first/publisher.yml` with you (developer
name, package prefix, key folder, git org, support email, tester list, and the
`review_checklist` it checks before hand-off). If `ship` stops halfway, run it again: it
resumes at the first step whose output is missing.

## One workflow, seven platforms

A desktop web screen, a phone-browser screen, an Android screen, an iOS screen and a window
on each of the three desktop OSes are seven different drawings — and seven different file
layouts, phase orders, build commands and release paths. Rather than one generic "make an HTML
page", every command resolves the target platform and loads its profile from
[`platforms/`](platforms/):

| Profile | Canvas | Design language | Verify with |
| --- | --- | --- | --- |
| [`web`](platforms/web.md) | 1280x800, content capped ~1140px | sidebar/top nav, dense tables, modals, hover + keyboard | the project's own build |
| [`mobile-web`](platforms/mobile-web.md) | 390px (holds at 360), `100dvh`, safe areas | one column, thumb-reach actions, bottom sheets, no hover-only paths | build + a 390px viewport |
| [`android`](platforms/android.md) | 360-412px | Material 3, top app bar, FAB, bottom nav, Compose names in comments | `./gradlew :<module>:assembleDebug` |
| [`ios`](platforms/ios.md) | 393x852 with safe areas | HIG: large titles, tab bar, inset grouped lists, sheets, SF Symbols | `xcodebuild -scheme <scheme> build` |
| [`desktop-macos`](platforms/desktop-macos.md) | 1440x900 + a stated minimum window size | HIG: menu bar *outside* the window, source list, `⌘,` Settings window, sheets | `xcodebuild -destination 'platform=macOS'` |
| [`desktop-windows`](platforms/desktop-windows.md) | 1280x800 at 100%, re-checked at 125% and 150% | Fluent: `NavigationView`, command bar, Mica, caption buttons top-right, snap-friendly | `dotnet build` |
| [`desktop-linux`](platforms/desktop-linux.md) | 1280x800, and again narrow (tiling WMs) | the toolkit's own HIG — libadwaita header bar, or Qt/KDE menu bar; never both | `meson compile` / `cargo build` |

**Desktop is three profiles, not one.** The menu bar lives at the top of the screen on macOS,
in a command bar on Windows and (on GNOME) nowhere at all; the caption buttons swap sides; the
dialog button order reverses; and packaging goes notarized `.dmg`, MSIX, or Flatpak. An
Electron or Tauri shell does not erase any of that — it just gives you a window on each.

The platform is resolved in this order: an explicit argument (`/mockup desktop-macos
export-dialog`), a `Platform:` line in the PRD's Technical Stack, then the repo itself
(`settings.gradle*` → Android, `*.csproj` with WinUI → Windows, `meson.build` → Linux, and so
on). Only if all three are inconclusive — or the stack is cross-platform, like Flutter,
Tauri or Compose Multiplatform — does it ask, once, and record the answer in the PRD. `desktop`
on its own is never accepted as an answer.

Every profile opens with a project-**shape** check before anything is written: a single app
keeps `docs/mockups/` and `T01`, while a multi-app or multi-module project (more than one
`com.android.application` module, several app targets in an Xcode workspace or `.sln`, or an
existing `docs/INDEX.md`) switches to `docs/apps/<app>/mockups/` and app-prefixed task
numbers — so a second app's screen of the same name never overwrites the first.

Each profile also ends with a **Shipping it** section, so the platform-specific release path
is reachable from the same place: on Android that is the `/play-store:*` and `/portfolio:*`
chain below; on iOS, macOS, Windows and Linux it is what that store or installer actually
demands — notarization, MSIX signing, an AppStream metainfo file for Flathub — stated plainly,
since no command set covers those here; and on the two web profiles it is whatever the repo
already deploys with.

A PRD that targets two platforms gets one mockup per platform
(`<screen>-web.html`, `<screen>-mobile-web.html`) and one set of UI tasks per platform, with
shared data and domain tasks left unprefixed.

## What makes it different

- **Mockup is a gate, not an option.** `/break-task` won't break a screen into tasks until
  it has an approved mockup.
- **`/revise` reports impact before it changes anything.** PRD sections, mockups, tasks
  (done and pending), and affected commits — listed before any file is touched.
- **Nothing is deleted.** Superseded tasks are marked `⚠️ SUPERSEDED`, not removed. Old mockups
  and PRDs move to `archive/`, not overwritten.

## Not the same as...

Spec Kit, ShipSpec, and others do PRD → tasks → code well, with more mature tooling. Mock-First
adds the visual gate and the change-impact command. If you don't need those, use them — they're
more mature. Full comparison in [docs/COMPARISON.md](docs/COMPARISON.md).

## Android multi-module variant

For an existing Android project organized as multiple Gradle modules and multiple apps (an
"apps factory"), install `android-factory@mock-first` — see
[`variants/android-factory/`](variants/android-factory/). It adds
`/android-factory:adopt` (one-time bootstrap that scans `settings.gradle`/`build.gradle` and
builds a module → app dependency map at `docs/INDEX.md`) and `/android-factory:new-app`, and
scopes the rest to `app:<name>`, `core:<module>`, or `module:<:gradle:path>` so a
shared-module change can be reported against every app that depends on it. What the base
commands and `platforms/android.md` already cover — the mockup, the phase order, the
module-scoped build — is not duplicated here; each variant command is a delta on its base
counterpart.

Every module gets its own documentation folder automatically — `PRD.md` (product scope),
`MODULE.md` (responsibility, dependencies, public API surface, folder layout, build command),
and `TASKS.md`. `/android-factory:docs` generates and refreshes them from the Gradle and source
scan; `--check` runs a read-only audit for modules without docs, orphaned docs, changed
dependencies, and stale entries. The other commands keep it in sync on their own: a module
created during `/android-factory:coding` is registered and documented before the commit, and its
`MODULE.md` is staged alongside the code that changed it.

## Play Store companion (Android)

`play-store@mock-first` ([`variants/play-store/`](variants/play-store/)) adds a second
command set for the same multi-app project: capture screenshots at Play Store sizes, render them into marketing
images with device frame, background, and caption, write the store listing per locale, and
audit it for ASO. Start with `/play-store:doctor`, which checks that the JDK, Android SDK,
emulator, Node.js, and Playwright are installed and prints install commands for whatever
is missing. Then `/play-store:capture`, `/play-store:enhance`, `/play-store:listing`, and
`/play-store:aso` take one app module from raw ADB captures to an uploadable
`fastlane/metadata/android/` folder and a scored ASO report.

Two commands then drive the consoles through Claude in Chrome, in the browser where you are
already signed in. `/play-store:admob <app>` creates the AdMob app and one ad unit per format
the code actually loads, writes the ids into the git-ignored `local.properties`, proves they
reach the release manifest, and with `--gdpr` attaches the app to the consent message.
`/play-store:console <app>` creates the app in Play Console and transcribes the listing and
the App content answer sheet into it — declarations, content rating, data safety, store
settings, and the listing text and graphics per locale — stopping before testers and the
bundle upload. `/play-store:signing <app>` makes and verifies the app's upload key, and
`/play-store:release <app>` — run on purpose — uploads the bundle, fills the release and
sends it for review, then creates the in-app products. `/play-store:ship <app>` runs the
whole store half in order.

For a new app from scratch, `/android-factory:build-app "<brief>" --ref <app>` runs PRD →
mockups → tasks → code → release smoke test in one pass, taking the recommended option at
each gate and recording those decisions, and stops once for you to try the app.
Shared settings (key folder, git org, support email, tester list) live in
`~/.claude/mock-first/publisher.yml`.

`portfolio@mock-first` ([`variants/portfolio/`](variants/portfolio/)) closes the loop: `/portfolio:publish <app>`
turns that listing and those images into a portfolio entry on a personal Astro site (one
Markdown file per locale plus a cover, validated against the site's content-collection
schema, committed in the site repo), `/portfolio:privacy <app>` writes the app's privacy
policy page from what the code actually does (permissions, SDKs, accounts, local data)
along with a Play Console Data Safety summary, and `/portfolio:sync` reports which apps
have no entry yet or an entry older than its sources.

## Configuration

Command files are plain markdown with YAML frontmatter (`description`, `allowed-tools`).
Edit them directly — under `commands/` for the base workflow, or
`variants/android-factory/` for the factory deltas — to match your stack's build commands,
commit message convention, or task phases. Anything that is true of one platform rather than
of the workflow belongs in `platforms/<platform>.md` instead; adding a fifth platform
(desktop, TV, watch) means writing one more profile there, with the same section headings,
and nothing else changes. See [docs/CONCEPT.md](docs/CONCEPT.md) for the
design rationale behind each command.

## FAQ

**Is this about test mocks (like Mockito or gomock)?** No. "Mock" here means UI mockup — the
visual sketch of a screen, reviewed in a browser before any code is written.

**Does `/coding` ask for confirmation on every file edit?** No — it asks once per task,
before committing. Pair it with an `allow`/`ask` permission split in `.claude/settings.json`
if you want fewer interruptions during implementation.

**Can I skip `/mockup`?** `/break-task` will tell you which screens are missing an approved
mockup and let you proceed anyway if you choose to.

**What if I already have a PRD?** `/prd` won't overwrite an existing `docs/PRD.md` — it asks
whether to add to it or archive it. For an Android apps-factory project that already has one
PRD for the whole factory, run `/android-factory:adopt` instead.

## License

MIT — see [LICENSE](LICENSE).
