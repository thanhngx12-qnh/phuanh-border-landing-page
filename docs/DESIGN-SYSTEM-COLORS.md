# Tà Lùng Quang Minh — Design System Colors

> **Ghi chú bàn giao (25/12/2026):** Tài liệu này phản ánh `frontend/src/styles/theme.ts` và màu thực tế dùng trong source tại thời điểm bàn giao.
> - File `docs/DESIGN_SYSTEM_SPECIFICATION.md` trong repo là spec cũ, dùng palette khác (`#233871` / `#0c9344`); chỉ nên xem để tham khảo lịch sử. Khi có mâu thuẫn, `theme.ts` và tài liệu này là chuẩn.
> - Màu xanh `#0B9547` trên nền trắng chỉ đạt **3.89:1**, chưa đạt AA cho text thường. Dùng cho CTA/icon/chữ lớn; text xanh cỡ nhỏ nên dùng `#077A39` (5.45:1). Đây là hạng mục còn tồn đọng cần thống nhất khi chuẩn hoá thiết kế.

Nguồn chuẩn: `frontend/src/styles/theme.ts` + thống kê màu thực tế trong source.
Phong cách: logistics doanh nghiệp, nền sáng, navy tin cậy, xanh lá cho hành động, cyan cho điểm nhấn.

## 1. Brand palette

| Token | Hex | Vai trò |
|---|---|---|
| `brand.navy.900` | `#002244` | Navy đậm nhất, footer depth, overlay tối |
| `brand.navy.800` | `#003366` | **Màu thương hiệu chính** — heading, footer, link, CTA phụ |
| `brand.navy.700` | `#0B5C9E` | Navy sáng, hover/link, gradient |
| `brand.green.600` | `#0B9547` | **Màu hành động chính** — CTA, icon, trạng thái thành công |
| `brand.green.700` | `#077A39` | Hover/active của green, text xanh trên nền trắng |
| `brand.cyan.400` | `#4FB2FB` | Điểm nhấn, line footer, focus ring, icon phụ |
| `brand.mint.300` | `#6EE7A5` | Highlight trên nền navy tối |
| `brand.mint.200` | `#8FE2AA` | Badge/line trang trí trên nền tối |

## 2. Neutral palette

| Token | Hex | Vai trò |
|---|---|---|
| `neutral.0` | `#FFFFFF` | Nền chính, card, chữ trên nền tối |
| `neutral.50` | `#F8FAFC` | Nền section nhạt |
| `neutral.100` | `#F1F5F9` | Nền card phụ, hover nhẹ |
| `neutral.150` | `#F5F8FA` | `surfaceAlt` — nền section/panel |
| `neutral.blueTint` | `#EAF4FB` | Panel xanh nhạt, highlight |
| `neutral.border` | `#E2E8F0` | Border chuẩn |
| `neutral.divider` | `#E8EEF4` | Divider/header line |
| `neutral.borderStrong` | `#CBD5E1` | Border input, nút outline |
| `neutral.text` | `#1E293B` | Text chính |
| `neutral.textSecondary` | `#475569` | Text phụ |
| `neutral.textMuted` | `#64748B` | Caption, meta, placeholder |
| `neutral.textSubtle` | `#94A3B8` | Text rất nhạt, chỉ trang trí |
| `neutral.footerMuted` | `#D8E6F3` | Text phụ trên footer navy |

## 3. Semantic tokens

| Token | Hex / value | Dùng cho |
|---|---|---|
| `semantic.success` | `#0B9547` | Thành công, trạng thái hoạt động |
| `semantic.successStrong` | `#077A39` | Text success nhỏ, hover |
| `semantic.warning` | `#D97706` | Cảnh báo, badge chờ |
| `semantic.warningStrong` | `#B45309` | Text cảnh báo trên nền sáng |
| `semantic.danger` | `#DC2626` | Lỗi, xóa, trạng thái nguy hiểm |
| `semantic.info` | `#2563EB` | Thông tin, link phụ, badge info |
| `semantic.focus` | `#4FB2FB` | Focus ring / outline |
| `semantic.overlay` | `rgba(3, 20, 40, 0.74)` | Backdrop modal/flipbook |
| `semantic.darkSurface` | `#0A1B2B` | Nền tối của overlay/sách |
| `semantic.heroNavy` | `#0A2947` | Nền hero tối |

## 4. Gradients

```css
/* Section sáng */
linear-gradient(180deg, #FFFFFF 0%, #F5F8FA 100%);

/* Panel xanh nhạt */
linear-gradient(145deg, #EEF4F8 0%, #E4EDF3 100%);

/* Hero navy */
linear-gradient(90deg, rgba(0, 32, 64, 0.92) 0%, rgba(0, 51, 102, 0.55) 55%, rgba(0, 51, 102, 0.08) 100%);

/* Footer */
linear-gradient(180deg, #003366 0%, #002244 100%);

/* CTA green */
linear-gradient(180deg, #0B9547 0%, #077A39 100%);
```

