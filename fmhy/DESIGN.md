---
version: alpha
name: Swarm Directory
description: A librarian's index for the free internet — monochrome slate chrome, one accent rail, emoji taxonomy, star-only emphasis.
colors:
  primary: "#78B3E2"
  primary-strong: "#5D99DA"
  primary-soft: "#A2CCEB"
  ink: "#0F172A"
  secondary: "#98989F"
  tertiary: "#C4B5FD"
  neutral: "#1A1A1A"
  surface-sunken: "#171717"
  surface-raised: "#202127"
  tile-surface: "#2B2E36"
  important-surface: "#2D2737"
  text-primary: "#DFDFD6"
  divider: "#2E2E32"
  border: "#3C3F44"
  selection: "#355697"
  accent-cyan: "#47CAFF"
  tip-surface: "#0C2A20"
  tip-ink: "#B0EBC9"
  warning-surface: "#403207"
  warning-ink: "#F9DE88"
  danger-surface: "#3F060A"
  danger-ink: "#F7C1BC"
  info-surface: "#202E4B"
  info-ink: "#C8DFF4"
  alt-button-surface: "#484848"
  alt-button-ink: "#F0EEEE"
  scrim: "#000000"
typography:
  display:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 700
    lineHeight: 64px
    letterSpacing: "-0.4px"
  h1:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: "-0.64px"
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: "-0.48px"
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: "-0.2px"
  body:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
  list:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  link-name:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 24px
  label:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 24px
  label-strong:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 24px
  micro:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: "0.05em"
  nav:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 24px
  code:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 24px
rounded:
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  pill: 20px
  full: 999px
spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  xxxl: 64px
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.text-primary}"
    typography: "{typography.body}"
  nav-bar:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-primary}"
    height: 64px
    padding: "{spacing.lg}"
  nav-wordmark:
    textColor: "{colors.text-primary}"
    typography: "{typography.label-strong}"
    height: 64px
  nav-link:
    textColor: "{colors.secondary}"
    typography: "{typography.nav}"
    padding: "{spacing.sm}"
    height: 64px
  nav-link-active:
    textColor: "{colors.primary}"
    typography: "{typography.nav}"
    height: 64px
  search-trigger:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    height: 40px
    padding: "{spacing.sm}"
  search-keycap:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.primary-soft}"
    typography: "{typography.micro}"
    rounded: "{rounded.sm}"
    size: 20px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.label-strong}"
    rounded: "{rounded.pill}"
    height: 40px
    padding: "{spacing.lg}"
  button-primary-hover:
    backgroundColor: "{colors.primary-strong}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    height: 40px
  button-secondary:
    backgroundColor: "{colors.alt-button-surface}"
    textColor: "{colors.alt-button-ink}"
    typography: "{typography.label-strong}"
    rounded: "{rounded.pill}"
    height: 40px
    padding: "{spacing.lg}"
  hero-title:
    textColor: "{colors.primary}"
    typography: "{typography.display}"
  hero-tagline:
    textColor: "{colors.secondary}"
    typography: "{typography.h2}"
  hero-glow:
    backgroundColor: "{colors.accent-cyan}"
    rounded: "{rounded.full}"
    size: 320px
  eyebrow-badge:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xs}"
  section-label:
    textColor: "{colors.text-primary}"
    typography: "{typography.h3}"
  category-card:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.lg}"
    height: 222px
  category-card-hover:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.primary}"
    rounded: "{rounded.xl}"
    height: 222px
  category-icon-tile:
    backgroundColor: "{colors.tile-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.md}"
    size: 48px
  category-title:
    textColor: "{colors.text-primary}"
    typography: "{typography.label-strong}"
  category-copy:
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
  sidebar:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-primary}"
    width: 272px
    padding: "{spacing.xl}"
  sidebar-group:
    textColor: "{colors.text-primary}"
    typography: "{typography.label-strong}"
    padding: "{spacing.xxs}"
  sidebar-link:
    textColor: "{colors.secondary}"
    typography: "{typography.label}"
    height: 32px
  sidebar-link-active:
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    height: 32px
  sidebar-indicator:
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.xs}"
    width: 2px
    height: 20px
  legend-row:
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
  toggle-track:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.secondary}"
    rounded: "{rounded.full}"
    width: 40px
    height: 22px
  toggle-thumb:
    backgroundColor: "{colors.text-primary}"
    rounded: "{rounded.full}"
    size: 20px
  toc-title:
    textColor: "{colors.text-primary}"
    typography: "{typography.label-strong}"
    height: 32px
  toc-link:
    textColor: "{colors.secondary}"
    typography: "{typography.label}"
    height: 32px
  toc-link-active:
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    height: 32px
  doc-h1:
    textColor: "{colors.primary}"
    typography: "{typography.h1}"
  doc-h2:
    textColor: "{colors.text-primary}"
    typography: "{typography.h2}"
    padding: "{spacing.lg}"
  doc-h3:
    textColor: "{colors.text-primary}"
    typography: "{typography.h3}"
    padding: "{spacing.xs}"
  doc-body:
    textColor: "{colors.secondary}"
    typography: "{typography.body}"
  doc-link:
    textColor: "{colors.primary}"
    typography: "{typography.body}"
  link-row:
    textColor: "{colors.text-primary}"
    typography: "{typography.list}"
    padding: "{spacing.xxs}"
  link-row-name:
    textColor: "{colors.primary}"
    typography: "{typography.link-name}"
  platform-icon:
    textColor: "{colors.text-primary}"
    size: 19px
  inline-code:
    backgroundColor: "{colors.tile-surface}"
    textColor: "{colors.primary}"
    typography: "{typography.code}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs}"
  code-block:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-primary}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  callout-tip:
    backgroundColor: "{colors.tip-surface}"
    textColor: "{colors.tip-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  callout-warning:
    backgroundColor: "{colors.warning-surface}"
    textColor: "{colors.warning-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  callout-danger:
    backgroundColor: "{colors.danger-surface}"
    textColor: "{colors.danger-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  callout-info:
    backgroundColor: "{colors.info-surface}"
    textColor: "{colors.info-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  callout-important:
    backgroundColor: "{colors.important-surface}"
    textColor: "{colors.tertiary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  pager-link:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm}"
  feedback-widget:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md}"
  footer:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.secondary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xl}"
  divider:
    backgroundColor: "{colors.divider}"
    height: 1px
  hairline:
    backgroundColor: "{colors.border}"
    height: 1px
  text-selection:
    backgroundColor: "{colors.selection}"
    textColor: "{colors.text-primary}"
  modal-scrim:
    backgroundColor: "{colors.scrim}"
    textColor: "{colors.text-primary}"
---

## Overview

Swarm Directory is the visual language of a **curated link index**: a directory
that wins by being trustworthy and scannable, not by being decorative. It is
built for a page that holds 300–1600 links without becoming noise.

Three ideas carry the whole system:

1. **Chrome is monochrome, the accent is a rail.** Every surface is a step on a
   near-black ladder (`#171717` → `#1A1A1A` → `#202127` → `#2B2E36`). Exactly one
   accent hue appears, and it appears only on things you can act on or follow:
   links, active nav, the primary button, the active rail.
2. **Taxonomy is emoji, emphasis is a star.** Categories, indexes, section links
   and recommendations are marked with platform emoji (📚 🌐 🔁 ⭐ 🎮), never with
   coloured chips or badges. Recommendation is the only "hot" signal on the page
   and it costs one glyph, not a component.
3. **Density is the product.** Row rhythm is 24px line-height with 8px between
   rows, no dividers between list items, no per-row cards. Rules appear only
   where structure changes: under the page title, above each `h2`.

Voice: lowercase product names, sentence-case descriptions, `-` between a link
name and its one-line gloss. The interface never explains itself twice.

## Colors

### The surface ladder

