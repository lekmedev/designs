# Prompt mẫu — áp design "Night City Mod Registry" cho web mới

Cách dùng: attach `DESIGN.md` (hoặc paste YAML front matter) rồi gửi prompt dưới.
Prompt viết bằng tiếng Anh vì coding agent bám token chính xác hơn.

---

## 1. Prompt ngắn (khi đã attach DESIGN.md)

```
Build <APP NAME> as a single self-contained HTML file (or React/Vue if I say so).
Apply the attached DESIGN.md strictly — it is normative, not inspiration.

Non-negotiables:
- Colors ONLY from the token list. No new hex values, no tints of the accent.
- Surface ladder in this order: ink #000000 (page) → surface #141414 (cards,
  inputs, secondary buttons) → surface-raised #1C1C1C (nested/overlays) →
  surface-hover #242424 (hover only). Hover is a surface change, never a hue change.
- Accent #FCEE0A is used for exactly ONE primary action per view, plus the
  left icon rail, checked checkboxes, and small "See all" links. Nothing else.
- Typography: Montserrat (SuisseIntl fallback), weights 400/500/700 only.
  Headings line-height 1 with letter-spacing -0.02em…-0.025em. Body 400.
  Hierarchy comes from size + the 3-step text ramp (#FFF → #C9C9C9 → #9CA3AF),
  never from extra font weights.
- Radii: 8px containers/cards, 6px controls, 3-4px checkboxes, 9999px pills only.
  No circular avatars, no squircle, no 24px card corners.
- Borders are rgba(255,255,255,0.10) / 0.22 — never solid gray hex.
- No gradients, glows, glassmorphism, or blur in chrome. Gradients are allowed
  ONLY as a bottom-up legibility overlay inside images.
- Shadows: none at rest. Hovered card gets 4px 4px 16px rgba(0,0,0,.10).
  Popovers/dropdowns get 0 10px 15px rgba(0,0,0,.50). Modals use a 70% scrim.
- Spacing on a 4px grid: 4/8/12/16/24/32/40/56. Section gaps 56px. No divider
  rules between sections — heading + whitespace does the job.
- Grid: 4 cols ≥1440px, 3 at 1024-1439, 2 at 640-1023, 1 below 640, 24px gap,
  max content width 1680px. Cards equal height, primary action pinned to bottom
  with margin-top:auto so buttons align across a row.
- Clamp titles/descriptions at 2 lines with text-overflow: ellipsis. Tag rows are
  ONE line with overflow hidden and a "+ N more" suffix.
- Numbers in stat rows and count columns use font-variant-numeric: tabular-nums.
- Left rail is 56px, fixed, #FCEE0A, full height, 40px dark icon buttons.
  Below 768px it becomes a 56px bottom tab bar.
- Keyboard focus must be visible: 2px #66A3FF ring, offset 2px. Do not use
  yellow as a focus ring.
- All text must pass WCAG AA (4.5:1) against its own background.

Before you write code, restate the surface ladder and list which component maps
to which token. Then build. Do not invent tokens; if you need one, ask me.
```

---

## 2. Prompt đầy đủ (khi KHÔNG attach được file — self-contained)