## 5. Shadows

| Token | Value |
|---|---|
| `shadow.sm` | `0 1px 2px rgba(0, 51, 102, 0.05)` |
| `shadow.md` | `0 6px 18px rgba(0, 51, 102, 0.08)` |
| `shadow.card` | `0 8px 24px rgba(0, 51, 102, 0.08)` |
| `shadow.lg` | `0 16px 40px rgba(0, 51, 102, 0.12)` |
| `shadow.hover` | `0 18px 38px rgba(0, 51, 102, 0.14)` |

## 6. Typography

| Vai trò | Font | Ghi chú |
|---|---|---|
| Body | `Inter` (`--font-inter`) | 400/500/600, 14–16px |
| Heading | `Montserrat` (`--font-montserrat`) | 700/800, uppercase cho hero/section |
| Display | Montserrat 800 | `clamp(36px, 4.2vw, 64px)`, line-height 1.1 |

Gợi ý scale:
- Display: 56–64 / 1.1
- H1: 40–48 / 1.15
- H2: 32–40 / 1.2
- H3: 22–26 / 1.3
- Body: 15–16 / 1.6
- Small: 13 / 1.5
- Caption: 11–12 / 1.4

## 7. Radius & spacing

- Radius: `6px` (button nhỏ), `8px` (button/input), `12px` (card nhỏ), `16px` (card/panel), `999px` (pill).
- Spacing: `4 / 8 / 16 / 24 / 32 / 48 / 64 / 96`
- Container: `1400px`
- Header: `100px`
- Section padding: `96–120px` desktop, `56–72px` mobile.

## 8. CSS variables đề xuất

```css
:root {
  /* Brand */
  --color-navy-900: #002244;
  --color-navy-800: #003366;
  --color-navy-700: #0b5c9e;
  --color-green-600: #0b9547;
  --color-green-700: #077a39;
  --color-cyan-400: #4fb2fb;
  --color-mint-300: #6ee7a5;
  --color-mint-200: #8fe2aa;

  /* Surface */
  --color-surface: #ffffff;
  --color-surface-subtle: #f8fafc;
  --color-surface-muted: #f5f8fa;
  --color-surface-blue: #eaf4fb;
  --color-surface-tint: #f1f5f9;

  /* Text */
  --color-text: #1e293b;
  --color-text-secondary: #475569;
  --color-text-muted: #64748b;
  --color-text-subtle: #94a3b8;
  --color-text-inverse: #ffffff;
  --color-text-footer-muted: #d8e6f3;

  /* Border */
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-divider: #e8eef4;

  /* Semantic */
  --color-success: #0b9547;
  --color-success-strong: #077a39;
  --color-warning: #d97706;
  --color-warning-strong: #b45309;
  --color-danger: #dc2626;
  --color-info: #2563eb;
  --color-focus: #4fb2fb;
  --color-overlay: rgba(3, 20, 40, 0.74);
  --color-dark-surface: #0a1b2b;
  --color-hero-navy: #0a2947;

  /* Shadow */
  --shadow-sm: 0 1px 2px rgba(0, 51, 102, 0.05);
  --shadow-md: 0 6px 18px rgba(0, 51, 102, 0.08);
  --shadow-card: 0 8px 24px rgba(0, 51, 102, 0.08);
  --shadow-lg: 0 16px 40px rgba(0, 51, 102, 0.12);
  --shadow-hover: 0 18px 38px rgba(0, 51, 102, 0.14);
}
```

## 9. Accessibility

- `#003366` trên trắng: **12.61:1** — đạt AAA.
- `#FFFFFF` trên `#003366`: **12.61:1** — đạt AAA.
- `#0B9547` trên trắng: **3.89:1** — chỉ dùng cho chữ lớn/đậm hoặc icon/button lớn.
- `#077A39` trên trắng: **5.45:1** — dùng cho text xanh nhỏ.
- `#64748B` trên trắng: **4.76:1** — đạt AA cho text thường.
- `#94A3B8` trên trắng: **2.56:1** — chỉ dùng placeholder/trang trí, không dùng text quan trọng.
- `#D97706` trên trắng: **3.19:1** — dùng nền badge hoặc text đậm hơn `#B45309`.

## 10. Ghi chú chuẩn hóa

Source hiện còn một số màu gần trùng cần gom khi làm design system:

| Legacy | Chuẩn hóa |
|---|---|
| `#233871` | → `#003366` |
| `#0C9344` | → `#0B9547` |
| `#E1EAF2`, `#E1E9F1`, `#E2EAF2` | → `#E2E8F0` |
| `#526176`, `#526477`, `#647587`, `#647587` | → `#64748B` / `#475569` |
| `#0A2947`, `#0A2A49` | → `#0A2947` (hero/dark surface) |
| `#D9541E`, `#C84E1E` | → `#DC2626` (danger) hoặc accent cam riêng nếu cần |

Không dùng `#0C9344` làm primary green; token chuẩn là `#0B9547`.
