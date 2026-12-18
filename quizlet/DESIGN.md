# Quizlet (dark) — design tokens

Nguồn: đo từ CSS bundle của quizlet.com (2026-12), đã dùng cho anki app
(`~/apps/cambridge-anki/web/app/globals.css`).

## Colors

| Token | Value | Dùng cho |
|---|---|---|
| `--bg` | `#0a092d` | nền trang (navy rất tối) |
| `--surface` | `#2e3856` | card, input, mặt nổi |
| `--surface-hover` | `#3a4568` | hover trên surface |
| `--nav-active` | `#282e3e` | mục nav đang chọn / chip |
| `--ink` | `#f6f7fb` | chữ chính |
| `--ink-2` | `#d9dde8` | chữ phụ đậm |
| `--muted` | `#a3acc9` | chữ mô tả, placeholder |
| `--line` | `rgba(255,255,255,.09)` | viền mảnh |
| `--line-strong` | `rgba(255,255,255,.2)` | viền input hover |
| `--blue` | `#4255ff` | brand / hành động chính (twilight-500) |
| `--blue-hover` | `#5b6cff` | hover nút xanh |
| `--blue-soft` | `#a8b1ff` | link, chữ nhấn |
| `--cyan` | `#51cfff` | phụ trợ |
| `--yellow` | `#ffcd1f` | CTA chính (nút vàng) |
| `--yellow-ink` | `#282e3e` | chữ trên nền vàng |
| `--danger` | `#ff8a8a` | lỗi / xoá |
| `--ok` | `#4ade80` | thành công |

## Typography

- Font: **Lexend** 500–800, self-host (`woff2`, 3 subset: vietnamese / latin-ext / latin), fallback system sans.
- Body 16px / 1.5; h1 28–32px weight 700; section title 18px weight 700; nhãn nhỏ 12–13px uppercase tracking nhẹ.

## Shape & spacing

- Radius: card `16px`, input/nút `12px`, pill `999px`.
- Nút chính có cạnh 3D: `box-shadow: 0 3px 0 <darker>`; nhấn xuống `translateY(2px)`.
- Viền 1px `--line`; hover nâng surface + viền `--line-strong`.
- Spacing thang 4/8/12/16/24/32; card padding 20–24px; container tối đa 1120px.

## Components

- **Topbar** sticky 64px (mobile 56px), nền `--bg` + viền dưới `--line`, wordmark xanh + dấu vàng, chip bo tròn nền `--nav-active`.
- **Card**: nền `--surface`, radius 16, viền `--line`, tiêu đề trong card.
- **Table**: header chữ `--muted` 12px, dòng viền `--line`, không kẻ dọc.
- **Input/textarea/select**: nền `--surface`, viền `--line`, focus viền `--blue` + ring `rgba(66,85,255,.35)`; mobile `font-size:16px` tránh iOS zoom.
- **Button**: primary `--blue` chữ trắng; CTA `--yellow` chữ `--yellow-ink`; ghost trong suốt viền `--line`; danger chữ `--danger` viền đỏ nhạt.
- **Trạng thái**: `.ok` xanh `--ok`, `.bad` đỏ `--danger`, chip nhỏ bo tròn.

## Motion

- Transition 160ms `cubic-bezier(.2,.8,.2,1)` cho hover/focus/transform.
- Breakpoint: 900px (bảng cuộn ngang, form xếp dọc), 600px (padding gọn, ẩn chữ phụ).
