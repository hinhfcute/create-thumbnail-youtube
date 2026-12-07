# True Juice Brand Guide 2026
**Visual Design System, Single Source of Truth**

> **Phiên bản:** 1.9
> **Cập nhật:** 2026-05-28
> **Approved:** Đoàn Tùng (CEO/Founder)
>
> File này là SSOT cho mọi quyết định visual. Khi có conflict giữa file này và file khác, file này là nguồn ưu tiên. Ngoại lệ duy nhất: CSS thực tế trong `04_Campaigns/Active/1-Day-Free-Trial/web/style.css`.
>
> **v1.4 major update:** Design language v2 đã apply vào SSOT HTML v3.4. Thay đổi chính: white bg thay warm cream, pearl blocks với border + shadow chuẩn, Newsreader heading thay Fraunces, accent Lime giới hạn 5%. Xem Section 3 (Color), Section 4 (Typography), Section 10 (Social Typography) chi tiết.

---

## 1. Brand Personality & Archetype

### Archetype: The Conscious Companion (Người Bạn Tỉnh Thức)

| Thuộc tính | Giá trị |
|-----------|---------|
| **Tính cách** | Dịu dàng, sâu sắc, chữa lành, tinh tế |
| **Không phải** | Chuyên gia hống hách, người bán hàng chèo kéo, máy lạnh lùng |
| **Keywords** | Tỉnh thức, An yên, Nuôi dưỡng, Kết nối, Quay về bên trong |
| **Voice** | Người bạn gần gũi - không bán nỗi sợ, chỉ đồng hành |

### Brand Personality Mix

```
True (Chân thật / Authentic)    ████████████████████████████████████████████████░░ 50%
Compassionate (Thấu cảm)        ████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░ 25%
Inspiring (Truyền cảm hứng)     ████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░ 25%
```

### Core Values (Giá trị cốt lõi)

- **Pure (Thuần khiết):** Không đường, không nước, không chất bảo quản
- **Living (Sống):** Giữ trọn enzyme và vitamin nhờ công nghệ ép lạnh thủy lực
- **Compassionate (Thấu cảm):** Hiểu và đồng hành cùng nỗi đau của khách hàng, không phán xét

---

## 2. Visual Principles

5 nguyên tắc nền tảng chi phối mọi quyết định visual:

### Nguyên tắc 1: Light over Dark
Ưu tiên ánh sáng tự nhiên, high-key, không drama. Ảnh cần tràn ngập ánh sáng ban mai, trong trẻo. Tránh dark/moody aesthetics.

### Nguyên tắc 2: Nature over Tech
Yếu tố thiên nhiên (lá, ánh nắng, bề mặt đá, gỗ) luôn được ưu tiên hơn yếu tố kỹ thuật hay công nghiệp. Biophilic design.

### Nguyên tắc 3: Elegant Simplicity
Không rườm rà, không trang trí thừa. Mỗi element phải có lý do xuất hiện. Whitespace là bạn - đừng sợ để trống.

### Nguyên tắc 4: Premium without Pretension
Cao cấp nhưng không xa cách. Người xem phải cảm thấy được chào đón, không bị phán xét. Premium = tinh tế + ấm áp, không phải lạnh lùng + kiêu ngạo.

### Nguyên tắc 5: Authentic Imperfection
Ưu tiên authentic hơn perfect. Ảnh lifestyle có thể có texture tự nhiên, góc chụp nhẹ hơn studio-perfect. Con người thật hơn model.

---

## 3. Color System

### Primary Palette v3.4 (Bộ màu chính)

> **Baseline chuẩn:** Design language v2 đã chốt session 2026-04-23. Áp dụng bắt buộc cho mọi production mới từ v3.4.

