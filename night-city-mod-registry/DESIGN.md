---
version: alpha
name: Night City Mod Registry
description: mod.io's Cyberpunk 2077 game hub — an industrial dark-mode content registry where a single acid-yellow rail carries all the brand energy, and dense mod cards do the talking.
colors:
  # Base surfaces (near-black ladder, sampled from the live page)
  ink: "#000000"
  surface: "#141414"
  surface-raised: "#1C1C1C"
  surface-hover: "#242424"
  surface-sunken: "#0E101A"

  # Brand accent — Cyberpunk 2077's signature acid yellow
  primary: "#FCEE0A"
  accent: "#FCEE0A"
  accent-hover: "#FFF33B"
  accent-pressed: "#D8CC00"
  accent-ink: "#000000"

  # Text
  text: "#FFFFFF"
  text-secondary: "#C9C9C9"
  text-muted: "#9CA3AF"
  text-disabled: "#8A8A8A"
  text-on-accent: "#000000"

  # Lines & overlays
  border: "rgba(255,255,255,0.10)"
  border-strong: "rgba(255,255,255,0.22)"
  border-accent: "#FCEE0A"
  scrim: "rgba(0,0,0,0.70)"
  scrim-soft: "rgba(0,0,0,0.50)"

  # Semantic (used sparingly, never for brand)
  danger: "#F47067"
  success: "#8DDB8C"
  info: "#66A3FF"
  warning: "#EFB96C"

typography:
  display:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 3.5rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.025em"
  h1:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 2.5rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.025em"
  h2:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 2rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.02em"
  h3:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 1.5rem
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  h4:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  h5:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 1rem
    fontWeight: 500
    lineHeight: 1.3
  body-lg:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.45
  meta:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.4
  label-caps:
    fontFamily: SuisseIntl, Montserrat, Segoe UI, Roboto, Ubuntu, Helvetica, Arial, sans-serif
    fontSize: 0.75rem
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "0.1em"
    fontFeature: "'tnum' 1"

rounded:
  none: 0px
  xs: 3px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  card: 8px
  pill: 9999px
  rail: 0px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 40px
  section: 56px
  gutter: 24px
  rail-width: 56px
  header-height: 64px

