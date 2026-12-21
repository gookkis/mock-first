---
description: Turn raw Simulator captures into App Store marketing screenshots (frame, background, caption) at the exact iPhone 6.9"/6.3", iPhone Duo outer/inner, iPad 13" and Apple Watch sizes, in a template kit picked for the app's category and confirmed by the owner, and build the product-page header and search-results creative assets (iOS 27+) inside Apple's safe areas
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(date*), Bash(mkdir*), Bash(ls*), Bash(cat*), Bash(node*), Bash(npx*), Bash(test*), Bash(cp*), Bash(sips*), Bash(python3*)
---

# Enhance — App Store screenshots from raw captures

Renders each capture in `docs/store/<app>/appstore/raw/<slot>/<locale>/` into a store image:
brand gradient, a short headline, the capture inside a device frame. HTML templates
screenshotted by Playwright — the same `docs/store/_tools/render.mjs` that
`/play-store:enhance` uses, so an app with an Android twin keeps one look on both stores.

| Slot | Output (portrait) | Template | Status |
|---|---|---|---|
| `iphone63` | **1206×2622** | `appstore-phone.html` (`scale` 0.9136) | required |
| `iphone69` | **1320×2868** | `appstore-phone.html` (`scale` 1) | optional |
| `duo-outer` | **1398×2034** | `appstore-duo.html`: `fs` 96, device `dt` 470, `dw`×`dh` 1040×1513 (the capture's own 0.687 ratio, nothing cropped) | required (owner rule: every app ships Duo-ready) |
| `duo-inner` | **2853×2007** (landscape — the Simulator opens that way; 2007×2853 portrait is also accepted) | `appstore-duo.html`: `fs` 120, device `dt` 520, `dw`×`dh` 1960×1379 | required (owner rule) |

`appstore-duo.html` = the phone template's headline/sub/device with every length a job var
(`w`, `h`, `fs`, `dt`, `dw`, `dh`) and the device box in the capture's ratio; write it when
missing. Both displays upload as one `APP_IPHONE_DUO` set (outer 01–03, inner 04–06).
| `ipad13` | **2064×2752** | `appstore-ipad.html` | required when the app runs on iPad |
| `watch` | **416×496** (or 422×514) | none — `plain`: the capture with its alpha removed. Apple shows Watch shots as bare screens; a frame or caption at this size is unreadable | required when the app ships a Watch app |

App Store Connect rejects any other size for a slot. Output is PNG or JPEG, RGB, **no
alpha** (`format: "jpeg"` guarantees that). Both Duo slots upload into the **one** iPhone Duo
set (`APP_IPHONE_DUO`) — order the files so the set reads as one story (e.g. outer
`01–03`, inner `04–06`).

Creative assets (product page header, search results) are a separate output: see
"Creative assets" below.

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--locale <xx>` | Only this locale. |
| `--device <slot>` | Only this slot. Repeatable. |
| `--style bleed\|clean\|tilt\|plain` | Default `bleed` (device cut off at the bottom). `plain` = the raw capture with its alpha channel removed (`sips -s format jpeg -s formatOptions 95 <in> --out <out>.jpg`), nothing else. |
| `--vary` | Alternate layouts screen by screen (bleed → clean → tilt), first one a hero with the app icon. Default when `theme.yml` has `vary: true`. |
| `--kit <name>` | A template kit (Step 1b): `studio`, `arcade`, `ledger`, `pulse`, `calm`, `bright`. Saved to `theme.yml` as `kit:`; `--kit list` prints the catalogue and stops. |
| `--screen <id>` | Only this screen. |
| `--png` | PNG instead of JPEG. |
| `--dry-run` | Write the job file and stop. |
| `--creative` | Only the header / search-results assets. |
| `--no-creative` | Skip them (default: build them when `raw/creative/` exists). |

**No look argument** (none of `--style`, `--kit`, `--vary`) and no `kit:` in `theme.yml`:
Step 1b picks the kit for the app's App Store category, renders a preview and asks the owner
to confirm it before the whole set is rendered.

## Absolute rules

- **Never touch `raw/`.** Write to `out/`.
- **Captions describe what the screenshot shows.** No claim the app does not deliver
  (guideline 2.3.1), no prices, no "free" if anything is paid, **no ranking, award or
  rating** the app has not earned ("#1", "Editors' Choice", "5 stars"), no other platform
  (Android, Google Play — guideline 2.3.10), no Apple device names or Apple trademarks used as
  decoration, no copyrighted characters.
- **Device frames are generic.** Draw a rounded-rectangle frame in CSS. Do not use Apple's
  marketing device images unless the owner downloaded them from Apple's design resources
  and accepted their licence; never another vendor's phone.
- **Headline ≤ 5 words** (`bleed`, `tilt`) or ≤ 7 (`clean`).
- **Look at every output** with the Read tool. A clipped headline, a frame hiding content,
  or an `OVERFLOW` line from `render.mjs` is a failure: shorten and re-render.
- Never install anything from here; missing Playwright → `/app-store:doctor --fix`.
- Run `date +%Y-%m-%d` for the date.

## Step 1 — Inputs

1. `raw/<slot>/<locale>/index.json` from `/app-store:capture`. None → stop and point to it.
2. Theme: `docs/store/<app>/appstore/theme.yml`, else `docs/store/<app>/theme.yml` (the
   Android twin's, same keys as `/play-store:enhance` Step 2: `font`, `bg1`, `bg2`, `text`,
   `accent`, `frame`, `style`, `vary`). Neither → derive from the asset catalog's
   `AccentColor` and write `appstore/theme.yml`.
3. Captions: `docs/store/<app>/appstore/captions.<locale>.yml`:
   ```yaml
   home:    { headline: "Retro look in", highlight: "one tap", sub: "40+ styles from film to 8-bit" }
   result:  { headline: "Before and", highlight: "after", sub: "Slide to compare" }
   ```
   Missing → draft from the screen and the listing's keywords (`keywords.*.md`), write the
   file, and use it. `highlight` (optional) is the keyword, drawn after the headline with the
   accent underline. Translate per locale;
   never leave English captions in another locale's set.

## Step 1b — Template kit (picked by category, confirmed by the owner)

A **kit** is a complete look for the set: background mode, decoration, display font and the
layout of every screen position. Kits render with `kit.html` (written exactly as in `/play-store:enhance` Step 4, like `render.mjs`), any portrait size, so
the Play and App Store sets of one app can share a kit. They follow the patterns the paid
template galleries sort by App Store category (cinematic full-bleed for photo apps,
candy-bright bands for games, flat colour with callouts for finance, a device spanning two
screenshots for fitness, soft light sets for productivity). Kits are original CSS, never copied
artwork or a named product's look.

| Kit | Mode | Decor | Font | Layouts by position (1 → 6, then repeat 2 → 6) | Fits |
|---|---|---|---|---|---|
| `studio` | `dark` (near-black, brand glows) | `blobs` | theme | `hero, cinema, callout, tilt, cinema, float` | Photo & Video / Photography, Graphics & Design / Art & Design, Video players & editors, Entertainment (streaming) |
| `arcade` | `pop` (flat brand colour) | `sparkles` | Baloo 2 | `hero, band, tilt, band, callout, band` | Games, Kids / Family, Entertainment (playful), Comics |
| `ledger` | `solid` (flat bg1) | `none` | Inter | `hero, callout, float, callout, tilt, float` | Finance, Business, Shopping, Developer Tools, Medical |
| `pulse` | `dark` | `sparkles` | Archivo | `spread-l, spread-r, band, callout, bleed, tilt` | Health & Fitness, Sports |
| `calm` | `pastel` (white tinted by bg1/bg2, dark text) | `blobs` | DM Sans | `hero, float, callout, float, bleed, float` | Productivity, Utilities / Tools, Reference, Lifestyle, Weather, Navigation / Maps, Books, News, Personalization |
| `bright` | `gradient` (bg1 → bg2) | `blobs` | theme | `hero, bleed, float, tilt, callout, bleed` | Education, Social / Communication, Travel, Food & Drink, Music & Audio, and the fallback |

Layouts: `hero` (icon, big title, device), `bleed` (device cut off at the bottom), `float`
(whole device, smaller), `tilt` (−7°), `cinema` (the capture itself blurred and darkened as the
background), `band` (headline on a tilted accent band, uppercase), `callout` (device to the left,
a ringed circle magnifies a spot of the same capture), `spread-l`/`spread-r` (one big tilted
device across two neighbouring images: give both the same capture and one caption each).

Choosing:

1. An explicit `--kit`, `--style`, `--vary` or `--variants` wins; so does `kit:` in
   `theme.yml` (a choice already confirmed). Then skip the rest of this step.
2. Otherwise find the category: `appstore/connect.md` / `listing.md` "Category" (primary),
   else the Android twin's `console.md`, else the PRD's one-line description.
   Map it with the table; a category that fits two rows takes the first; nothing fits →
   `bright`.
3. Render a **preview** of the recommended kit and the runner-up (the next row a reasonable
   owner might want — e.g. `bright` for a photo app, `calm` for finance): the first three screens
   of the first locale on `iphone69` into `out/kit-preview/<kit>/`, plus one `contact.html` sheet per
   kit. Open both sheets.
4. **Ask** (AskUserQuestion, one question): the recommended kit first with "(Recommended)"
   and the category reason, the runner-up, and "Keep the current look" (the theme's
   `style`/`vary` on the `appstore-*.html` templates). Name the preview sheet paths in the question.
5. Write the answer to `theme.yml` as `kit: <name>` (or leave it out for "keep"), then render
   the whole set. Later runs reuse it without asking; `--kit` changes it.

Per screen, the caption file may add `layout:` (overrides the kit's position) and
`zoom: { x: 50, y: 35, w: 44 }` — the centre of the magnified spot and its width, in percent of
the capture — for `callout`. Without `zoom`, look at the capture and pick the detail the
headline names; never magnify empty space or the status bar.

## Step 2 — Tooling

1. `docs/store/_tools/render.mjs` — if missing, write it exactly as in `/play-store:enhance`
   Step 4 (the same file; do not fork it). It takes `width`/`height` per job, so App Store
   sizes need no change.
2. `docs/store/_tools/templates/appstore-phone.html` — if missing, write:

```html
<!doctype html>
<html><head><meta charset="utf-8">
<link href="https://fonts.googleapis.com/css2?family={{font}}:wght@500;800&display=swap" rel="stylesheet">
<style>
  /* Designed at 1320x2868; --s scales every length for 1206x2622 (s = 0.9136). */
  :root { --s: {{scale}}; }
  html, body { margin: 0; width: {{w}}px; height: {{h}}px; overflow: hidden; }
  body { position: relative; font-family: "{{font}}", -apple-system, system-ui, sans-serif; color: {{text}};
         background: linear-gradient(160deg, {{bg1}} 0%, {{bg2}} 100%); }
  body::before { content: ""; position: absolute; inset: 0;
         background: radial-gradient(calc(1100px*var(--s)) calc(900px*var(--s)) at 20% 0%, rgba(255,255,255,.18), transparent 60%); }
  .headline { position: absolute; top: calc(170px*var(--s)); left: calc(90px*var(--s)); right: calc(90px*var(--s));
         height: calc(300px*var(--s)); display: flex; align-items: flex-end; justify-content: center; text-align: center;
         font-size: calc(108px*var(--s)); font-weight: 800; line-height: 1.06; letter-spacing: -0.02em; }
  .headline em { font-style: normal; white-space: nowrap; box-shadow: inset 0 calc(-22px*var(--s)) 0 {{accent}}; }
  .sub { position: absolute; top: calc(500px*var(--s)); left: calc(130px*var(--s)); right: calc(130px*var(--s));
         height: calc(140px*var(--s)); text-align: center; font-size: calc(48px*var(--s)); font-weight: 500; line-height: 1.3; opacity: .88; }
  .device { position: absolute; left: 50%; background: {{frame}}; box-shadow: 0 calc(70px*var(--s)) calc(140px*var(--s)) rgba(0,0,0,.45);
         border-radius: calc(150px*var(--s)); padding: calc(26px*var(--s)); }
  .screen { width: 100%; height: 100%; border-radius: calc(124px*var(--s)); overflow: hidden; background: #000; }
  .screen img { display: block; width: 100%; height: 100%; object-fit: cover; object-position: top center; }
  .bleed .device { top: calc(720px*var(--s)); width: calc(1060px*var(--s)); height: calc(2300px*var(--s)); margin-left: calc(-530px*var(--s)); }
  .tilt  .device { top: calc(780px*var(--s)); width: calc(1060px*var(--s)); height: calc(2300px*var(--s)); margin-left: calc(-530px*var(--s)); transform: rotate(-6deg); }
  .clean .device { top: calc(700px*var(--s)); width: calc(900px*var(--s)); height: calc(1956px*var(--s)); margin-left: calc(-450px*var(--s)); }
  .hero .headline { top: calc(420px*var(--s)); font-size: calc(124px*var(--s)); }
  .hero .icon { position: absolute; top: calc(150px*var(--s)); left: 50%; width: calc(220px*var(--s)); height: calc(220px*var(--s));
         margin-left: calc(-110px*var(--s)); border-radius: 22.37%; overflow: hidden; box-shadow: 0 calc(20px*var(--s)) calc(50px*var(--s)) rgba(0,0,0,.35); }
  .hero .icon img { width: 100%; height: 100%; }
  .hero .sub { top: calc(760px*var(--s)); }
  .hero .device { top: calc(1000px*var(--s)); width: calc(960px*var(--s)); height: calc(2086px*var(--s)); margin-left: calc(-480px*var(--s)); }
  body:not(.hero) .icon { display: none; }
</style></head>
<body class="{{style}}">
  <div class="icon"><img src="{{icon}}" alt=""></div>
  <div class="headline" data-check="headline"><span>{{headline}} <em>{{highlight}}</em></span></div>
  <div class="sub" data-check="sub">{{sub}}</div>
  <div class="device"><div class="screen"><img src="{{shot}}" alt=""></div></div>
</body></html>
```

3. `docs/store/_tools/templates/appstore-ipad.html` — if missing, write it as a 2064×2752
   adaptation of the phone template: headline block `top: 180px; height: 300px;
   font-size: 120px`, sub at `top: 500px; font-size: 52px`, device `width: 1700px;
   height: 2266px; margin-left: -850px; top: 720px; border-radius: 90px; padding: 30px`,
   screen radius `64px` (iPad corners are flatter). Same variables, `--s` fixed at 1.

Existing template files are the owner's; never overwrite them.

## Step 3 — Jobs and render

1. One job per slot × locale × screen, written to `docs/store/<app>/appstore/.jobs.json`:
   ```json
   { "template": "../../_tools/templates/appstore-phone.html", "width": 1320, "height": 2868,
     "out": "out/iphone69/en-US/01-home.jpg", "format": "jpeg", "quality": 95,
     "vars": { "w": 1320, "h": 2868, "scale": 1, "style": "bleed", "font": "Inter", "bg1": "#1E3A8A",
               "bg2": "#7C3AED", "text": "#FFFFFF", "accent": "#F59E0B", "frame": "#0B0B0F",
               "headline": "Retro look in", "highlight": "one tap", "sub": "40+ styles from film to 8-bit" },
     "images": { "shot": "raw/iphone69/en-US/01-home.png", "icon": "../../../../<path to AppIcon 1024 png>" } }
   ```
   `iphone63`: width 1206, height 2622, `scale` 0.9136. `ipad13`: `appstore-ipad.html`,
   2064×2752. When the raw capture is from an older device (1290×2796, 2048×2732), render at
   that size instead — it is an accepted size for the same slot.
   `render.mjs` HTML-escapes every var, so markup in a caption shows as text: emphasis goes
   through `highlight`, never through tags.
2. **With a kit** (Step 1b): `kit.html` for `iphone63`, `iphone69`, `ipad13` and `duo-outer`, with
   the job vars of `/play-store:enhance` Step 5 ("With a kit"): canvas `w`/`h` = the slot size,
   `ar` = the capture's height ÷ width (2.174 iPhone, 1.333 iPad, 1.455 Duo outer), `rc` = `.13`
   iPhone, `.05` iPad, `.09` Duo outer. `duo-inner` is landscape: keep `appstore-duo.html` with
   the kit's colours (`pastel` → light `bg1`/`bg2` and dark `text`). The Duo set has only three
   positions per display, so the outer display takes positions 1–3 and the inner 4–6 of the kit
   sequence; a `spread` pair must not be split across the two displays.
3. `--vary`: screen 1 `hero` (icon + headline), then cycle `bleed`, `clean`, `tilt`, never
   the same layout twice in a row.
4. Run from the project root: `node docs/store/_tools/render.mjs docs/store/<app>/appstore/.jobs.json`.

## Creative assets — product page header and search results

Since iOS 27 / iPadOS 27 the App Store shows a **header** at the top of the product page and a
**search-results** asset in place of the first screenshots (also used when the app is
featured). Optional — without them search results show events, previews and screenshots —
but they are the largest thing a visitor sees, so build them by default. Specs from Apple's
*Creative assets specifications* page (read 2026-12-21; re-check before a release — the API
reference `GET /v1/appAssetLibraryRefData` is authoritative for accepted sizes):

| Asset | Aspect | Size (px) | Art safe area (w×h at x,y) | Format |
|---|---|---|---|---|
| `header` | 21:9 | **3840×1646** | 1646×661 at 1097,493 | **PNG** |
| `search` | 3:2 | **3840×2560** (min 1920×1280) | 2168×1030 at 836,765 (on 3840×2560) | PNG or JPEG |
| `universal` (one image for both) | 16:9 | **5244×2950** | 1402×962 at 1921,660 (above centre) | **PNG** |

- No alpha, no transparency. Everything outside the safe area is **auxiliary art** —
  atmosphere and background that may be cropped on any device or orientation.
- Video (5–30 s, 30/60 fps, `.mov/.m4v/.mp4`, same sizes, muted by default, loops) is allowed
  for header and search; this command makes still images only.
- Apple's guidance: **one clear idea**; the header sets the tone for a first-time visitor
  (brand, season, new content); the **search asset states the obvious** — what the app is,
  ideally showing the real interface or gameplay. Text only as a short phrase that adds to the
  picture, **localized for every locale**. Never: prices, discounts, URLs, ©, unearned awards
  or Apple recognitions, other platforms or stores, anything below a **4+** rating (even when
  the app is rated higher). The same 2.3 rules as screenshots apply.

Default set per locale: `header.png` + `search.png` (two images let the header carry the brand
and the search asset the UI). `theme.yml` `creative: universal` makes one `universal.png`
instead.

1. **Inputs**: theme, the app icon (1024), `raw/creative/<locale>/<id>.png` from
   `/app-store:capture`, or the slot capture `creative:` in `screens.yml` points to (portrait
   phone UI fits the search safe area beside the icon and phrase), and `creative:` in
   `captions.<locale>.yml`:
   ```yaml
   creative: { header: "Roll. Bank. Win.", search: "Classic 10000 dice, offline" }
   ```
   (≤ 5 words each; empty string = no text).
2. **Template** `docs/store/_tools/templates/appstore-creative.html` (write if missing; the
   owner's copy is never overwritten). One template, three `kind`s; every length comes from
   the job's `w`, `h` and safe area `sx`, `sy`, `sw`, `sh`, so nothing important can fall
   outside it:
   ```html
   <!doctype html>
   <html><head><meta charset="utf-8">
   <link href="https://fonts.googleapis.com/css2?family={{font}}:wght@600;800&display=swap" rel="stylesheet">
   <style>
     html, body { margin: 0; width: {{w}}px; height: {{h}}px; overflow: hidden; }
     body { position: relative; font-family: "{{font}}", -apple-system, system-ui, sans-serif; color: {{text}};
            background: radial-gradient(70% 90% at 50% 40%, {{bg1}} 0%, {{bg2}} 100%); }
     /* auxiliary art: soft light and a pattern that may be cropped anywhere */
     body::before { content: ""; position: absolute; inset: 0; opacity: .22;
            background: radial-gradient(circle at 20% 30%, {{accent}} 0, transparent 35%),
                        radial-gradient(circle at 85% 75%, {{accent}} 0, transparent 30%); }
     .safe { position: absolute; left: {{sx}}px; top: {{sy}}px; width: {{sw}}px; height: {{sh}}px;
            display: flex; align-items: center; justify-content: center; gap: calc({{sh}}px * .08); }
     .icon { height: calc({{sh}}px * .62); aspect-ratio: 1; border-radius: 22.37%; overflow: hidden;
            box-shadow: 0 calc({{sh}}px*.04) calc({{sh}}px*.1) rgba(0,0,0,.4); flex: none; align-self: flex-start; width: auto; }
     .icon img { width: 100%; height: 100%; display: block; }
     .phrase { font-weight: 800; font-size: calc({{sh}}px * .16); line-height: 1.05; max-width: 55%; }
     .shot { height: 100%; border-radius: calc({{sh}}px * .05); overflow: hidden; flex: none;
            box-shadow: 0 calc({{sh}}px*.04) calc({{sh}}px*.12) rgba(0,0,0,.45); }
     .shot img { height: 100%; display: block; }
     .search .icon { height: calc({{sh}}px * .34); }
     .search .side { display: flex; flex-direction: column; gap: calc({{sh}}px*.06); max-width: 34%; }
     .search .phrase { font-size: calc({{sh}}px * .11); max-width: none; }
     /* header / universal: big icon + phrase. search: small icon and phrase in a column + the UI. */
     .header .shot, .universal .shot, .header .side .icon, .universal .side .icon { display: none; }
     .search > .safe > .icon { display: none; }
     .guides .safe { outline: 6px dashed #ff2d55; }      /* check render only, never uploaded */
   </style></head>
   <body class="{{kind}} {{guides}}">
     <div class="safe">
       <div class="icon"><img src="{{icon}}" alt=""></div>
       <div class="side"><div class="icon"><img src="{{icon}}" alt=""></div>
         <div class="phrase" data-check="phrase">{{phrase}}</div></div>
       <div class="shot"><img src="{{shot}}" alt=""></div>
     </div>
   </body></html>
   ```
   `kind` = `header` or `universal` → icon + phrase; `search` → icon and phrase stacked on the
   left, the UI capture on the right.
3. **Jobs** (`.creative-jobs.json`), per locale, `format: "png"`:
   `header` → `w` 3840 `h` 1646 `sx` 1097 `sy` 493 `sw` 1646 `sh` 661;
   `search` → `w` 3840 `h` 2560 `sx` 836 `sy` 765 `sw` 2168 `sh` 1030 (`images.shot` =
   `raw/creative/<locale>/<id>.png` or `raw/<device>/<locale>/NN-<id>.png`); `universal` → `w` 5244 `h` 2950 `sx` 1921 `sy` 660
   `sw` 1402 `sh` 962. Out: `out/creative/<locale>/<kind>.png`.
4. **Check render**: the same jobs with `guides: "guides"` to `out/creative/_check/` —
   open each, every icon, word and UI edge must sit inside the dashed box. Then the real
   render; `sips -g pixelWidth -g pixelHeight -g hasAlpha` → exact size, `hasAlpha: no`
   (PNG from Playwright has no alpha on an opaque page; if `sips` says `yes`, re-save with
   `sips -s format png -s formatOptions default` after flattening:
   `sips -s format jpeg … && sips -s format png …`).
5. Hand-made key art from the owner (Apple's Figma/Photoshop/Pixelmator templates at
   `developer.apple.com/app-store/asset-best-practices/`) always wins: put it at
   `out/creative/<locale>/<kind>.png`, run only the size/alpha check, and skip the render.

Upload is `/app-store:connect` Step 8 (Asset Library image → placement
`PRODUCT_PAGE_HEADER_ASSET` / `APP_STORE_SEARCH_RESULTS_ASSET`, group `DEFAULT_PROFILE`);
check the result in App Store Connect's **Preview** for every device before submitting.

## Step 4 — Verify and report

1. Open every image. `sips -g pixelWidth -g pixelHeight -g hasAlpha` on one per slot: exact
   size, `hasAlpha: no`.
2. Write `out/<slot>/<locale>/index.json` (files in order, style, date). Duo: the outer
   and inner files must not share a number, so the combined set keeps its order.
3. Report slot × locale × screen → headline, layout, file. Then: App Store Connect order =
   file order; up to 10 per slot per locale; the first three are what search results show.
   Next: `/app-store:listing <app>` copies them next to the metadata.

## Re-runs

Deterministic; overwrites `out/`. Edit `theme.yml`, the captions or the templates and re-run.
