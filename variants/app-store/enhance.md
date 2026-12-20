---
description: Turn raw Simulator captures into App Store marketing screenshots (frame, background, caption) at the exact iPhone 6.9"/6.3" and iPad 13" sizes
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
| `ipad13` | **2064×2752** | `appstore-ipad.html` | required when the app runs on iPad |

App Store Connect rejects any other size for a slot. Output is PNG or JPEG, RGB, **no
alpha** (`format: "jpeg"` guarantees that).

## Arguments

| Argument | Meaning |
|---|---|
| `<app>` | Required. |
| `--locale <xx>` | Only this locale. |
| `--device <slot>` | Only this slot. Repeatable. |
| `--style bleed\|clean\|tilt\|plain` | Default `bleed` (device cut off at the bottom). `plain` = the raw capture with its alpha channel removed (`sips -s format jpeg -s formatOptions 95 <in> --out <out>.jpg`), nothing else. |
| `--vary` | Alternate layouts screen by screen (bleed → clean → tilt), first one a hero with the app icon. Default when `theme.yml` has `vary: true`. |
| `--screen <id>` | Only this screen. |
| `--png` | PNG instead of JPEG. |
| `--dry-run` | Write the job file and stop. |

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
2. `--vary`: screen 1 `hero` (icon + headline), then cycle `bleed`, `clean`, `tilt`, never
   the same layout twice in a row.
3. Run from the project root: `node docs/store/_tools/render.mjs docs/store/<app>/appstore/.jobs.json`.

## Step 4 — Verify and report

1. Open every image. `sips -g pixelWidth -g pixelHeight -g hasAlpha` on one per slot: exact
   size, `hasAlpha: no`.
2. Write `out/<slot>/<locale>/index.json` (files in order, style, date).
3. Report slot × locale × screen → headline, layout, file. Then: App Store Connect order =
   file order; up to 10 per slot per locale; the first three are what search results show.
   Next: `/app-store:listing <app>` copies them next to the metadata.

## Re-runs

Deterministic; overwrites `out/`. Edit `theme.yml`, the captions or the templates and re-run.
