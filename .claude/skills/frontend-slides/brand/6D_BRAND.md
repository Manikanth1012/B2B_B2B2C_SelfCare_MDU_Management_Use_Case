# 6D Technologies Brand Rules for HTML Decks

This file is the **highest-priority design instruction** in the frontend-slides skill. When it conflicts with anything else in the skill (Design Aesthetics, STYLE_PRESETS.md, bold-template-pack, html-template.md, animation-patterns.md), **this file wins**.

It is the HTML translation of the 6D PPTX brand guidelines (`outputs/6D_Brand_Guidelines_PPTX.md`). The 1920×1080 stage equals a 13.333″×7.5″ PowerPoint slide, so **1″ = 144 px and 1 pt = 2 px**.

## 1. Files to include in every 6D deck

Inline all three into the deck's single `<style>` block, in this order:

1. `../viewport-base.css`: fixed 16:9 stage (mandatory, unchanged)
2. `6d-brand.css`: colour and type tokens plus every slide component
3. `6d-logos.css`: 6D and AARYA logos embedded as data URIs

Use `6d-starter.html` as the structural reference: copy its markup patterns and its controller script. Add the skill's inline-editing feature as usual. Do **not** link any web font, Fontshare, Google Fonts or CDN stylesheet.

## 2. Colours: these and nothing else

| Token | Hex | Use |
|---|---|---|
| `--c-navy` | `#0D1B4B` | Dark slide backgrounds, section bars, navy cards and callouts, table headers |
| `--c-royal` | `#1565C0` | Content-slide header bar, KPI numbers, shapes |
| `--c-orange` | `#F4651F` | Callouts, kickers, highlights, CTA, thin rule. Use sparingly. |
| `--c-teal` | `#00B4D8` | Infinity / product and technology accents only |
| `--c-white` | `#FFFFFF` | Light slide background, text on dark |
| `--c-ink` | `#1A237E` | Body text on white |
| Neutrals | `#5E6B7E` `#9AA5B5` `#CCCCCC` `#F2F4F8` `#E8EEF8` | Secondary text, muted text on navy, borders, panels, alternating rows |

No other hues: no purple, green, red or gradients outside this palette. For charts, use navy, royal, orange and teal in that order, then tints of the same.

## 3. Typography: Calibri only

- Stack: `Calibri, Carlito, "Segoe UI", Arial, sans-serif`. Carlito has the same letter widths as Calibri, so layouts hold on Linux and Mac.
- Bold (700) for titles and headers, Regular (400) for body, Italic only for taglines, captions and source notes.

| Role | PPTX | Stage px | Class / token |
|---|---|---|---|
| Cover title | 36–44 pt | 72–88 (default 84) | `.cover h1` |
| Section header | 24–28 pt | 48–56 | `.section-divider h2`, `--fs-section` |
| Content title in header bar | about 26 pt | 52 | `.header-bar h2` |
| Body | 13–16 pt | 26–32 (default 28) | `--fs-body` |
| Captions / footnotes | 10–12 pt | 18–24 | `--fs-caption`, `.caption` |

Never set body text below 24 px, or captions below 18 px.

## 4. Layout: the sandwich structure, strictly

**Dark cover, then light content slides (with dark section dividers between parts), then a dark closing slide.**

| Slide | Class | Required elements |
|---|---|---|
| Cover | `.slide.dark.cover` | Navy background with skyline overlay at 10–20% opacity (`::before`, vector default; pass a real photo via `--skyline`). 6D logo centred in the upper third. Product badge centred. White title, thin orange `.rule`, subtitle, then meta line (customer, date, classification). |
| Content | `.slide.light` | Full-width Royal Blue `.header-bar` (152 px, about 1.05″): eyebrow and white title on the left, product logo, divider and 6D white logo on the right. Content in `.body`. `.slide-footer` with source, `© 6D Technologies | Confidential`, page number. |
| Section divider | `.slide.dark.section-divider` | Navy, orange section number, white bold title centred, thin orange rule. |
| Closing | `.slide.dark.closing` | 6D logo centred, white title, orange rule, contact line, orange `.cta`. |

**Logos**
- On navy or royal blue use `logo-6d-white`. On white use `logo-6d`. `logo-aarya` works on both.
- Header bar: 68 px tall (0.47″), within the 0.45–0.5″ guideline.
- Dark slides: 112 px tall. The PPTX guideline says 1.0–1.2″ (144–173 px) for a *stacked* lockup. The only asset available is a horizontal 480×87 wordmark, which blurs when enlarged past about 120 px. Use up to 144 px once a high-resolution or SVG logo is supplied.
- Infinity has no logo file yet: use the `.product-word` text lockup (teal dot plus "Infinity"). The same goes for Lynx and other products without a file.
- Never put the logo only in a corner on the cover.

**Components** (all in `6d-brand.css`): `.card` (orange/navy/royal/teal top accent, alternate orange and navy), `.callout` (navy "verdict", or `.orange` for a CTA), `.kpi`, `table.brand` (navy header, white and `#E8EEF8` rows, `#CCCCCC` borders, `Table X: Title` caption below), `.timeline`, `ul.brand` (square orange markers), `.chip`, `.kicker`, `.tagline`, `.grid-2/3/4`, `.split`.

**Composition**
- One dominant structure per slide: cards, or a timeline, or KPIs plus a table. Never all at once.
- Every content slide gets a tagline (the italic "so what") unless it is a pure diagram.
- No text-only slides: every content slide has a structural element (cards, table, KPI, timeline, callout, diagram or image).
- Card body text: 12 words or fewer. Callout body: 18 words or fewer. Split rather than shrink.

## 5. Motion

Restrained and corporate. Only the `.reveal` fade-and-rise with small staggers from `6d-brand.css`. No particles, custom cursors, 3D tilt, parallax, glitch or typewriter effects, and no magnetic buttons. `prefers-reduced-motion` stays honoured via viewport-base.css.

## 6. Content and compliance

- Default classification is **Confidential**: keep `© 6D Technologies | Confidential` in every content-slide footer and in the cover meta line, unless the user states another classification (e.g. "Standard" or "Public").
- Quantified claims need a source in the slide footer. Use placeholders such as `[XX%]` rather than inventing figures.
- Name the company "6D Technologies" in the deck. The legal entity "Six Dee Telecom Solutions Private Limited" is only for legal or contract slides.
- Do not show customer logos or names unless the user supplies them and confirms they may be shown.

## 7. Avoid

Fonts other than Calibri/Carlito. External font or CDN links. Colours outside §2. Decorative title underlines (the orange `.rule` is a divider between title and subtitle on dark slides, not an underline on content titles). Unicode bullet glyphs. Text-only slides. A light cover or closing slide. Template or style names rendered on slides.