components:
  rail:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.text-on-accent}"
    width: 56px
    rounded: "{rounded.rail}"
  rail-icon-button:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    size: 40px
    rounded: "{rounded.md}"
  rail-icon-button-hover:
    backgroundColor: "{colors.accent-pressed}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.md}"
  topbar:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.text}"
    height: 64px
  search-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 12px
  search-field-focus:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.text-on-accent}"
    typography: "{typography.h5}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.accent-hover}"
    textColor: "{colors.text-on-accent}"
    rounded: "{rounded.md}"
  button-primary-active:
    backgroundColor: "{colors.accent-pressed}"
    textColor: "{colors.text-on-accent}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.h5}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 12px
  button-secondary-hover:
    backgroundColor: "{colors.surface-hover}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.text-secondary}"
    rounded: "{rounded.md}"
    padding: 8px
  button-subscribe:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text}"
    typography: "{typography.h5}"
    rounded: "{rounded.md}"
    height: 36px
    padding: 12px
  button-subscribe-hover:
    backgroundColor: "{colors.surface-hover}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
  button-outline-accent:
    backgroundColor: "transparent"
    textColor: "{colors.accent}"
    rounded: "{rounded.md}"
    padding: 12px
  mod-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
    padding: 16px
  mod-card-hover:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text}"
    rounded: "{rounded.card}"
  mod-card-title:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    typography: "{typography.h5}"
  tag-pill:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text-secondary}"
    typography: "{typography.meta}"
    rounded: "{rounded.pill}"
    height: 24px
    padding: 8px
  filter-row:
    backgroundColor: "transparent"
    textColor: "{colors.text-secondary}"
    typography: "{typography.body-sm}"
    height: 32px
  filter-row-active:
    backgroundColor: "transparent"
    textColor: "{colors.text}"
    typography: "{typography.body-sm}"
  checkbox:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.accent}"
    size: 16px
    rounded: "{rounded.xs}"
  dropdown:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-secondary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    height: 36px
    padding: 12px
  dropdown-active:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
  section-header:
    backgroundColor: "transparent"
    textColor: "{colors.text}"
    typography: "{typography.h4}"
  section-header-link:
    backgroundColor: "transparent"
    textColor: "{colors.accent}"
    typography: "{typography.meta}"
  stat-chip:
    backgroundColor: "transparent"
    textColor: "{colors.text-muted}"
    typography: "{typography.meta}"
  cookie-banner:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-secondary}"
    rounded: "{rounded.lg}"
    padding: 16px
  tooltip:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.text}"
    typography: "{typography.meta}"
    rounded: "{rounded.sm}"
    padding: 8px
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
  divider-strong:
    backgroundColor: "{colors.border-strong}"
    height: 1px
  divider-accent:
    backgroundColor: "{colors.border-accent}"
    height: 3px
  modal-scrim:
    backgroundColor: "{colors.scrim}"
    textColor: "{colors.text}"
  modal-scrim-soft:
    backgroundColor: "{colors.scrim-soft}"
    textColor: "{colors.text}"
  thumbnail-placeholder:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.text-muted}"
    rounded: "{rounded.md}"
  button-secondary-disabled:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-disabled}"
    rounded: "{rounded.md}"
  toast-danger:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.danger}"
    rounded: "{rounded.md}"
    padding: 12px
  toast-success:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.success}"
    rounded: "{rounded.md}"
    padding: 12px
  toast-info:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.info}"
    rounded: "{rounded.md}"
    padding: 12px
  toast-warning:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.warning}"
    rounded: "{rounded.md}"
    padding: 12px
  badge-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.text-on-accent}"
    typography: "{typography.meta}"
    rounded: "{rounded.pill}"
    height: 20px
    padding: 8px
---

## Overview

This is the visual language of **mod.io's Cyberpunk 2077 game hub** — a storefront
for user-generated content where the *game* supplies the drama and the *registry*
supplies the calm. Two ideas hold the whole system together:

1. **A black canvas with a yellow spine.** The page is almost entirely `#000000`
   and `#141414` — near-black, not "dark gray", so mod artwork burns bright
   against it. One structural element carries 100% of the brand energy: the
   fixed 56px acid-yellow (`#FCEE0A`) icon rail on the far left. Nothing else
   in the chrome competes with it.
2. **Density over decoration.** The product is a list of hundreds of items that
   people scan, filter, and compare. Cards are information-dense: thumbnail,
   title, author, date, two-line description, tag pills, three stats, one
   action. There are no hero gradients, no glassmorphism, no rounded-blob
   shapes. Every pixel that isn't a thumbnail is doing retrieval work.

The result reads as **industrial, high-contrast, and faintly dangerous** — the
Cyberpunk 2077 palette (black + acid yellow + hot accent reds in the artwork)
filtered through a disciplined, Tailwind-derived grid. It is a AAA game
storefront that behaves like a database.

The tone to protect: **cold, precise, confident.** If a new screen needs a
gradient to feel exciting, the design has failed — the content is supposed to
be the excitement.

## Colors

The palette is a **surface ladder plus one accent**. Learn the ladder and the
rest follows.

**Surfaces (use in this order, never skip a rung without reason)**

- **Ink `#000000`** — the page background and the top bar. True black is
  deliberate: it makes thumbnails look like they're floating in a dark room, and
  it hides the seams between edge-to-edge image rows. Do not substitute
  `#0A0A0A` "for comfort" — the contrast with `#141414` cards is what defines
  the whole layout.
- **Surface `#141414`** — cards, search field, dropdowns, secondary buttons,
  the cookie banner. This is the default "object" color. Roughly 8% lightness
  above ink: enough separation to read as a plane, not enough to look gray.