Four rungs, each one step of lightness, all near-neutral with a warm text tint:

- **neutral `#1A1A1A`** — page canvas. Also the text colour on the primary
  button (paired with `ink #0F172A` for the button label, which is a slate ink,
  not the page black).
- **surface-sunken `#171717`** — persistent chrome: nav bar, sidebar, footer,
  code blocks. Chrome reads as *recessed*, never raised.
- **surface-raised `#202127`** — anything you can click or read as a unit:
  category cards, the search trigger, the keycap, the toggle track.
- **tile-surface `#2B2E36`** — one more step, only for the 48px icon tile and
  inline code. This is the lightest surface in the system; nothing goes above it
  except overlays.

Depth is **lightness, not shadow**. A raised card and the page differ by 6% of
luminance; that is enough at this density and keeps 300-row pages calm.

### The accent

- **primary `#78B3E2`** — the slate-blue that makes the site recognisable. Link
  text, active nav, active sidebar/TOC item, the 2px active rail, the primary
  button fill, the `h1` colour and its underline.
- **primary-strong `#5D99DA`** — hover fill for the primary button. Darker, not
  lighter: hover on a light accent means *commit*, so the fill deepens.
- **primary-soft `#A2CCEB`** — low-emphasis accent for keycap text and the
  keyboard-hint glyphs. Never for body copy.
- **ink `#0F172A`** — the only text colour allowed on an accent fill
  (7.94:1 on `primary`). White on the accent fails AA at 3.0:1 and is banned.
- **tertiary `#C4B5FD`** — violet. Used exactly once: the `important` callout
  ink and the first stop of the hero gradient. It is not a second brand colour.

The accent is **one hue at three rungs** (`primary-soft` → `primary` →
`primary-strong`) plus a deep rung `#437CCB` used only for pressed states and
light-mode text links. Do not introduce a fourth hue for UI.

### Text

- **text-primary `#DFDFD6`** — headings, link rows, nav wordmark. Warm off-white,
  not pure white; pure white is reserved for the toggle thumb.
- **secondary `#98989F`** — body copy, descriptions, nav links, sidebar links
  (6.07:1 on the canvas).
- `#6A6A71` exists in the source as a third text rung and **must not be used for
  copy** — it measures 3.24:1 on `#1A1A1A`. Keep it for chevrons, carets and
  other non-text glyphs.

### Semantic callouts

Five tinted surfaces, each a low-alpha wash composited onto the canvas, with a
matching ink. They are the only place saturated colour is allowed to fill area:

- tip `#0C2A20` / `#B0EBC9` — "this is the good one"
- warning `#403207` / `#F9DE88` — "read before you click"
- danger `#3F060A` / `#F7C1BC` — "this will hurt you"
- info `#202E4B` / `#C8DFF4` — neutral note, accent-tinted
- important `#2D2737` / `#C4B5FD` — violet, for editorial priority

Borders on callouts are 1px at ~35% of the ink hue; the fill alone is enough to
separate them from the page, so the border is optional at small sizes.

### Light mode

Light mode is the same system inverted, and the accent must be **darkened for
text** — the light-mode brand `#5D99DA` only reaches 3.0:1 on `#F8FAFC`:

- canvas `#F8FAFC`, chrome `#EEF2F5`, raised `#F6F6F7`, tile `#E7E8EC`
- text `#0F172A` / `#334155` / `#64748B` (17.1 / 9.9 / 4.55:1)
- accent fill `#5D99DA`, accent **text** `#2F6FA8` (5.07:1), pressed `#437CCB`
- primary button: fill `#5D99DA`, label `#FFFFFF` — acceptable only at 14px/600
  on a solid fill, and only because the light-mode button sits on `#F8FAFC`.

### Theme matrix

The product ships 11 accent themes × 3 display modes (light / dark / AMOLED).
Only the accent rungs change; the surface ladder and type scale are constant.
`AMOLED` collapses the ladder to `#000000` page + `#121212` chrome.

