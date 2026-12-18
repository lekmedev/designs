# designs

Bộ sưu tập **DESIGN.md** — đặc tả thiết kế (design tokens + hướng dẫn dùng) cho các giao diện
đã làm, để tái sử dụng khi làm app/panel mới.

Mỗi thư mục là một hệ thống thiết kế:

| Thư mục | Nguồn / phong cách | Nền | Dùng ở |
|---|---|---|---|
| [`quizlet/`](quizlet/DESIGN.md) | Quizlet dark (đo từ quizlet.com) — navy `#0a092d`, xanh `#4255ff`, vàng `#ffcd1f`, font Lexend | tối | anki app, smartdns panel |
| [`stake/`](stake/DESIGN.md) | Stake.com — nền tối, accent xanh lá, font Inter + JetBrains Mono | tối | — |
| [`fmhy/`](fmhy/DESIGN.md) | fmhy.net — editorial, nhiều màu nhấn | sáng/tối | — |
| [`night-city-mod-registry/`](night-city-mod-registry/DESIGN.md) | Night City / mod.io style — đen tuyệt đối + vàng acid | tối | — |

Trong mỗi thư mục:

- `DESIGN.md` — token màu, typography, shape/spacing, component, motion, responsive.
- `tokens.json` — token dạng DTCG (cho tooling).
- `theme.css` — biến CSS dùng ngay.
- `tailwind.theme.json` — map sang Tailwind theme (nếu có).
- `demo.html` (+ ảnh preview) — mẫu trang minh hoạ.

## Dùng nhanh

```bash
cp quizlet/theme.css ../project/styles/tokens.css
# hoặc đọc DESIGN.md rồi chép token vào :root của project
```

## Thêm bộ mới

1. Tạo `<tên>/DESIGN.md` (front matter YAML + mô tả token/component).
2. Thêm `tokens.json`, `theme.css` nếu có; `demo.html` + preview nếu muốn.
3. Cập nhật bảng trong README này.

Kiểm tra format bằng CLI của Google: `npx -y @google/design.md lint <tên>/DESIGN.md`.