- **Surface raised `#1C1C1C`** — the Subscribe button inside a card, popovers,
  tooltips, and any object that sits *on* a card. One rung up keeps nested
  elements legible without borders.
- **Surface hover `#242424`** — hover state for any of the above. Hover is a
  *surface* change, never a color hue change.

**Accent `#FCEE0A` — "Relic Yellow"**

Sampled from the live page, this is Cyberpunk 2077's own acid yellow. Its job
is narrowly defined:

- The left icon rail (the only large accent area on the site).
- Exactly **one** primary action per view — "Add" in the header, "Allow All" in
  a consent dialog. If two yellow buttons are visible, one of them is wrong.
- Active/selected indicators: checked checkbox fills, the chevron on a section
  header, the left border of an active filter.
- Small emphasis text: section "See all" links, active tab underline.

Never use it for body text, large headings, or borders on neutral containers.
Yellow on black at 3.5rem would shout; at 12px it *points*.

**Text**

- **`#FFFFFF`** — mod titles, section headers, active nav item, primary button
  labels on dark. Pure white, no tinting.
- **`#C9C9C9`** — author names, descriptions, filter labels. The workhorse.
- **`#9CA3AF`** — stats (downloads, size, likes), counts next to filters,
  timestamps, placeholder text. Anything that should be *findable but not
  read first*.
- **`#8A8A8A`** — disabled controls and truly non-interactive hints (kept at ~4.9:1 so disabled text is still legible against `#141414`).

**Borders & scrims**

Borders are **white at low alpha**, never a solid gray hex — this keeps them
correct over both `#000` and `#141414`:

- `rgba(255,255,255,0.10)` — the default hairline on cards, pills, inputs.
- `rgba(255,255,255,0.22)` — hover/focus hairline, or a divider that must read.
- `rgba(0,0,0,0.50)` / `0.70` — scrims under modals and over thumbnail bottoms
  (a bottom-up gradient so the title never fights a bright screenshot).

**Semantic colors** (`#F47067` danger, `#8DDB8C` success, `#66A3FF` info,
`#EFB96C` warning) exist for badges and toasts only. They never appear in
navigation, cards, or section chrome. A storefront that turns red for a failed
download and stays black everywhere else feels *engineered*, which is the point.

### Contrast notes

- White on `#141414` ≈ 15.8:1 — comfortable for long scanning.
- `#9CA3AF` on `#141414` ≈ 6.4:1 — passes AA for the 12px metadata it's used for.
- Black on `#FCEE0A` ≈ 17.4:1 — the primary button is the highest-contrast pair
  on the page. That's intentional: the action should be the loudest thing.
- Yellow text on `#000` ≈ 16.9:1, safe, but reserve it for small elements; large
  yellow type vibrates against black at this saturation.

## Typography

**SuisseIntl** (a neo-grotesque, served as woff2 with Regular/Medium/Bold) is the
only family. Fallbacks step down through Montserrat → Segoe UI → Roboto →
system sans. A monospace stack exists for one job only: displaying file sizes,
hashes, and version strings in mod metadata.

**The scale is 1rem-anchored and aggressively negative-tracked at display
sizes.** Headings sit at `line-height: 1` and `letter-spacing: -0.025em` —
headlines are set tight and dense, like a spec sheet, not airy like a magazine.

| Token | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| `display` | 3.5rem | 700 | -0.025em | Game title on a landing hero |
| `h1` | 2.5rem | 700 | -0.025em | Page title ("44 mods") |
| `h2` | 2rem | 700 | -0.02em | Game name in a detail header |
| `h3` | 1.5rem | 700 | -0.02em | Modal titles, collection names |
| `h4` | 1.25rem | 700 | -0.01em | Row headers ("Most Downloaded") |
| `h5` | 1rem | 500 | 0 | **Card titles, button labels** |
| `body-lg` | 1.125rem | 400 | 0 | Long descriptions, guides |
| `body-md` | 1rem | 400 | 0 | Default body |
| `body-sm` | 0.875rem | 400 | 0 | Filter labels, dropdowns |
| `meta` | 0.75rem | 400 | 0 | Stats, dates, tag pills |
| `label-caps` | 0.75rem | 500 | 0.1em | Overline labels, table headers |