| Theme | accent | hover | pressed | soft |
|---|---|---|---|---|
| Swarm (default) | `#78B3E2` | `#5D99DA` | `#437CCB` | `#A2CCEB` |
| Turquoise | `#49D3E9` | `#0FB3CC` | `#0F8DA9` | `#6DE3F3` |
| Carnation | `#F87272` | `#EF4343` | `#DC2828` | `#FCA6A6` |
| Cerise | `#F27891` | `#E63D64` | `#D52A5A` | `#F7ABBA` |
| Meadow | `#3CCD93` | `#19BE81` | `#0B8E60` | `#73E2B2` |
| Merlin | `#FAC114` | `#E7B008` | `#C89704` | `#FDD049` |
| Blue violet | `#7C82FE` | `#5550F7` | `#5241EC` | `#A3AEFF` |
| Catppuccin | `#CBA6F6` | `#7C3AED` | `#AD82DF` | `#35274A` |
| Halloween (seasonal) | `#FB923C` | `#FDBA74` | `#F97316` | `#A78BFA` |
| Monochrome | `#FFFFFF` | `#E0E0E0` | `#CCCCCC` | `#333333` |
| Monolith | `#F42A8B` | `#3A0CA3` | `#005EFF` | `#2A1730` |

Rules that survive every theme: a theme may also change the **surface tint**
(Catppuccin `#1F1E2E`, Halloween `#17141A`, Monolith `#06070B`) and may remove
effects entirely (Monolith drops all shadows and the hero gradient) — but it may
never change spacing, radii, or the type scale.

## Typography

Inter, with a system fallback stack. Weights used: 400, 500, 600, 700. Nothing
else, no italics.

- **display 56/64 · 700 · -0.4px** — hero product name only, rendered as
  gradient text (`#C4B5FD 30% → #7BC5E4`, 120deg). One per site.
- **h1 32/40 · 600 · -0.64px** — page title. Always the accent colour, always
  underlined. The underline is the identity move: it makes a link index read like
  a reference book's page header.
- **h2 24/32 · 600 · -0.48px** — section. Carries a 1px `divider` rule **above**
  it with 24px padding, so sections are separated by a line, never by space
  alone. Margin 48px top / 16px bottom.
- **h3 20/28 · 600 · -0.2px** — subsection, no rule, 32px top margin.
- **body 16/28 · 400** — paragraphs, secondary colour.
- **list 16/24 · 400** — link rows. Tighter than body on purpose: rows are read
  as a list, not as prose.
- **link-name 16/24 · 700** — the link text itself inside a row.
- **body-sm 14/24 · 500** — card descriptions, footer, legend, pager.
- **label 14/24 · 500** and **label-strong 14/24 · 600** — nav, sidebar, TOC.
- **micro 11/16 · 600 · 0.05em uppercase** — appearance-panel section labels
  only ("Color Themes"). Never for content.
- **code 14/24** — mono stack (`ui-monospace, Menlo, Monaco, Consolas`), inline
  code tinted with the accent on `tile-surface`.

Letter-spacing is negative on every heading rung and zero on body. Numerals are
tabular only inside code and dates.

## Layout

Fixed measurements, all verified on the live site at 1600px:

- **nav** 64px tall, full-bleed, chrome colour, no border, no blur. Links are
  64px tall so the whole bar is a hit target.
- **sidebar** 272px wide, chrome colour, 64px top padding (under the nav), 32px
  horizontal, 96px bottom.
- **content column** 688px — the reading measure. Everything long-form lives
  here; it never widens past 688px even on a 4K display.
- **TOC (aside)** 224px, separated by a 1px `divider` on its left, 16px inset.
- **container** 1376px (1440px max) centred; page gutters 32 / 48 / 64px at
  sm / md / lg.
- **category grid** 4 columns, each item padded 8px so the visible gutter is
  16px. Card is 276×222 with 24px padding; the grid is deliberately
  *not* full-bleed to the container — it is inset by one card's padding.
