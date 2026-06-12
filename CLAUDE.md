# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Project overview

This repo is a **single-page, static marketing/contact website** for *Asik
Jewelry* — a family jeweler in the Downtown LA Jewelry District (Booth B6,
637 S Hill St, Los Angeles, CA 90014). The page presents a hero, a contact
section with store info + an embedded map + a "request a quote" form, a
"collections" showcase, and a footer.

The entire site is **one self-contained file**: `index.html`. There is no
build step, no package manager, no framework, and no backend. HTML, CSS
(inside a single `<style>` block), and JavaScript (inside a single inline
`<script>` block) all live in that one file.

## Repository layout

```
.
├── index.html   # The complete website — markup, styles, and scripts
└── CLAUDE.md    # This file
```

That's it. If you find yourself adding a build tool, bundler, or framework,
stop and confirm with the user first — it would be a significant departure
from the current zero-dependency approach.

## Tech stack

- **HTML5**, semantic markup (`<header>`, `<main>`, `<section>`, `<footer>`).
- **Vanilla CSS** in a single `<style>` block (no preprocessor, no Tailwind).
  - Uses CSS custom properties (design tokens) defined in `:root`.
  - Responsive via `@media(min-width: …)` breakpoints (mobile-first).
  - Respects `prefers-reduced-motion`.
- **Vanilla JavaScript** in a single inline `<script>` (no libraries, no
  modules, no `npm`).
- **Google Fonts**: `Cormorant Garamond` (serif) and `Jost` (sans),
  loaded via `<link>`. External resources also include a Google Maps embed
  `<iframe>`.

## How to run / preview

It's a static file — just open it. Any of these work:

```bash
# Open directly
xdg-open index.html        # Linux
open index.html            # macOS

# Or serve it locally (recommended so the map iframe + fonts behave)
python3 -m http.server 8000   # then visit http://localhost:8000
```

There are **no tests, no linters, and no CI** configured. "Verifying" a
change means opening the page in a browser and visually checking the
affected section, ideally at both mobile and desktop widths.

## Key conventions

When editing `index.html`, match the existing style closely:

### CSS

- **Use the design tokens** in `:root` rather than hardcoding values.
  The palette is powder-blue / slate / warm-gold on near-white "paper":
  - Color: `--paper`, `--ink`, `--ink-soft`, `--powder`, `--powder-deep`,
    `--mist`, `--mist-2`, `--slate`, `--slate-deep`, `--gold`, `--line`.
  - Type: `--serif` (Cormorant Garamond), `--sans` (Jost).
  - Effects: `--shadow-sm`, `--shadow-md`, `--r` (border-radius).
- **Headings use the serif** (`var(--serif)`), body copy uses the sans.
- The CSS is organized top-to-bottom by page region with `/* ---- region ---- */`
  comment banners (background, header, hero, contact, collections, footer,
  reveal). Keep new rules within the matching section.
- Spacing/typography lean on `rem` and `clamp()` for fluid scaling; prefer
  those over fixed `px` for layout sizing.
- Mobile-first: base styles target small screens; layering up happens in
  `@media(min-width: …)` queries. Main breakpoints in use: `560px`, `760px`,
  `880px`, `900px`.

### HTML

- Sections are delimited by `<!-- ====== NAME ====== -->` comment banners.
- In-page navigation relies on anchor IDs: `#top`, `#visit`, `#message`,
  `#collections`. Keep these IDs stable — the nav links and CTAs point at them.
- Accessibility matters here and should be preserved: `aria-label`s on nav
  and brand, `aria-hidden` on decorative SVG icons, `role="status"` +
  `aria-live="polite"` on the form confirmation, `:focus-visible` outlines,
  and `loading="lazy"` on the map iframe.
- External links use `target="_blank" rel="noopener"`.
- SVG icons are inline (stroke-based, `stroke="currentColor"`), so they
  inherit color from CSS. Follow that pattern for new icons.

### JavaScript

All behavior is unobtrusive progressive enhancement in the closing
`<script>`; the page is fully readable with JS disabled. Current scripts:

1. **Header shadow on scroll** — toggles `.scrolled` on `#hdr` past 8px.
2. **Reveal-on-scroll** — an `IntersectionObserver` adds `.in` to `.reveal`
   elements as they enter the viewport (and respects reduced motion via CSS).
3. **Open/Closed status chip** — computes store hours in
   `America/Los_Angeles` (Mon–Sat, 10:30–17:00) and updates `#openChip`.
   If you change the posted hours, update **both** the visible "Hours" text
   *and* this logic (`day >= 1 && day <= 6 && mins >= 630 && mins < 1020`).
4. **Quote form** — `#quoteForm` has **no backend**. On submit it validates
   client-side, hides the form, and shows the `#formSuccess` confirmation
   that nudges the user toward the Instagram DM. If you wire up real
   submission, preserve this graceful fallback.

## Business facts referenced across the page

These literal values appear in multiple places — if one changes, grep for
all occurrences and update them together:

- **Address:** 637 S Hill St, Booth B6, Los Angeles, CA 90014
  (header brand, contact card, map iframe `q=`, directions link, footer).
- **Phone:** (213) 623-5407 / `tel:+12136235407` (contact card, footer).
- **Hours:** Mon–Sat 10:30–5:00, closed Sundays (contact text + JS logic).
- **Social / DM links:** Instagram `@asikjewelry`, `ig.me/m/asikjewelry`
  (primary CTA target — used by the header CTA, hero, form note, success
  panel, every collection brick, and the footer), Facebook, Yelp.
- **Established:** 1947 (header, footer); footer copyright year `© 2026`.

## Git & workflow

- Active development branch for current work: **`claude/claude-md-docs-tc9jzv`**.
- Commit with clear, descriptive messages; push with
  `git push -u origin <branch-name>`.
- **Do not** open a pull request unless the user explicitly asks for one.
- Because everything is in one file, keep diffs focused and edits surgical —
  small, well-scoped changes are easy to review.