| Token | Hex | RGB | Tên gọi | Vai trò |
|-------|-----|-----|---------|---------|
| `--color-primary` | `#034d2c` | rgb(3, 77, 44) | Dark Forest Green | Brand color chính, headings, CTAs, icons (giữ nguyên) |
| `--color-primary-contrast` | `#fab917` | rgb(250, 185, 23) | Golden Mango | Primary contrast, highlight mạnh, CTA moment, nhấn cảm xúc |
| `--color-background` | `#ffffff` | rgb(255, 255, 255) | Pure White | Background trang chính (65% diện tích) |
| `--color-card-bg` | `#fbfaf5` | rgb(251, 250, 245) | Pearl | Block bg: card, article, form, product, testimonial (20% diện tích) |
| `--color-card-border` | `#efece0` | rgb(239, 236, 224) | Card Border | Border 1px cho mọi block |
| `--shadow-card` | `0 4px 14px rgba(0,0,0,0.04)` | - | Card Shadow | Shadow chuẩn cho mọi block |
| `--color-accent` | `#b6df83` | rgb(182, 223, 131) | Fresh Lime Green | Accent, max 5% diện tích (badges, highlights, specific CTAs) |
| `--color-text-body` | `#2d3436` | rgb(45, 52, 54) | Charcoal | Body text (giữ) |
| `--color-white` | `#ffffff` | rgb(255, 255, 255) | Pure White | Form input, toggle, pure contrast elements |
| `--color-cream` | `#fdfbef` | rgb(253, 251, 239) | Warm Cream (Legacy) | Reference/archive, không dùng làm bg chính |
| `--color-glass` | `rgba(255,255,255,0.4)` | - | Glassmorphism | Overlay effects trên ảnh |

### Màu phụ trợ (giữ nguyên)

| Hex | Tên | Vai trò |
|-----|-----|---------|
| `#eef7f2` | Mint Wash | Background badge, hover states, FAQ active |
| `#fffcf2` | Ivory | Section phân biệt (founder section) |

### Product Accent Colors (Màu accent theo dòng sản phẩm)

Mỗi dòng nước ép có accent color riêng, dùng cho packaging và content marketing:

| Dòng sản phẩm | Accent Color | Hex | Lý do |
|---------------|-------------|-----|-------|
| Green Juice (Xanh lá) | Deep Green | `#034d2c` | Primary brand color |
| Celery Juice (Cần tây) | Celery Green | `#a8cc6e` | Màu cần tây tươi |
| Juice Cleanse (Thanh lọc) | Warm Orange | `#e8844a` | Cam cà rốt - năng lượng |
| Mommy Juice (Mẹ) | Soft Blush | `#f4a7a0` | Ấm áp, yêu thương |
| Celery 21-day (S2) | Cool Sage | `#8ab598` | Tinh tế, anti-aging |

### Semantic Color States (v1.7 mới — cross-channel)

> Bộ màu trạng thái dùng cho mọi kênh (web, email, Zalo OA, social, in-app notification). KHÔNG tính vào tỉ lệ 50/25/20/5 vì chỉ xuất hiện trên-yêu-cầu (form validation, alert, toast, status badge).

| Trạng thái | Foreground | Background | Border | Tên gọi | Khi dùng |
|------------|-----------|-----------|--------|---------|----------|
| **Success** | `#5a8e3e` | `#f0f6e8` | `#c8dca5` | Sage Green | Đặt hàng thành công, đăng ký xong, payment confirmed, "đã copy mã" |
| **Warning** | `#c47a4d` | `#faf0e4` | `#e8c8a4` | Persimmon | Sắp hết hàng (≤3 đơn), expired soon, action cần xác nhận |
| **Error** | `#a65656` | `#f7e8e8` | `#dfb8b8` | Brick Red | Form validation lỗi, payment fail, mã giảm giá không hợp lệ |
| **Info** | `#5e7a8c` | `#ecf1f3` | `#c5d3da` | Slate Blue | Mẹo từ Huyền, hướng dẫn dùng sản phẩm, thông báo trung tính |

**Default toast (không trạng thái):** dùng Charcoal `#2d3436` (= `--color-text-body`) làm bg, text trắng. Cho thông báo trung tính ngắn (vd: "Đã copy mã giảm giá HUYEN20").

**Quy tắc dùng:**
- ✅ Foreground + Background luôn đi cặp đúng (vd success-fg trên success-bg) để đảm bảo WCAG AA contrast
- ✅ Border chỉ dùng khi cần "framed alert" — toast inline có thể bỏ border
- ✅ Cross-channel: cùng 4 trạng thái trên web (toast, alert), email (notification banner), Zalo OA (status message), social (status callout)
- ❌ Không tự chế màu trạng thái khác (ví dụ "tím cho premium", "vàng đậm cho VIP") — sẽ gây loạn signal
- ❌ Không dùng semantic states cho decoration (chỉ dùng khi có function communication trạng thái)