**Weight discipline:** only three weights exist — 400, 500, 700. There is no
600 and no 800. Hierarchy comes from *size and color*, not from stacking
weights. A card title is 500 white; its author line is 400 `#C9C9C9`; its stats
are 400 `#9CA3AF`. That three-step ramp is the entire information hierarchy and
it must never be replaced with bold-everything.

**Uppercase** is allowed only in `label-caps` (with `0.1em` tracking) and in
game-platform badges. Never uppercase a card title or a button.

**Numbers** in stat rows and counts use `font-feature: 'tnum'` so columns of
download counts align. This is a subtle but load-bearing detail — the page is a
table of numbers pretending to be cards.

**Truncation:** descriptions clamp at 2 lines, titles at 2 lines, tag rows at
one line with a `+ N more` suffix. Never let a card grow because one mod has a
novel for a description.

## Layout

**Structure:** fixed 56px yellow rail → 64px black top bar → optional 40px
in-game nav strip (Featured / Mods / Collections / Guides) → content area with
a fixed 260px filter column and a fluid card grid.

- **Rail:** fixed, full height, `z-index` above content. Icons are 40px hit
  targets with 8px gaps, centered horizontally, dark-on-yellow. It never
  scrolls and never collapses on desktop; below 768px it becomes a bottom tab
  bar.
- **Top bar:** 64px, `#000`, no border — the surface change alone separates it.
  Left cluster is game identity (tile, name, platform icons, count badge);
  right cluster is search + one primary action + auth. Search is capped at
  ~420px and never grows past 40% of the bar.
- **Filter column:** 260px, no panel background. Filters sit directly on black
  with 24px between groups and 32px rows. Collapsible sections remember state.
- **Grid:** CSS Grid, 4 columns ≥1440px, 3 at 1024–1439, 2 at 640–1023, 1 below
  640. Gap is `24px` both axes (`{spacing.gutter}`). Cards are equal height
  within a row via `align-items: stretch` — a shared bottom edge is what makes
  the grid read as a grid.
- **Max content width:** 1680px, centered, with 32px side padding. On ultrawide
  displays the extra space goes to gutters, not to wider cards.

**Spacing rhythm:** 4 / 8 / 12 / 16 / 24 / 32 / 40 / 56. Everything is a
multiple of 4. Card internal padding is 16px; the thumbnail bleeds to the card
edge (negative margin) so images feel full-bleed while text stays padded.
Section spacing is 56px — generous enough that rows of cards group visually
without dividers.

**No decorative dividers between sections.** Section headers (`h4` white) plus
56px of air do the job. A horizontal rule in this system looks like a bug.

## Elevation & Depth

This design is **almost flat, and depth is expressed by surface lightness plus a
single soft shadow.** There is no glass, no blur, no glow.

- **Resting cards:** no shadow. `#141414` on `#000000` is enough separation.
- **Hovered card:** background lifts to `#1C1C1C` and gains
  `4px 4px 16px rgba(0,0,0,0.10)` — a *down-right* offset shadow, which reads
  as a physical tile lifting off a surface rather than a floating panel. Keep it
  subtle; the surface change carries the interaction.
- **Popovers / dropdown menus / tooltips:** `#1C1C1C` +
  `0 10px 15px rgba(0,0,0,0.50)` + `1px` border at `rgba(255,255,255,0.10)`.
  These are the only elements allowed to look "lifted".
- **Modals:** scrim `rgba(0,0,0,0.70)`, panel `#141414`, radius 8px, no border.
  The scrim does all the work.
- **Image overlays:** a bottom-up gradient from `rgba(0,0,0,0.70)` to
  transparent, 40% of the thumbnail height, so white text or badges placed on
  artwork always clear contrast.

**Rule:** if you're tempted to add a shadow to create hierarchy, use a lighter
surface or more space instead. Shadows are reserved for things that literally
overlay other content.