```
Build <APP NAME>. Style = "Night City Mod Registry" design system.

PALETTE
  ink            #000000   page background, top bar
  surface        #141414   cards, inputs, dropdowns, secondary buttons
  surface-raised #1C1C1C   nested objects, popovers, tooltips, subscribe button
  surface-hover  #242424   hover state of any surface
  accent         #FCEE0A   brand rail + ONE primary action per view
  accent-hover   #FFF33B
  accent-pressed #D8CC00
  text           #FFFFFF   titles, section headers
  text-secondary #C9C9C9   authors, descriptions, filter labels
  text-muted     #9CA3AF   stats, counts, dates, placeholders
  text-disabled  #8A8A8A
  border         rgba(255,255,255,0.10)
  border-strong  rgba(255,255,255,0.22)
  scrim          rgba(0,0,0,0.70)
  danger #F47067 · success #8DDB8C · info #66A3FF · warning #EFB96C
  (semantic colors for badges/toasts only, never in chrome)

TYPE  font: Montserrat, "Segoe UI", Roboto, sans-serif — weights 400/500/700 only
  display 3.5rem/700/-0.025em   h1 2.5rem/700/-0.025em   h2 2rem/700/-0.02em
  h3 1.5rem/700/-0.02em         h4 1.25rem/700/-0.01em   h5 1rem/500 (card titles, buttons)
  body-lg 1.125rem/400  body-md 1rem/400  body-sm .875rem/400  meta .75rem/400
  label-caps .75rem/500/+0.1em uppercase (overlines only)

RADII   containers 8px · controls 6px · checkbox 3px · pills 9999px · rail 0
SPACE   4 8 12 16 24 32 40 56 · gutter 24 · rail 56 · header 64

STRUCTURE
  fixed 56px yellow rail (40px dark icons, active = 3px black left bar)
  → 64px black top bar (identity left, search + 1 yellow button + 1 secondary right)
  → 40px sub-nav with 2px yellow underline on active
  → content: 260px filter column + fluid card grid, max 1680px, 32px side padding

CARD ANATOMY (top → bottom, 16px padding, overflow hidden)
  thumbnail 16:9 full-bleed + bottom gradient rgba(0,0,0,.7)→transparent (40% height)
  title h5 white, 2-line clamp
  author body-sm #C9C9C9, 1 line truncate
  date meta #9CA3AF + 12px icon
  description body-sm #9CA3AF, 2-line clamp
  tags: one row, 24px pills, bg surface-raised, border 0.10, meta #C9C9C9, "+ N more"
  stats: 12px icons, meta, tabular-nums, 12px gaps
  primary action full-width 36px, margin-top:auto

DO NOT: tint the black · add gradients/glow/glass to chrome · use yellow for
headings or body text · introduce a second accent hue · use circular avatars ·
stack font weights for hierarchy · put shadows on resting cards · let a card grow
taller than its row · use dividers between sections.

RESPONSIVE  4/3/2/1 columns at 1440/1024/640 · rail→bottom tab bar <768px ·
header wraps to 2 rows · dropdowns wrap · filter column collapses into a drawer.
```

---

## 3. Prompt cho trang cụ thể (điền vào chỗ trống)

```
Áp design system trong DESIGN.md cho <MÔ TẢ APP>.

Màn hình cần: <liệt kê 3-6 màn>
Dữ liệu thật: <API/JSON/schema — đưa luôn, đừng để agent bịa>
Hành động chính (nút vàng duy nhất): <vd "Tạo đơn">
Điều hướng: <rail items + tab>
Trạng thái cần có: empty, loading skeleton, error toast, modal xác nhận.

Ràng buộc:
- Không đổi token. Nếu thiếu token, hỏi trước khi tự thêm.
- Mọi text phải đạt WCAG AA trên nền của nó.
- Test ở 390 / 768 / 1440 / 1680px, không tràn ngang.
- Nút hành động chính phải thẳng hàng giữa các card trong cùng hàng.
```

---

## 4. Checklist sau khi agent trả code

- [ ] Chỉ có **1** nút vàng trên mỗi view
- [ ] Không hex lạ ngoài palette (`grep -oE '#[0-9a-fA-F]{6}' | sort -u` rồi so)
- [ ] Surface ladder đúng: card `#141414`, object lồng trong card `#1C1C1C`
- [ ] Font weight chỉ 400/500/700
- [ ] Radius: 8 container / 6 control / pill — không có 12px+ trên card
- [ ] Card cùng hàng cao bằng nhau, nút cuối thẳng hàng
- [ ] Title/desc clamp 2 dòng, tag 1 hàng
- [ ] `tabular-nums` ở mọi cột số
- [ ] Không gradient/glow/glass ngoài ảnh
- [ ] Focus ring xanh `#66A3FF` nhìn thấy được
- [ ] 390px không tràn ngang, rail thành bottom bar

## 5. Nếu là dự án có sẵn code

Thêm dòng này vào cuối prompt:

```
Không rewrite. Chỉ thay lớp trình bày: thay bảng màu/font/radius hiện có bằng
token ở trên, giữ nguyên toàn bộ business logic, API calls, state, và route.
Liệt kê từng file bạn sửa và diff tóm tắt trước khi apply.
```