**Lý do tách khỏi Primary Palette:** Semantic states có chức năng giao tiếp UX cụ thể, không phải brand expression. Người dùng cần đọc nhanh "đây là lỗi/thành công" qua màu — phải dùng convention quen thuộc (đỏ=lỗi, xanh=thành công), không thể thay bằng brand green.

**Lý do chọn gam muted (v1.7):** Bộ màu Tailwind/Material chuẩn (green/amber/red/blue tươi) nhìn quá "tech SaaS", không hợp tone wellness editorial của True Juice. Gam Sage/Persimmon/Brick/Slate trầm hơn ~30%, vẫn đủ signal UX (đỏ vẫn nhận ra là lỗi) nhưng hài hoà với pearl/cream/forest brand palette. WCAG AA contrast verified.

### Tỷ lệ sử dụng màu (v3.4)

```
White bg (#ffffff)                  █████████████████████████████████ 65%
Pearl blocks (#fbfaf5)              ██████████ 20%
Primary (Green/Mango)               █████ 10%
Accent Lime (#b6df83)               ██░ 5%
```

> **Lưu ý:** Semantic states (success/warning/error/info) không tính trong 100% trên - chúng là "burst color" chỉ xuất hiện khi cần communication trạng thái. Golden Mango (#fab917) là màu Primary Contrast nằm trong nhóm Primary 10% cùng với Dark Forest Green.

### Do/Don't, Color (v3.4)

✅ **DO:**
- Nền trắng (#ffffff) cho section chính, clean và focus vào ảnh
- Pearl (#fbfaf5) cho card, article, form, product block, testimonial
- Border 1px #efece0 + shadow 0 4px 14px rgba(0,0,0,0.04) cho mọi block
- Chữ heading màu primary green (#034d2c) trên white hoặc pearl
- Accent Lime Green tối đa 20% diện tích: badges, key highlights, specific CTAs
- Dùng Golden Mango (#fab917) làm điểm nhấn tương phản (Primary Contrast) với tỷ lệ cực nhỏ (<5% diện tích)
- Phối hợp chữ Dark Forest Green (#034d2c) hoặc Charcoal (#2d3436) trên nền Golden Mango
- Glassmorphism (rgba white) cho overlay trên ảnh thiên nhiên

❌ **DON'T:**
- Không dùng cream (#fdfbef) làm bg chính, trừ khi reference phiên bản cũ
- Không dùng Lime Green làm background lớn hoặc tràn section
- Không để card thiếu border + shadow, mất chiều sâu
- Không dùng màu xanh dương (blue), không thuộc brand palette
- Không contrast đen nền (#000) - phá cảm giác nhẹ nhàng
- Không dùng chữ màu trắng (White) trên nền Golden Mango hoặc chữ Golden Mango trên nền sáng (White/Pearl)
- Tuyệt đối không dùng các màu Primary (Dark Forest Green, Golden Mango) làm background cho các section hoặc container/card lớn
- Không lạm dụng Golden Mango ở quá nhiều vị trí trên một trang làm loãng thị giác
- Không thêm màu mới ngoài palette mà chưa có approval

---

## 4. Typography

### Font Stack v3.4

| Vai trò | Font Family | Classify | Lý do chọn |
|---------|-------------|----------|------------|
| Heading | **Newsreader** | Serif editorial, Variable | Nhẹ, tinh tế, dramatic khi italic. Editorial feel (v3.4, thay Fraunces) |
| Body | **Inter** | Sans-serif | Readability, modern, neutral, dễ đọc trên mobile (giữ) |
| Legacy | Fraunces | Serif | Backward compat, chỉ dùng khi reference production cũ |

**Import (v3.4):**
```css
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;0,6..72,600;0,6..72,700;1,6..72,400;1,6..72,500;1,6..72,600&display=swap");
```

### Type Scale (v3.4, updated 2026-04-24)

| Token | Element | Size | Weight | Line-height | Ghi chú |
|-------|---------|------|--------|-------------|---------|
| **Display** | Hero editorial moments | `5rem` (80px) | 500 italic | 1.05 | Newsreader Italic 500, cho quote lớn / category statement |
| H1 | Page title | `3.5rem` (56px) | 600 | 1.15 | Newsreader 600 (thay 700 cũ, tinh tế hơn) |
| H2 | Section heading | `2.8rem` (44.8px) | 600 | 1.2 | Newsreader 600 |
| H3 | Subsection heading | `1.75rem` (28px) | 600 | 1.3 | Newsreader 600 |
| H4 | Minor heading | `1.25rem` (20px) | 600 | 1.4 | Inter 600 (thay Newsreader) |
| Body Large | Lead text, subtitle | `1.15rem` (18.4px) | 400 | 1.75 | Inter Regular |
| Body | Paragraph | `1rem` (16px) | 400 | 1.7 | Inter Regular |
| Small | Legal, footnote | `0.875rem` (14px) | 400 | 1.4 | Inter Regular |
| Caption | Metadata, labels | `0.75rem` (12px) | 500 | 1.4 | Inter Medium, uppercase letter-spacing 0.5-1.5px |

> **Note v3.4:** Heading weight giảm từ 700 xuống 500-600. Lý do: Newsreader là editorial serif nhẹ, weight 700+ bị nặng, mất đi tinh tế. Italic 500 cho display vẫn giữ được feel dramatic mà không hard. Tham khảo file master: `03_Design/TrueJuice_Design_System.html` Section 7 + 19.

### Display Class Usage (v3.4)

```css
.display {
  font-family: var(--font-heading); /* Newsreader */
  font-weight: 500;
  font-style: italic;
  font-size: 5rem;
  line-height: 1.05;
  color: var(--color-primary);
  letter-spacing: -0.02em;
}
```

**Khi dùng:** Hero editorial moments, category creator statement, quote cảm xúc lớn. Tối đa 1 lần/page để giữ tính đặc biệt.

### Do/Don't, Typography (v3.4)

✅ **DO:**
- Heading = Newsreader luôn luôn (v3.4, thay Fraunces)
- Body = Inter luôn luôn
- Italic 500 cho display moment + quote + câu testimonial quan trọng (Newsreader italic)
- Weight 500-600 cho heading, không dùng 700+ (tinh tế hơn)
- Letter-spacing `1px` cho label/badge uppercase
- Letter-spacing âm (-0.02em đến -0.03em) cho display size

❌ **DON'T:**
- Không dùng Fraunces cho production mới (legacy, chỉ reference khi cần)
- Không dùng Playfair Display (đang dùng sai trong S1-Busy-Leader, cần migrate)
- Không dùng Newsreader weight 700+, bị nặng, mất feel editorial
- Không uppercase cho Newsreader italic, mất ý nghĩa editorial
- Không dùng font size nhỏ hơn 12px trên bất kỳ platform nào
- Không bold body text trừ emphasis quan trọng
- Không dùng quá 2 font family trong một layout
- Không dùng em-dash (—) làm connector trong câu

---

## 5. Spacing & Layout

### Spacing Tokens

```css
--spacing-xs: 0.5rem;   /*  8px - Khoảng cách nhỏ giữa icon và text */
--spacing-sm: 1rem;     /* 16px - Padding nhỏ, gap giữa items */
--spacing-md: 2rem;     /* 32px - Section margin, card padding */
--spacing-lg: 3rem;     /* 48px - Khoảng cách giữa sections lớn */
--spacing-xl: 4rem;     /* 64px - Section padding top/bottom */
```

### Border Radius Tokens

```css
--radius-sm: 8px;    /* Buttons nhỏ, badges, input */
--radius-md: 16px;   /* Cards, value cards, testimonial */
--radius-lg: 24px;   /* Hero image, founder image, large containers */
--radius-pill: 100px; /* CTA buttons, tags (không có token riêng, dùng giá trị cứng) */
```

### Container & Max-width

```css
/* Container chính */
max-width: 1000px;
padding: 0 var(--spacing-sm);  /* 16px padding 2 bên */
margin: 0 auto;

/* Narrow container (forms, testimonials) */
max-width: 800px;

/* Very narrow (segment list) */
max-width: 600px;
```

### Grid System

```css
/* 3-column grid */
.grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-lg);
}

/* 4-column grid */
.grid-4 {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--spacing-lg);
}

/* Responsive: 4-col → 2-col @ 992px, → 1-col @ 768px */
/* 3-col → 1-col @ 768px */
```

### Transitions

```css
--transition-smooth: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

---

## 6. Photography & Image Direction

### Mood & Lighting Rules

Mọi ảnh dùng cho True Juice phải truyền tải:

| Dimension | Rule |
|-----------|------|
| **Ánh sáng** | Nắng sớm (morning sunlight) hoặc dappled light qua lá. KHÔNG dùng ánh sáng nhân tạo lạnh. |
| **Mood** | Tươi sáng (high-key), trong trẻo (airy), sang trọng (premium), gần gũi thiên nhiên (biophilic) |
| **Màu sắc** | Dominant: cream, white, forest green. Accent: cam cà rốt, vàng chanh. KHÔNG màu bão hòa cao |
| **Subject** | Phụ nữ châu Á, 30-45 tuổi. Confident, calm, glowing. Không make-up quá kỹ, authentic look |
| **Background** | Văn phòng sáng, vườn/thiên nhiên, không gian sống tối giản. KHÔNG nền trắng studio |

### AI Image Prompts theo Segment

**Product Hero shot:**
```
Professional product photography of a premium glass juice bottle filled with bright green celery juice, condensation droplets on glass, placed on a white marble table. Morning sunlight streaming through window, dappled shadows of monstera leaves. High resolution, photorealistic, 8k, advertising style --ar 4:5
```

**S1 - Busy Leader:**
```
A confident asian businesswoman in her late 30s-40s, elegant professional outfit, holding a green juice bottle, standing in a modern bright office with plants. She looks energetic, calm, in control. Natural morning light, cinematic depth of field, premium wellness vibe --ar 4:5
```

**S2 - Beauty From Within:**
```
Close up portrait of a beautiful asian woman in her 30s with glowing glass skin, holding a glass of juice, smiling gently. Soft blurry background of a garden. Sunlight hitting her face, radiant, elegant, spa atmosphere, vogue magazine style --ar 4:5
```

**S3 - Office Professional:**
```
A focused asian woman in her early 30s, smart casual outfit, at a clean modern office desk with a green juice bottle. She looks determined, healthy, ready for a big day. Bright overhead lighting, open-plan office background, motivational vibe --ar 4:5
```

**S4 - Supermom:**
```
A happy asian mother doing yoga on a mat in a bright living room, a cute toddler playing beside her. A bottle of juice on the floor. Warm, cozy, emotional connection, soft pastel tones full of love --ar 16:9
```

### Do/Don't - Photography

✅ **DO:**
- Morning light, natural window light, dappled shadows
- Monstera, ficus, tropical leaves làm prop thiên nhiên
- Condensation trên ly - gợi độ tươi
- Bề mặt marble trắng hoặc gỗ sáng
- Authentic expression - cười thật, không pose cứng

❌ **DON'T:**
- Không dùng stock photo quá "commercial" với người nước ngoài
- Không dark/moody filter
- Không hình ảnh bệnh tật, cơ thể không khỏe mạnh
- Không before/after kịch tính (đặc biệt cho S4)
- Không ảnh AI rõ ràng không thật trên ads chính

---

## 7. Component Patterns v3.4 (high-level specs)

### Hero Section
- Background: `--color-background` (white #ffffff) với full-width bg image opacity 0.6
- H1: Newsreader 600, 2.8rem, màu `--color-primary`
- Subheadline: Inter, 1.1rem, màu #444, max-width 600px
- CTA button: pill-shape (radius 100px), primary green, padding 14px 32px
- Layout: centered, single-column trên mobile, max-width 1000px

### Product Card (v3.4 block treatment)
- Background: `--color-card-bg` (pearl #fbfaf5)
- Border: 1px solid `--color-card-border` (#efece0)
- Border-radius: `--radius-md` (16px)
- Padding: `--spacing-lg` (48px)
- Shadow: `--shadow-card` (0 4px 14px rgba(0,0,0,0.04))
- Title: Newsreader 600, H3
- Body: Inter, 0.95rem, màu #444

### Testimonial Block
- Layout: 2-column (visual 40% + content 60%)
- Visual: aspect-ratio 4:5, object-fit cover
- Quote: Newsreader italic 500, 1.2rem, màu `--color-primary`
- Author: Inter 600, 1rem
- Background: `--color-card-bg` (pearl), border + shadow chuẩn, radius `--radius-md`

### CTA Button v3.4 (3-tier system)
- **Primary CTA** (đặt hàng, đăng ký chính): Background `#034d2c`, text white, hover translateY(-3px) + shadow
- **Secondary accent CTA** (high-attention moments): Background `#b6df83`, text `#034d2c`. Dùng hạn chế, không lạm dụng
- **Tertiary ghost CTA** (secondary action): Background transparent, border 1.5px `#034d2c`, text `#034d2c`
- **Size:** Padding 14px 32px (normal), 18px full-width (large)
- **Radius:** 100px (pill)
- **Transition:** `--transition-smooth`

### Glass Effect
```css
background: rgba(255, 255, 255, 0.4);
backdrop-filter: blur(10px);
border: 1px solid rgba(255, 255, 255, 0.2);
```

### Badge / Tag
- Background: `#eef7f2` (mint wash)
- Text: `--color-primary`, font-weight 700, uppercase, letter-spacing 1px
- Font-size: 0.85rem
- Radius: 100px
- Padding: 8px 16px

---

## 8. Platform Adaptations

### Website (Desktop/Mobile)
| Spec | Desktop | Mobile |
|------|---------|--------|
| Max container | 1000px | 100% - 32px padding |
| Hero H1 | 2.8rem | 1.8-2rem |
| Section padding | 64px (xl) top/bottom | 48px (lg) |
| Grid | 3-4 cols | 1 col |
| Breakpoints | 992px, 768px | - |

### Facebook / Instagram
| Format | Kích thước | Safe zone | Ghi chú |
|--------|-----------|-----------|---------|
| Feed Square | 1080x1080px | 80px mỗi cạnh | Tỷ lệ 1:1 |
| Feed Portrait | 1080x1350px | 80px cạnh, 120px top/bottom | Tỷ lệ 4:5 - khuyên dùng |
| Story / Reel | 1080x1920px | 250px top & bottom | Tỷ lệ 9:16 |
| Video thumbnail | 1280x720px | 100px mỗi cạnh | Tỷ lệ 16:9 |

**Facebook Text rule:** Text không vượt quá 20% diện tích ảnh cho paid ads.

### Zalo
| Format | Kích thước | Ghi chú |
|--------|-----------|---------|
| OA Post image | 900x600px | Tỷ lệ 3:2, JPEG tối đa 5MB |
| Story | 1080x1920px | Tương tự Instagram Story |
| Banner | 1200x400px | OA Banner chính |

### Email
| Format | Ghi chú |
|--------|---------|
| Width | 600px max |
| Header image | 600x200px |
| Product image | 300x300px hoặc 300x400px |
| Font body | Inter fallback: Arial, Helvetica |
| Font heading | Nên dùng image cho Newsreader, fallback Georgia |

---

## 9. Migration Notes

### Vấn đề hiện tại: Landing Page S1-Busy-Leader lệch palette

Landing page `04_Campaigns/Active/S1-Busy-Leader/` đang dùng bộ tokens khác với chuẩn:

| Property | S1-Busy-Leader (LỆCH) | Chuẩn v3.4 | Action |
|----------|----------------------|------------|--------|
| Primary green | `#134E4A` (Deep Jungle) | `#034d2c` (Dark Forest) | **Migrate** |
| Accent | `#D97706` (Bronze Gold) | `#b6df83` (Fresh Lime, max 5%) | **Migrate** |
| Background | `#FFFBEB` (cream) | `#ffffff` (Pure White) | **Migrate** |
| Card bg | không chuẩn | `#fbfaf5` (Pearl) + border + shadow | **Migrate** |
| Heading font | `Playfair Display` | `Newsreader` | **Migrate** |

**Priority:** Medium. Thực hiện khi redesign hoặc major update landing page này.

**Lý do không emergency:** Landing page S1 vẫn convert tốt. Migration sẽ thực hiện khi A/B test hoặc build Website v2.

---

## 10. Social Post Typography (v3.4 mới, ưu tiên dọc)

Guide chi tiết cho social content (IG, FB, TikTok, Reels). Full spec + 18 mockup thật trong SSOT HTML Section 19. Tóm tắt key rules:

### Tỷ lệ ưu tiên

- **4:5 (1080 x 1350)** cho module thumbnail + IG feed portrait — priority cao
- **9:16 (1080 x 1920)** cho Reel cover + IG/FB Story — priority cao
- 1:1 (square) và 16:9 (landscape) là legacy, chỉ dùng khi cần FB ads hoặc share link

### Size scale cho social (base 1080px, v3.4 hero bumped)

| Level | Size | Font | Use |
|-------|------|------|-----|
| **Display Hero 4:5** | **120-160px** | Newsreader italic 600, ls -0.035em, lh 0.96 | Hook dominate ảnh (module thumbnail, IG feed portrait) |
| **Display Hero 9:16** | **160-220px** | Newsreader italic 600, ls -0.04em, lh 0.92 | Hook khổng lồ dừng scroll (Reel cover, Story) |
| Title | 48-64px | Newsreader 600 | Tiêu đề post, section header |
| Body | 28-36px | Inter 400-500 | Nội dung chính, mô tả |
| Caption | 18-22px | Inter 500 uppercase tracked | Kicker, meta, author, date |

> **v3.4 hero bump:** Display hero tăng mạnh so với v3.3 (80-120px) để Pattern A Overlay có sức nặng editorial thật, không bị "nhỏ" như bao post khác trên feed. Italic 600 thay 500 cho feel đậm hơn.

### 3 patterns text + image (mỗi pattern có 6 mockup thật trong SSOT)

1. **Pattern A Overlay on image** (hero/mood) — text trên ảnh + scrim gradient. 3 ví dụ 4:5 + 3 ví dụ 9:16.
2. **Pattern B Text below image** (product/educational) — ảnh 65-72% trên, pearl block text 28-35% dưới. 3 ví dụ 4:5 + 3 ví dụ 9:16.
3. **Pattern C Top-Bottom Stacked** (quote/testimonial/philosophy) — ảnh 50-60% trên, pearl block text 40-50% dưới (text area LỚN HƠN B, nhấn vào text). 3 ví dụ 4:5 + 3 ví dụ 9:16.

### 6 templates (ưu tiên dọc)

1. **Module Thumbnail** 4:5 (T1, priority cao) — website/CRM module, catalog, blog thumbnail
2. **IG Feed Portrait** 4:5 (T2) — hero post, product launch, pillar content
3. **Reel Cover** 9:16 (T3, priority cao) — Reel, TikTok cover, Story highlight
4. **IG/FB Story** 9:16 (T4) — testimonial, promo, daily update
5. **IG Carousel** 4:5 5 slides (T5) — educational deep-dive
6. **FB Landscape** 1200x630 (T6, legacy) — article preview, FB ads, email hero

### Rules tiếng Việt key

- Italic cho emotional moment, regular cho factual
- Non-breaking space tránh widow: `cơ&nbsp;thể`
- Line-height 1.05-1.1 cho display, 1.2 cho title, 1.4-1.5 cho body
- Cấm em-dash (—), dùng comma hoặc period
- Newsreader render dấu Việt tốt, đã test trên tất cả 6 templates

---

## Changelog

| Version | Ngày | Thay đổi |
|---------|------|---------|
| v1.0 | 2026-04-23 | Initial release. Antigravity từ Brand Brain v1.2, CSS chuẩn 1-Day-Free-Trial. Approved Đoàn Tùng. |
| v1.1 | 2026-04-23 | Typography scale upgraded theo v3.0 Design System (Display 5rem, H1 3.5rem, H2 2.8rem, H3 1.75rem, H4 1.25rem). Thêm `.display` class cho editorial moments. Sync với SSOT file HTML `03_Design/TrueJuice_Design_System.html`. |
| v1.2 | 2026-04-23 | Cross-ref P3.1 Foundations (Logo + Icon + Naming) vào SSOT HTML v3.2 Section 17. 3/10 gap đóng. |
| v1.3 | 2026-04-23 | Cross-ref P3.2 Component States + Form System vào SSOT HTML v3.3 Section 18. Thêm tokens mới: `--color-focus-ring`, `--color-warning-bg`, `--color-info-bg`, `--color-disabled-bg`. 5/10 gap đóng. Vue 3.5 + Nuxt 4.4 là tech stack chuẩn cho web v2. |
| v1.4 | 2026-04-24 | **Design language v2 applied.** Sync với SSOT HTML v3.4. Key changes: (1) Background: Warm Cream `#fdfbef` → Pure White `#ffffff`. (2) Cards/blocks: Pearl `#fbfaf5` + border 1px `#efece0` + shadow `0 4px 14px rgba(0,0,0,0.04)`. (3) Heading font: Fraunces → Newsreader, weight 500-600 (thay 700). (4) Accent Lime: giới hạn max 20% diện tích. (5) Primary Dark Forest giữ nguyên. (6) Thêm Section 10 Social Post Typography. CTA upgrade thành 3-tier system (Primary/Accent/Ghost). Migration notes update cho S1-Busy-Leader. |
| v1.5 | 2026-04-24 | **Website v2 ready for P1 code.** (1) `Website_v2/design-tokens.md` v1.0 → v2.0 full rewrite khớp Brand Guide v1.4: thêm semantic states (success/warning/error/info/focus/disabled), social typography tokens, z-index scale, opacity scale, migration checklist, Tailwind config mapping, Vue/Nuxt usage examples. (2) `Website_v2/components.md` v1.0 → v2.0: TOC 30+ components + fully spec 12 Atoms (Button, Input, Select, Checkbox, Radio, Switch, Badge, Avatar, Icon, Link, Divider, Spinner) với framework-agnostic spec + Vue 3 code + Tailwind. Sections B (Molecules) & C (Organisms) pending next sessions. |
| v1.6 | 2026-04-25 | **Website v2 — full component library done.** `Website_v2/components.md` v2.1 → v2.2: thêm Section C — 12 Organisms (Header, Footer, Hero 3 variants, ProductCard, TestimonialCard, ProductGrid, QuizStep, AddressForm, VoucherInput, OrderSummary, NewsletterBlock, CTASection 3 variants). **Tổng 34 components** = 12 Atoms + 10 Molecules + 12 Organisms. Stack theo ADR-001 (Nuxt 4.4+) và ADR-003 (tự build, không Shadcn cho Organisms). Pending: `page-templates.md` 7 templates (Home, Our Story, Product Overview, Product Detail, Quiz, Dashboard, Checkout). |
| v1.7 | 2026-04-25 | **Thêm Semantic Color States — cross-channel** (gap được anh Tùng phát hiện qua Toast preview). 4 trạng thái với gam muted Sage/Persimmon/Brick/Slate (thay Tailwind chuẩn vì quá "tech SaaS"): Success `#5a8e3e`, Warning `#c47a4d`, Error `#a65656`, Info `#5e7a8c` — mỗi cái 3 tokens (fg, bg, border). + Default toast Charcoal `#2d3436`. Áp dụng cho web/email/Zalo/social/in-app. KHÔNG tính trong tỉ lệ 50/25/20/5 (semantic = burst color on-demand). Đồng bộ tone với pearl/cream/forest brand palette. |
| v1.8 | 2026-05-28 | **Bổ dung hướng dẫn sử dụng Golden Mango (#fab917) chi tiết**, WCAG contrast guidelines, Do/Don't và ví dụ áp dụng. |
| v1.9 | 2026-05-28 | **Điều chỉnh tỷ lệ sử dụng màu** (White 65%, Pearl 20%, Primary 10%, Accent 5%) và quy tắc không dùng màu Primary làm background. |

---

*Phiên bản: 1.9 | Tác giả: Antigravity (Brand Brain v1.2) + Cowork (v1.1 typography + v1.2 foundations + v1.3 states/forms + v1.4 design language v2 + v1.5 website v2 tokens + atoms + v1.6 molecules + organisms + v1.7 semantic states + v1.8 golden mango + v1.9 ratio update) | Approved: 2026-05-28*