## Shapes

- **Cards & panels:** 8px radius. Consistent across cards, modals, cookie
  banner, and the game tile. This is the system's signature softness — one
  value, used everywhere.
- **Controls (buttons, inputs, dropdowns, search):** 6px. Slightly tighter than
  cards so controls feel mechanical while containers feel soft.
- **Checkboxes & small chips:** 3–4px. Near-square; a checkbox should never
  look like a pill.
- **Tag pills:** fully rounded (`9999px`), 24px tall, 8px horizontal padding.
  Pills are the only fully-round shape in the system, which is exactly why they
  read as "tags" at a glance.
- **Avatars & game tiles:** square with 8px radius, never circles. Circular
  avatars are the one thing this design deliberately refuses — everything is a
  tile.
- **The rail:** 0 radius, square, full-height. Its hard edge against the
  rounded cards is the system's main shape tension.

**Never:** super-ellipse "squircle" radii, 24px+ card radii, or radius mixing
within a single card (thumbnail top corners must match the card exactly, so
the image clips cleanly).

## Components

### Icon rail
The brand. 56px wide, `#FCEE0A`, full height, fixed. 40px icon buttons in
`#000` at 90% opacity, 8px vertical gaps, 24px top padding. Active item gets a
`#000` 3px left border plus full-opacity icon — no pill, no fill. Hover adds
`rgba(0,0,0,0.12)`. On mobile it becomes a 56px bottom bar with the same icons.

### Top bar
64px, `#000`, `display: flex`, `justify-content: space-between`, 24px side
padding. Left: 32px game tile, `h5` white title, platform icons at 16px
`#9CA3AF`, and a `badge-accent` count. Right: `search-field`, `button-primary`
("Add" with chevron), `button-secondary` ("Log in").

### Search field
40px tall, `#141414`, 6px radius, 12px padding, magnifier icon at `#9CA3AF`,
placeholder `#9CA3AF` with a `Ctrl+K` hint in `meta`. Focus: surface lifts to
`#1C1C1C` and border goes to `rgba(255,255,255,0.22)`. **No yellow focus ring
on search** — yellow is reserved for the primary action, and a focused search
next to a yellow button would fight it. Use a 2px `#66A3FF` ring only when
keyboard focus must be visible (accessibility path).

### Buttons
- **Primary** — `#FCEE0A` bg, black `h5` label, 40px, 6px radius, 12px padding.
  Hover `#FFF33B`, active `#D8CC00`. One per view.
- **Secondary** — `#141414` bg, white label, hairline border. Hover `#242424`.
  Used for "Log in", "Essential Only", destructive-adjacent actions.
- **Subscribe** — 36px, `#1C1C1C` on a card, full width, centered, `h5`.
  Deliberately *low* emphasis: subscribing is routine, not a conversion event.
  Hover lifts to `#242424`. On subscribed state, swap label to "Subscribed" and
  use `#141414` bg with `#9CA3AF` text — no checkmark confetti.
- **Ghost** — transparent, `#C9C9C9`, for icon-only and "See all" actions.
  Hover: text goes white, no background.
- **Outline accent** — transparent bg, `#FCEE0A` 1px border, yellow label. Only
  in consent dialogs and empty states.

### Mod card
`#141414`, 8px radius, 16px padding, `overflow: hidden`. Anatomy top-to-bottom:

1. **Thumbnail** — 16:9, full-bleed to card edges, `object-fit: cover`, bottom
   gradient overlay. Missing thumbnails get a centered `#474743` image glyph on
   `#141414` — never a colored placeholder block.
2. **Title** — `h5` 500 white, 2-line clamp, 12px top margin.
3. **Author** — `body-sm` `#C9C9C9`, one line, truncated.
4. **Date** — `meta` `#9CA3AF` with a 12px calendar icon.
5. **Description** — `body-sm` `#9CA3AF`, 2-line clamp, 8px top margin.
6. **Tags** — flex-wrap row of `tag-pill`, `+ N more` in `#9CA3AF`, 8px gap.
7. **Stats** — three `stat-chip`s (downloads / size / likes) with 12px icons,
   `meta`, separated by 12px gaps. Numbers in `tnum`.