- **rhythm** 4px base. Rows: 24px line-height + 8px gap. Section: 48px above,
  16px below an `h2`. Card internals: icon 48 → 20px → title 24 → 8px → copy.

Responsive rules: the sidebar becomes an overlay sheet below 960px and the grid
drops 4 → 2 → 1 column at 960 / 640px. The nav never shrinks below 64px and
never wraps: the link row collapses into a 40px hamburger (20px glyph, 8px
radius) that opens the same sidebar sheet, and below 640px the search trigger
moves into that sheet instead of competing with the wordmark.

## Elevation & Depth

There are no drop shadows in the base theme. Depth is expressed by:

1. **surface lightness** (the 4-rung ladder above);
2. **a 1px hairline** in `border #3C3F44` where a surface meets a different
   surface — nav bottom edge, TOC rail, pager outline, toggle track;
3. **a self-coloured 1px border on cards**: the card's border is the same value
   as its own fill, so hover can swap only `border-color` to the accent with no
   layout shift and no lift. This is the signature interaction.
4. **one blurred glow**, hero only: a 320px circle of `accent-cyan` with
   `blur(44px)` sitting behind the hero mark.

Shadow is allowed in exactly two places: the search overlay (`0 8px 32px` at 40%
black) and the appearance panel (`0 4px 16px` at 25%). Anything else that wants
a shadow wants a lighter surface instead.

## Shapes

- **Pills for actions**: buttons are 40px tall with a 20px radius — a true pill,
  not a rounded rectangle. Nothing else in the system is a pill except the
  toggle track and thumb.
- **12px for containers** (cards, feedback widget), **8px for controls** (search
  trigger, callout, pager, keycap parent), **6px for the icon tile**, **4px for
  inline code**, **2px for the active rail**.
- The active-state rail is a 2px × 20px bar, radius 2px, sitting left of the
  active sidebar row — the only "indicator" in the system.
- Icons are glyphs, not illustrations: 19px for platform marks (≈1.2em, so they
  track the 16px text they sit in), 24px inside a 48px tile, 16px in the nav.

## Components

**nav-bar** — 64px chrome strip, wordmark 16/600, links 14/500 at 12px padding,
search trigger 40px tall with an 8px radius and a `⌘K` keycap. Active link turns
`primary`; the bar itself never changes.

**search-trigger** — the only input-looking control in the chrome: raised
surface, no border until focus, placeholder in `secondary`, keycap right-aligned
in `micro`. Clicking it opens a modal with `modal-scrim`; the modal is the only
shadowed surface.

**button-primary** — accent fill, `ink` label, pill, 40px, 20px horizontal
padding. One per view. Hover deepens to `primary-strong`; there is no border and
no shadow, so the button reads as a hole cut in the page rather than a chip
sitting on it.

**button-secondary** — `#484848` fill with `#F0EEEE` label, same geometry as the
primary. Used for the secondary half of a hero action pair and for the feedback
widget's action. It is a *neutral* fill, not a tint of the accent — secondary
actions never carry brand colour.

**hero-title / hero-tagline** — display gradient text over a 24/500 tagline in
`secondary`, with a `hero-glow` circle behind the mark. The gradient is the only
place two hues meet, and it is the only gradient in the product.

**category-card** — raised surface, 12px radius, 24px padding, self-coloured
1px border, 222px tall so a row of four aligns even when descriptions wrap to
different lengths. Inside: 48px icon tile (6px radius, `tile-surface`), 20px gap,
16/600 title, 8px gap, 14/500 description in `secondary`, clamped to two lines.
Hover swaps the border to `primary` and does nothing else.

**sidebar** — chrome surface; group labels 14/600 in `text-primary`, links
14/500 in `secondary` at 32px height, active link in `primary` with the 2px
rail. Emoji sit before group labels, not before every row. The sidebar also
carries the **legend** (three rows: 🌐 Indexes, 🔁 Section Links, ⭐
Recommendations) and the **filter toggles**, because in this product the legend
is navigation, not documentation.

