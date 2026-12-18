---
version: alpha
name: Slate Edge
description: A dark slate-navy trading floor for a note-taking surface. Cool navy surfaces stacked in four rungs, one electric blue for action, lime for confirmation, and type that behaves like a data terminal.
colors:
  primary: "#1475e1"
  primary-hover: "#096ad0"
  primary-strong: "#005dbc"
  primary-ink: "#ffffff"
  secondary: "#3e586c"
  secondary-hover: "#47657a"
  secondary-ink: "#ffffff"
  brand-ink: "#5baeff"
  surface-lowest: "#0e202d"
  surface: "#172b39"
  surface-raised: "#213545"
  surface-placeholder: "#2d4452"
  fg: "#ecf3f9"
  fg-subtle: "#a1bfd6"
  fg-icon: "#82a5bf"
  fg-decorative: "#3e586c"
  positive: "#2de01c"
  positive-bg: "#118505"
  positive-ink: "#ffffff"
  critical: "#ff7984"
  critical-bg: "#ca0d3d"
  critical-ink: "#ffffff"
  caution: "#f7a910"
  caution-ink: "#000000"
  gradient-start: "#5af9e4"
  gradient-end: "#1475e1"
  scrim: "#071d2a"
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 2.25rem
    fontWeight: 600
    lineHeight: 3rem
    letterSpacing: "-0.01em"
  display-md:
    fontFamily: Inter
    fontSize: 1.75rem
    fontWeight: 600
    lineHeight: 2.25rem
    letterSpacing: "-0.01em"
  heading-xl:
    fontFamily: Inter
    fontSize: 1.5rem
    fontWeight: 700
    lineHeight: 2.25rem
  heading-lg:
    fontFamily: Inter
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.75rem
  heading-md:
    fontFamily: Inter
    fontSize: 1.125rem
    fontWeight: 700
    lineHeight: 1.75rem
  heading-sm:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 700
    lineHeight: 1.5rem
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.5rem
  body-sm:
    fontFamily: Inter
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.25rem
  body-xs:
    fontFamily: Inter
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1rem
  label:
    fontFamily: Inter
    fontSize: 0.875rem
    fontWeight: 600
    lineHeight: 1.25rem
  technical:
    fontFamily: JetBrains Mono
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.25rem
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  full: 999px
spacing:
  xxs: 2px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  2xl: 20px
  3xl: 24px
  4xl: 32px
  5xl: 40px
  6xl: 48px