8. **Subscribe** — full width, 12px top margin, always the last element.

Cards are `display: flex; flex-direction: column` with the button
`margin-top: auto`, so buttons align across a row regardless of description
length. Hover lifts the surface and shadow; the whole card is the click target,
with the Subscribe button stopping propagation.

### Tag pill
24px, `rgba(255,255,255,0.06)` fill, `rgba(255,255,255,0.10)` border, `meta`
`#C9C9C9`, 8px padding, pill radius. Clickable pills hover to `#242424` and
white text. Never color-code pills by category — the yellow rail is the only
hue signal on the page.

### Filter sidebar
260px. Section headers are `h5` white with a 16px chevron in `#9CA3AF`
(yellow when open), 32px tall rows, 24px between groups. Each row: 16px
`checkbox`, `body-sm` `#C9C9C9` label, right-aligned `meta` `#9CA3AF` count.
Checked state fills the box `#FCEE0A` with a black check and promotes the label
to white — **no background fill on the row**. Active-filter chips, if shown,
use `badge-accent`.

### Dropdowns (Date / Platform / Sort)
36px, `#141414`, 6px radius, `body-sm` `#C9C9C9` label + 12px chevron, 12px
padding, 8px gap between them. Active/open: `#1C1C1C` surface, white label,
border `rgba(255,255,255,0.22)`. Menu: `#1C1C1C`, 6px radius, 4px padding,
`0 10px 15px rgba(0,0,0,0.50)`, items 32px with hover `#242424`.

### Section header row
`h4` white on the left; on the right, a `ghost` "See all" link in `#FCEE0A`
`meta`, plus 32px circular arrow buttons (`#141414`, hover `#242424`) for
horizontal carousels. 24px bottom margin, no rule.

### Cookie banner / consent
Bottom-left, `#141414`, 8px radius, 16px padding, max-width 420px, 1px
`#FCEE0A` border at 40% alpha. Body `body-sm` `#C9C9C9`, then
`button-outline-accent` ("Essential Only") and `button-primary` ("Allow All")
side by side, 8px gap. This is the one place yellow appears twice — an accepted
exception because consent must not be missable.

### Empty & loading states
Empty: centered 48px `#474743` glyph, `h4` white message, `body-sm` `#9CA3AF`
hint, one `button-secondary`. Loading: skeleton cards using `#141414` blocks
with a `#1C1C1C` shimmer; never a spinner over the grid.

## Do's and Don'ts

**Do**

- Keep the yellow rail as the single source of brand color on every screen.
- Build hierarchy with the surface ladder (`#000` → `#141414` → `#1C1C1C` →
  `#242424`) before reaching for any other tool.
- Let thumbnails be the only saturated imagery. Chrome stays monochrome.
- Align card bottoms. Equal-height rows are what make a dense grid feel calm.
- Clamp text at 2 lines and put overflow behind `+ N more`.
- Use `tnum` on every number in a stat row or count column.
- Reach for 8px radius on containers, 6px on controls, 9999px on pills only.
- Put exactly one yellow button per view.

**Don't**

- Don't tint the black. `#0B0B0F`-style "designer black" kills the contrast
  this layout depends on.
- Don't add gradients, glows, or glassmorphism to chrome. Gradients belong only
  inside thumbnails as legibility overlays.
- Don't use yellow for headings, body text, or large borders.
- Don't introduce a second accent hue (no purple "premium" tags, no green
  "new" ribbons). Semantic colors are for status only.
- Don't use circular avatars or squircle radii — this system is built from
  tiles.
- Don't stack font weights to fake hierarchy; use size and the three-step text
  color ramp.
- Don't put a shadow on a resting card, and don't use an up-left shadow
  anywhere.
- Don't let a card grow taller than its row because of long content.