**link-row** — the atomic unit of the whole site. `li` at 16/24, 8px apart, no
bullets, no dividers, left-padded 24px so every name starts in the same column.
Order inside a row is fixed:
`glyph slot → bold link name → " - " → one-line gloss → " / " → platform icons`.
The 24px glyph slot is reserved on **every** row: ⭐ for recommended, 🌐 for an
index/reference, 🔁 for an internal section jump, and empty for a normal entry —
an unmarked row keeps the slot blank rather than outdenting its name. (The source
site lets unmarked rows slide left; reserving the slot is the correction, because
a directory's value is a readable name column.) Platform icons (Windows / macOS /
Linux / GitHub / Discord / Telegram / Reddit) are 19px monochrome glyphs in
`text-primary`, except social/source icons which take `primary` when they are
the row's only outbound link.

**callout-*** — 8px radius, 16px padding, 14/24 text, title line at 14/600 with
an 8px gap to the icon. Five variants only (tip, warning, danger, info,
important); no custom colours.

**doc-h1 / doc-h2 / doc-h3** — see Typography. `h1` is accent + underlined;
`h2` has the divider rule above; `h3` has none. Anchor links appear on hover as
a small `#` in `secondary`, offset -20px into the gutter.

**pager-link** — 8px radius, 1px hairline, 12/16 padding, 14/500: a label line
("Previous") in `secondary` and a title line in `text-primary`.

**toggle-track / toggle-thumb** — 40×22 track, 999px radius, raised surface with
a hairline; 20px white thumb, no shadow. Checked state fills the track with the
accent. Used for the sidebar's "Toggle Starred / Toggle Indexes" filters.

**footer** — chrome surface, 32px padding, 14/500 `secondary`, one line of
provenance plus a revision hash. No columns, no link farm.

## Do's and Don'ts

**Do**

- Keep the accent for things that can be clicked or followed, and for the `h1`.
- Use emoji for taxonomy (categories, indexes, sections, stars) and never for
  decoration.
- Reserve ⭐ for recommendation; a page with 40 stars has no stars.
- Put a 1px rule above every `h2` and nowhere else in long-form content.
- Make cards 222px tall so grid rows align regardless of copy length.
- Set the card border to its own fill so hover is a colour swap, not a jump.
- Darken the accent when it becomes text (`#2F6FA8` in light mode).
- Use `ink #0F172A` on any accent fill; white on accent is banned.
- Let chrome recede: nav, sidebar and footer are always the sunken rung.

**Don't**

- Don't add a second brand hue; violet is only the `important` ink and the hero
  gradient's first stop.
- Don't put shadows on cards, buttons, nav or sidebar.
- Don't wrap rows in individual cards or add dividers between list items.
- Don't use `#6A6A71` for text — it fails AA at 3.24:1.
- Don't use pure white `#FFFFFF` for copy; it is the toggle thumb's colour.
- Don't centre body copy; only the hero and the "or browse these pages" label
  are centred.
- Don't let the content column exceed 688px.
- Don't introduce a third text size between 14px and 16px, or between 24px and
  32px; the ramp is deliberately gapped.
- Don't animate anything except colour and border-colour (250ms ease). No
  translate, no scale, no parallax.

## Sources

Measured from `fmhy.net` (VitePress 2 + UnoCSS + Vue) on 2026-10-31: 24 pages
crawled (home, 13 category pages, beginners guide, posts index + 2 posts, search,
startpage, feedback, FAQ, selfhosting, contributing, backups, wallpapers), the
CSS bundle (`style.DCgPgcQc.css`, 469 KB) frequency-counted, and all 11 themes ×
3 display modes read from computed CSS custom properties at runtime.

The source runs a seasonal Halloween preset in October, which is why a first
visit renders a warm cream canvas with an orange accent. The canonical identity
documented above is the default **Swarm** preset; the Halloween row in the theme
matrix is its seasonal override, and the cream/orange values are not part of the
base palette.