components:
  nav-header:
    backgroundColor: "{colors.surface-lowest}"
    textColor: "{colors.fg}"
    height: 60px
    padding: 0 16px
  nav-pill-active:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    size: 36px
    padding: 0 16px
  nav-pill-idle:
    backgroundColor: "{colors.surface-lowest}"
    textColor: "{colors.fg-subtle}"
    rounded: "{rounded.md}"
    size: 36px
    padding: 0 16px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-ink}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 10px 20px
    typography: "{typography.label}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.primary-ink}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 10px 20px
  button-primary-active:
    backgroundColor: "{colors.primary-strong}"
    textColor: "{colors.primary-ink}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 10px 20px
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.secondary-ink}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 10px 20px
    typography: "{typography.label}"
  button-secondary-hover:
    backgroundColor: "{colors.secondary-hover}"
    textColor: "{colors.secondary-ink}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 10px 20px
  button-ghost:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg-subtle}"
    rounded: "{rounded.md}"
    height: 36px
    padding: 0 12px
  button-danger:
    backgroundColor: "{colors.critical-bg}"
    textColor: "{colors.critical-ink}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 10px 20px
  link:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.brand-ink}"
    typography: "{typography.body-md}"
  icon-button:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg-icon}"
    rounded: "{rounded.md}"
    size: 40px
  value-positive:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.positive}"
    typography: "{typography.technical}"
  value-critical:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.critical}"
    typography: "{typography.technical}"
  card:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    padding: 16px
  card-hover:
    backgroundColor: "{colors.surface-placeholder}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    padding: 16px
  media-card:
    backgroundColor: "{colors.surface-placeholder}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    size: 8px
  input:
    backgroundColor: "{colors.surface-lowest}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 0 12px
    typography: "{typography.body-sm}"
  input-focus:
    backgroundColor: "{colors.surface-lowest}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    height: 40px
  sidebar-item:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg-subtle}"
    rounded: "{rounded.md}"
    height: 48px
    padding: 12px 16px
    typography: "{typography.label}"
  sidebar-item-active:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    height: 48px
    padding: 12px 16px
    typography: "{typography.label}"
  tab-active:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    height: 36px
    padding: 0 12px
  tab-idle:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg-subtle}"
    rounded: "{rounded.md}"
    height: 36px
    padding: 0 12px
  badge-neutral:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.secondary-ink}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    typography: "{typography.body-xs}"
  badge-brand:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-ink}"
    rounded: "{rounded.full}"
    padding: 2px 10px
    typography: "{typography.body-xs}"
  badge-positive:
    backgroundColor: "{colors.positive-bg}"
    textColor: "{colors.positive-ink}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    typography: "{typography.body-xs}"
  badge-critical:
    backgroundColor: "{colors.critical-bg}"
    textColor: "{colors.critical-ink}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    typography: "{typography.body-xs}"
  badge-caution:
    backgroundColor: "{colors.caution}"
    textColor: "{colors.caution-ink}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
    typography: "{typography.body-xs}"
  divider:
    backgroundColor: "{colors.fg-decorative}"
    textColor: "{colors.fg}"
    size: 1px
  tooltip:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    typography: "{typography.body-sm}"
  modal:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    padding: 24px
  toast-positive:
    backgroundColor: "{colors.positive-bg}"
    textColor: "{colors.positive-ink}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  toast-critical:
    backgroundColor: "{colors.critical-bg}"
    textColor: "{colors.critical-ink}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  overlay-scrim:
    backgroundColor: "{colors.scrim}"
    textColor: "{colors.fg}"
  skeleton:
    backgroundColor: "{colors.surface-placeholder}"
    rounded: "{rounded.md}"
  promo-gradient:
    backgroundColor: "{colors.gradient-start}"
    textColor: "#000000"
    rounded: "{rounded.full}"
    padding: 2px 10px
    typography: "{typography.body-xs}"
  promo-gradient-strong:
    backgroundColor: "{colors.gradient-end}"
    textColor: "{colors.primary-ink}"
    rounded: "{rounded.full}"
    padding: 2px 10px
---

## Overview

Slate Edge is the visual identity of a dark, always-on data surface: a note app
that should feel like a trading terminal someone happens to type into. Four
cool navy surfaces do the structural work, a single electric blue carries every
action, lime confirms and strawberry warns. Nothing is decorative for its own
sake — imagery and data carry colour, chrome stays quiet.

The rule that makes the look recognisable: **depth comes from surface
lightness, not from borders.** Each rung of the navy ladder is a level of
elevation. Borders are reserved for inputs and dividers, and they are one
pixel of `fg-decorative` — never a lighter grey, which reads as a mistake on
every rung except the darkest.

## Colors

Surfaces are a four-rung ladder measured off the source system; keep the deltas
as separate tokens or the elevation collapses:

- **surface-lowest (#0e202d)** — app chrome: the nav header, the sidebar rail,
  input wells, anything that should read as "cut into" the page.
- **surface (#172b39)** — the page canvas. Every page starts here.
- **surface-raised (#213545)** — cards, active nav pills, modals, tooltips,
  toasts. This is the default card colour, not a variant.
- **surface-placeholder (#2d4452)** — media cards and skeletons: the lightest
  rung, used only where an image will land.

Text:

- **fg (#ecf3f9)** — headings and primary copy. 13.0:1 on the page canvas.
- **fg-subtle (#a1bfd6)** — body copy and metadata, the default body colour.
  7.6:1 on canvas. Do not reach for pure white; it flattens the ladder.
- **fg-icon (#82a5bf)** — icon strokes and non-text glyphs, 5.6:1.
- **fg-decorative (#3e586c)** — 1px borders, dividers, disabled fills. It is a
  non-text token: 2.0:1 on canvas, so never set copy in it.

Action:

- **primary (#1475e1)** — the only filled blue. One per view. White label at
  4.5:1 (AA, at the floor — do not lighten it).
- **primary-hover (#096ad0)** — hover/pressed step, one rung darker.
- **secondary (#3e586c)** — the neutral filled button ("Sign In" next to
  "Register"). White label at 7.5:1, comfortably readable.
- **brand-ink (#5baeff)** — blue *text*: links, active tab labels, the accent
  that can sit on any surface at 5.4–7.1:1.

Semantics — fills carry white text, the light variant is the text token:

- **positive (#2de01c)** as text, **positive-bg (#118505)** as fill (4.8:1 with
  white). Green is data, not decoration: balances, saved state, gains.
- **critical (#ff7984)** as text, **critical-bg (#ca0d3d)** as fill (5.8:1).
- **caution (#f7a910)** is the one accent that takes **black** ink (10.6:1);
  white on amber is 2.0:1 and unreadable.

Signature accent: the promotion gradient `#5af9e4 → #13aafc → #1475e1` at 90°,
used only on the single highest-value chip on a page (the promo badge). One
gradient per screen, never on a button that also has a solid blue sibling.

## Typography

Two families, both loaded locally: **Inter** for everything readable and
**JetBrains Mono** for values that must not shift width (counts, timestamps,
shortcuts, code). The source system uses a licensed grotesque; Inter is the
open substitute and keeps the same metrics closely enough that the scale below
is unchanged.

- **Display (36/48, 28/36, weight 600, −0.01em)** — page titles and the single
  hero line. Semi-bold, not bold: the size carries the weight.
- **Heading (24/36, 20/28, 18/28, 16/24, weight 700)** — section titles.
  `heading-lg` at 20/28 is the workhorse: it is what "Trending Games" uses.
- **Body (16/24, 14/20, 12/16, weight 400)** — 16 is the default reading size.
  14 is for dense rows and metadata, 12 for timestamps and captions only.
- **Label (14/20, weight 600)** — buttons, nav items, form labels. Buttons are
  semibold at 16px in the source; keep 600 for anything clickable.
- **Technical (14/20 mono)** — numbers in tables, note IDs, keyboard hints.

Numbers use `tabular-nums` everywhere they sit in a column. Headings never use
letter-spacing beyond −0.01em; the system has no wide tracking.

## Layout

- Header is a fixed 60px band of `surface-lowest` with a `shadows-lg` under it.
  It holds the wordmark, the nav pills, and the primary action, right-aligned.
- Sidebar rail is 260px, `surface-lowest`, flush to the header — no gap, no
  border, the colour change is the separation.
- Content max width 1280px, 24px gutters on desktop, 16px on mobile.
- Spacing scale is 2/4/6/8/12/16/20/24/32/40/48. Gaps inside a card are 8–12px;
  between cards 16px; between sections 32–48px. Never mix 10px or 14px gaps in
  — the scale is the rhythm.
- Mobile: 68px bottom bar replaces the sidebar; content padding drops to 16px;
  the header keeps its 60px and loses the nav pills in favour of the bottom bar.
- Dense lists (note lists, tables) use 48px rows with 12px/16px padding. Rows
  are separated by hover fill, not by lines.

## Elevation & Depth

Depth is expressed by surface lightness first and shadow second. Ordering from
back to front: `surface` → `surface-raised` → overlay/modal on `surface-raised`
plus scrim `#071d2a` at 80% opacity.

Shadows exist in three steps and only for things that float:

- **sm** — `0 1px 3px rgba(0,0,0,0.2), 0 1px 2px rgba(0,0,0,0.12)`: buttons,
  inputs, small popovers.
- **md** — `0 4px 6px -1px rgba(27,23,23,0.2), 0 2px 4px -1px rgba(0,0,0,0.12)`:
  media cards, dropdowns.
- **lg** — `0 10px 15px -3px rgba(0,0,0,0.2), 0 4px 6px -2px rgba(0,0,0,0.1)`:
  the header, off-canvas panels, modals.

Filled buttons carry a 1px inset white highlight (`inset 0 1px rgba(255,255,255,0.04)`)
on top of `sm` — that hairline is what stops a flat blue rectangle from looking
printed on.

Hover on a media card is a 4% upward translate, not a shadow increase. Pressed
is `scale(0.98)`. Both 300ms ease.

## Shapes

- `rounded.md` (8px) is the default for every container, button, input, pill and
  card. It is the single most repeated value in the system.
- `rounded.sm` (4px) is for badges and small inline chips only.
- `rounded.full` (999px) for pill badges, avatars, and the promo chip.
- `rounded.none` for the header, sidebar rail, and full-bleed media inside a
  card. Cards never round their bottom corners on their own; the grid clips.
- Media cards are portrait, aspect-ratio 3:4 (134% height), and clip their image
  with the card radius.

## Components

- **button-primary** — one per view, 44px tall, 8px radius, semibold 16px white
  label, `primary` fill, inset highlight. Hover drops to `primary-hover`.
- **button-secondary** — same geometry, `secondary` fill. Pairs with primary as
  "Sign In / Register"; it is a *neutral*, not a second accent.
- **button-ghost** — 36px, `surface-raised` fill, `fg-subtle` label, for icon
  actions and filter toggles. On hover the label lifts to `fg`.
- **card** — `surface-raised`, 8px radius, 16px padding, no border. Hover lifts
  to `surface-placeholder` and translates −4%.
- **media-card** — `surface-placeholder` behind a portrait image, radius 8px,
  shadow md; a scrim `#071d2a` at 80% and a bottom-right CTA appear on hover
  only.
- **input** — `surface-lowest` well, 1px `fg-decorative` border, 8px radius,
  40px tall, 14px text. Focus keeps the well and swaps the border to `fg`.
  Invalid swaps it to `critical`.
- **sidebar-item** — 48px row, 8px radius, `fg-subtle` label. Active is
  `surface-raised` with `fg` label and no border.
- **tab** — 36px pill; idle `surface` + `fg-subtle`, active `surface-raised` +
  `fg`. The underline never appears; fill is the state.
- **badge** — 12px semibold label, 4px radius (or full for pills), 2px/8px
  padding. Semantic fills only: neutral, brand, positive, critical, caution.
- **toast** — `surface-raised` at the bottom-right on mobile, top-right on
  desktop, 8px radius, 12/16 padding, md shadow. Success uses `positive-bg`
  fill, failure `critical-bg`, both with white ink.
- **modal** — `surface-raised`, 8px radius, 24px padding, lg shadow, scrim
  `#071d2a` at 80%.
- **tooltip** — `surface-raised`, 8px radius, 12px body-sm, md shadow, no arrow
  border; the tooltip is a floating card, not a speech bubble.

## Do's and Don'ts

- **Do** keep the four-rung navy ladder intact. Flattening `surface-raised` into
  `surface` deletes every card boundary in the product.
- **Do** use one filled blue per view. If two blue buttons compete, one becomes
  `button-secondary`.
- **Do** put numbers in tabular Inter and timestamps in JetBrains Mono.
- **Do** reach for `fg-subtle` before white. White body copy on navy is the
  fastest way to make the system look generic.
- **Do** express hover as a 4% lift or a one-rung surface change, 300ms.
- **Don't** add borders to cards. If a card needs separation, change its rung.
- **Don't** set text in `fg-decorative` or on `caution` in white.
- **Don't** use green or red for anything that is not a value or a state.
- **Don't** round a button to a full pill, or use `rounded.lg` anywhere except
  large media and hero panels.
- **Don't** use more than one gradient per screen, and never as a button fill
  next to a solid blue button.
