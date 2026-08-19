# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

`hadiahin.ajaaa_` is a **single-page marketing/catalog website** for an Indonesian
premium gift shop (artificial flower bouquets, money bouquets, graduation & snack
bouquets). There is no cart and no backend: every "order" action deep-links the
visitor into a pre-filled WhatsApp chat with the owner.

The entire site is one hand-written HTML file. There is **no build step, no package
manager, no test suite, and no CI**.

## Repository layout

```
index.html      # the whole site — markup, <style> blocks and <script> blocks inline (~750 lines)
images/         # local assets served relative to index.html
README.md       # one-line title only
```

`images/` currently holds `hero.webp`, `hero2.webp`, `produk1.jpg`, `produk2.webp`,
`produk4.jpg`, `produk5.jpg`. Only `hero.webp`, `produk1.jpg`, `produk4.jpg` and
`produk5.jpg` are referenced by `index.html`; `hero2.webp` and `produk2.webp` are
unused leftovers — don't assume a file is dead without grepping, and don't delete
these two without asking.

## Running it

Open `index.html` in a browser, or serve the folder so relative image paths resolve:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

An internet connection is required for the page to render correctly — Tailwind,
Google Fonts, and most catalog photos load from CDNs.

There is nothing to install, lint, or test. "Verifying a change" means loading the
page and checking it at both mobile and desktop widths (the layout is
mobile-first and every section has `md:` overrides).

## Structure of `index.html`

The file is organized as numbered comment-delimited sections, in this order:

1. `<head>` — Tailwind Play CDN + `tailwind.config` (custom `serif` / `sans` /
   `signature` font families), Google Fonts link.
2. `<nav>` — sticky navbar with logo and an "Order via WA" button.
3. `<section id="hero">` — full-viewport split hero. Left column: headline + three
   feature chips, with a CSS-keyframe background slideshow (`@keyframes bghero-fade`
   cycles `produk1.jpg` → `produk5.jpg` → `produk4.jpg`). Right column: three
   stacked, rotated photo cards with a `float-gentle` animation.
4. `<section id="katalog">` — the product catalog (see below).
5. `#lightboxModal` + its `<script>` — image zoom modal and `sendWaDirect()`.
6. Ordering-information callout ("Made by Order").
7. `<footer>` — shop description, opening hours, WhatsApp number, workshop address.
8. Floating WhatsApp button + `#waCardPopup` chat-style popup and its `<script>`.

`<style>` and `<script>` tags are deliberately placed next to the section they serve
rather than collected in `<head>`. Keep that convention when adding sections.

## The catalog

Three categories — **Buket Bunga**, **Buket Uang**, **Graduation & Snack** — with
six products each (18 total).

Tab switching is **CSS-only**: three sibling `<input type="radio" name="katalog-tabs">`
elements (`#tab-bunga`, `#tab-uang`, `#tab-graduation`) drive `<label>` buttons via
Tailwind `peer-checked/<name>:` variants, and a local `<style>` block reveals the
matching `.content-bunga` / `.content-uang` / `.content-graduation` grid with
`#tab-x:checked ~ .content-x { display: grid }`. No JavaScript is involved. If you
add a category you must add: the radio input, the label, a `:checked ~` rule, and the
content grid — and the radio inputs must stay siblings preceding the content divs.

Every product is a copy-pasted card. To add or edit one, duplicate a card and update
the four places the product data appears:

- `onclick="openLightbox('<image-url>', '<product name>')"` on the image wrapper
- `src` and `alt` on the `<img>`
- the badge `<span>`, the `<h4>` title, and the price `<p>`
- `onclick="sendWaDirect('<Category>', '<Product name>', '<Rp price>')"` on the button

The category string passed to `sendWaDirect` must match the tab label text
(`Buket Bunga`, `Buket Uang`, `Graduation & Snack`) — it is quoted verbatim into the
WhatsApp message. Prices are Indonesian-formatted strings, e.g. `Rp 145.000`.

An optional "🔥 Best" ribbon is the first `<div>` inside a card; the first card of
each category currently carries it.

Catalog photos are remote Unsplash URLs (`https://images.unsplash.com/photo-…?q=80&w=500&auto=format&fit=crop`)
and are placeholders. Real shop photos belong in `images/` and should be referenced
with relative paths, matching the hero.

## WhatsApp integration

All conversion paths funnel into WhatsApp. The number is **hard-coded in two places**:

- `sendWaDirect()` in the catalog script block
- `sendWaMessage()` in the popup script block

both as `const phone = "6285220648666";` (international format, no `+`). It also
appears in human-readable form in the footer as `0852-2064-8666`. **Change all three
together.** Messages are built as template literals, `encodeURIComponent`-ed, and
opened with `window.open(url, '_blank')` against `https://api.whatsapp.com/send`.

`toggleWaPopup()` shows/hides `#waCardPopup` by juggling Tailwind classes with a
`setTimeout` so the transition can run — the same show/hide idiom used by the
lightbox. Preserve the `hidden` → transform/opacity two-step if you touch it.

## Conventions

- **Language:** all user-facing copy, comments, and identifiers are Indonesian
  (`Katalog`, `kategori`, `namaProduk`, `harga`). Write new copy in Indonesian, in
  the same warm, casual "kak" register used by the WhatsApp templates.
- **Styling:** Tailwind utility classes only — no separate stylesheet. Brand colors
  are written as arbitrary values, not theme tokens: `#9d224e` (primary maroon),
  `#801b3f` / `#6b1332` (darker), `#D4AF37` / `#B8860B` (gold), `#FFF0F3` (blush
  background), `#25D366` (WhatsApp green). Reuse those literals rather than inventing
  near-matches.
- **Custom CSS** is only for what Tailwind can't express — keyframes and the
  `:checked ~` tab rules. Keep it in the section-local `<style>` block.
- **JavaScript** is plain global functions wired with inline `onclick` handlers.
  There are no modules, no listeners registered in JS, and no framework. Match that
  style; don't introduce a build tool or dependency to make a small change.
- Tailwind is loaded from the **v3 Play CDN**. A few classes in the file are v4-only
  or invalid and silently do nothing (`shadow-xs`, `shadow-2xs`, `scale-98`,
  `py-0.2`, `pattern-wa`). Don't copy them into new markup; if you fix them, verify
  the visual result rather than assuming intent.

## Known issues

- There is a stray `Zor` token in the lightbox `<script>` (just after `openLightbox`,
  around `index.html:566`). Function declarations are hoisted, so the page still
  works, but it throws an uncaught `ReferenceError` in the console on every load.
  Deleting that line is a safe fix.
- `openLightbox` adds `opacity-100` to a modal that keeps its `opacity-0` class;
  the result depends on Tailwind's class ordering. Removing `opacity-0` alongside
  adding `opacity-100` is the sturdier form.
- The catalog's product data is duplicated across the markup rather than driven by
  data, so a price change means editing two spots in one card. If a change touches
  many products at once, prefer a careful scripted edit over hand-editing 18 cards.

## Git workflow

- Default branch is `main`; the remote is `github.com/wawangindriawan-ai/hadiahin.ajaaa`.
- Work on a feature branch and push with `git push -u origin <branch>`.
- Do not open a pull request unless explicitly asked.
- Since a single file holds the entire site, keep commits scoped to one concern and
  describe the affected section (hero, katalog, footer, WA popup) in the message.
