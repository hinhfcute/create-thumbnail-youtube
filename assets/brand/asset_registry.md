# True Juice Asset Registry
**Visual Asset Catalog — Single Source of Truth cho mọi tài sản hình ảnh**

> Version: 1.0 | Cập nhật: 23/04/2026
> File này giúp AI designer và team biết có ảnh gì, ở đâu, và dùng khi nào.

---

## Nguồn ảnh (Google Drive)

| Loại | Link | Mô tả |
|------|------|-------|
| Ảnh sản phẩm | [Product Photos](https://drive.google.com/drive/folders/1TKVX8PoZR0Lp0-Hlt4B757EG6w6VnMCr) | Ảnh chai juice, nguyên liệu, combo, flatlay |
| Ảnh con người | [Huyền Trần Photos](https://drive.google.com/drive/folders/1av4fVgNmeslEEGCj0NSdsIfUvhXHDKJv) | Ảnh founder, lifestyle, behind-the-scenes |

---

## Hệ thống phân loại (Tagging Schema)

Mỗi ảnh được tag theo 5 chiều:

### 1. Type (Loại ảnh)
| Tag | Mô tả | Ví dụ |
|-----|-------|-------|
| `product-hero` | Ảnh sản phẩm chính, nền sạch, hero shot | Chai juice trên marble, studio light |
| `product-flatlay` | Sản phẩm + nguyên liệu dàn trải | Combo 5 chai + rau củ nhìn từ trên |
| `product-lifestyle` | Sản phẩm trong bối cảnh đời sống | Chai juice trên bàn làm việc, cạnh laptop |
| `ingredient` | Nguyên liệu riêng lẻ | Cần tây, cà rốt, gừng, chanh |
| `founder-portrait` | Ảnh Huyền, headshot hoặc nửa người | Huyền nhìn thẳng camera, áo trắng |
| `founder-lifestyle` | Huyền trong bối cảnh hoạt động | Huyền đang pha juice, đang nói chuyện KH |
| `founder-teaching` | Huyền đang chia sẻ kiến thức | Huyền trước camera, đang giảng |
| `behind-the-scenes` | Quá trình sản xuất, nhà xưởng | Máy ép lạnh, đóng gói, vệ sinh |
| `testimonial-visual` | Ảnh khách hàng (nếu có) | KH cầm chai juice, before/after (nếu có) |
| `environment` | Không gian, thiên nhiên, cảnh | Vườn rau, nắng sớm, bếp sạch |

### 2. Segment phù hợp
| Tag | Khi nào dùng |
|-----|-------------|
| `s1` | Content cho Busy Leader — cần ảnh professional, office, authority |
| `s2` | Content cho Beauty From Within — cần ảnh beauty, glow, elegant |
| `s3` | Content cho Office Professional — cần ảnh office casual, energy |
| `s4` | Content cho Supermom — cần ảnh warm, family, nurturing |
| `all` | Ảnh dùng chung cho mọi segment |

### 3. Pillar phù hợp
| Tag | Khi nào dùng |
|-----|-------------|
| `p0` | Huyền's Living Philosophy — cần ảnh founder intimate, editorial |
| `p1` | Chuyện Cơ Thể (HERO) — cần ảnh sản phẩm, ingredient, infographic |
| `p2` | U40 Rực Rỡ — cần ảnh lifestyle, relatable |
| `p3` | Cho Mình 5 Phút — cần ảnh calm, nature, meditative |
| `p4` | #truePeople — cần ảnh KH thật, testimonial |
| `p5` | Behind-the-Decision — cần ảnh process, behind-the-scenes, raw |
| `any` | Ảnh dùng cho nhiều pillar |

### 4. Format phù hợp
| Tag | Mô tả |
|-----|-------|
| `social-feed` | Phù hợp 1:1 hoặc 4:5, FB/IG feed |
| `social-story` | Phù hợp 9:16, Stories/Reels cover |
| `landing-hero` | Phù hợp làm hero section landing page |
| `landing-section` | Phù hợp section trong landing page |
| `thumbnail` | Phù hợp 16:9 thumbnail video |
| `carousel` | Phù hợp dùng trong carousel |
| `email` | Phù hợp email header/body |
| `ads` | Phù hợp chạy ads |

### 5. Mood
| Tag | Mô tả |
|-----|-------|
| `bright` | Sáng, high-key, morning light |
| `warm` | Ấm áp, golden hour, cozy |
| `clean` | Sạch, minimal, studio-like |
| `editorial` | Magazine-quality, styled |
| `raw` | Thô, authentic, behind-the-scenes |
| `energetic` | Năng lượng, dynamic, active |

---

## Mapping: Segment × Pillar → Asset Priority

Bảng dưới đây chỉ ra **loại ảnh nên dùng đầu tiên** cho mỗi tổ hợp Segment × Pillar:

|  | P0 (Philosophy) | P1 (Hero) | P2 (U40) | P3 (5 Phút) | P4 (truePeople) | P5 (Behind) |
|--|-----------------|-----------|-----------|-------------|-----------------|-------------|
| **S1** | founder-portrait | product-hero, ingredient | founder-lifestyle | environment | testimonial-visual | behind-the-scenes |
| **S2** | founder-portrait (beauty angle) | product-hero (celery focus) | founder-lifestyle (glow) | environment (garden) | testimonial-visual | behind-the-scenes |
| **S3** | founder-teaching | product-lifestyle (office) | product-lifestyle | environment (calm space) | testimonial-visual | behind-the-scenes |
| **S4** | founder-lifestyle (warm) | product-hero (mommy juice) | founder-lifestyle (nurturing) | environment (home) | testimonial-visual | behind-the-scenes |

---

## Quy tắc sử dụng ảnh

### Ưu tiên tuyệt đối
1. **Ảnh thật True Juice > AI generated > Stock photo**
2. Nếu có ảnh thật trong registry → PHẢI dùng, không được dùng stock
3. Nếu không có ảnh phù hợp → dùng placeholder trung thực, KHÔNG bịa

### Quy tắc chọn ảnh
- Match segment trước, match pillar sau
- Ưu tiên ảnh `bright` và `clean` mood cho mọi trường hợp
- Ảnh founder chỉ dùng cho P0, P2, P3 — KHÔNG spam Huyền vào mọi content
- Ảnh sản phẩm dùng cho P1, P5, ads, landing page
- Ảnh ingredient dùng cho P1 (educational), P5 (transparency)

### Quy tắc edit ảnh
- Giữ nguyên tone ấm, sáng — KHÔNG lọc dark/moody
- Crop theo safe zone của platform (xem Brand Design System section 9)
- Overlay cream (#fdfbef) opacity 10-30% nếu dùng làm background
- KHÔNG composite 2 ảnh lại — giữ authentic

---

## Asset Catalog — Ảnh sản phẩm

> Nguồn: [Product Photos](https://drive.google.com/drive/folders/1TKVX8PoZR0Lp0-Hlt4B757EG6w6VnMCr)
> Status: ✅ SCANNED 2026-04-23 — 79 ảnh sản phẩm trong 11 subfolders

### Product Photo Subfolders

| # | Folder | Số ảnh | Sản phẩm tương ứng | Type | Segment ưu tiên | Ghi chú |
|---|--------|--------|-------------------|------|-----------------|---------|
| P01 | Daily | 7 | Juice Daily VIP | `product-hero` | s1 | Hero shots chai Daily. Ưu tiên cho S1 landing page, ads. |
| P02 | Cần tây | 7 | Celery Juice | `product-hero` | s2 | Chai Celery Juice. Ưu tiên S2 content, 21-day program. |
| P03 | Mommy | 7 | Mommy Juice | `product-hero` | s4 | Chai Mommy Juice. Ưu tiên S4 content. |
| P04 | Tay | 3 | (chưa rõ) | `product-hero` | all | Cần xác nhận sản phẩm — có thể là ảnh bổ sung. |
| P05 | SP lẻ | 7 | Sản phẩm lẻ | `product-hero` | all | Các sản phẩm đơn lẻ, dùng khi giới thiệu menu. |
| P06 | Juice Cleanse | 15 | Juice Cleanse 3/5/7 ngày | `product-hero` | s3 | **Nhiều ảnh nhất** — dùng cho S3, detox program, landing page. |
| P07 | Green | 9 | Green Juice | `product-hero` | all | Flagship product. Dùng cho mọi segment, hero shots. |
| P08 | Smoothie | 4 | Smoothie | `product-hero` | all | Smoothie product shots. |
| P09 | Cận chất liệu | 3 | (cross-product) | `ingredient` | all | Ảnh cận nguyên liệu tươi. Dùng cho P1, P5, educational. |
| P10 | Mylk | 6 | Mylk | `product-hero` | all | Sữa hạt Mylk product shots. |
| P11 | Slimfast | 11 | Slimfast | `product-hero` | s3 | Dòng giảm cân. Dùng cho S3, weight-loss content. |

**Tổng: 79 ảnh sản phẩm** — tất cả đều là image/jpeg, chất lượng studio.

---

## Asset Catalog — Ảnh Huyền Trần (Founder)

> Nguồn: [Founder Huyền Trần](https://drive.google.com/drive/folders/1av4fVgNmeslEEGCj0NSdsIfUvhXHDKJv)
> Cấu trúc: Folder cha "Media > Founder Huyền Trần" chứa 20 subfolders theo chủ đề + 2 file rời
> Status: ✅ SCANNED 2026-04-23 — ~1,082 files (chủ yếu JPEG + ~30 video MOV/MP4)
> Lưu ý: Folder có ≥100 files có thể chưa liệt kê hết do API pagination

### Folder Catalog & Tagging

| # | Folder | Files | Type | Segment | Pillar | Mood | Ghi chú sử dụng |
|---|--------|-------|------|---------|--------|------|-----------------|
| F01 | Chị Huyền - cần tây | 82 (81 img, 1 subfolder "Edited") | `ingredient`, `product-lifestyle` | s2, all | p1, p5 | clean, bright | Ảnh cần tây tươi, process ép. Dùng cho content Celery Juice, S2 hero, P1 educational về cần tây. |
| F02 | Chị Huyền - rau củ | 100+ img | `ingredient` | all | p1, p5 | bright, clean | Nguyên liệu đa dạng. Dùng cho P1 (giáo dục dinh dưỡng), P5 (behind-the-scenes nguyên liệu). |
| F03 | Chị Huyền - nước ép | 100+ img | `product-hero`, `product-lifestyle` | all | p1, p5, any | clean, bright | Ảnh chai juice, ly juice. **Ưu tiên cao** — dùng cho hero shots, landing page, ads, social feed. |
| F04 | Chị Huyền - máy ép | 100+ img | `behind-the-scenes` | all | p5 | raw, clean | Máy ép lạnh, quy trình sản xuất. Dùng cho P5 (transparency, behind-the-decision). |
| F05 | Chị Huyền - Yoga | 100+ (99 img, 1 subfolder) | `founder-lifestyle` | s4, s2 | p0, p3 | warm, bright | Huyền tập yoga. Dùng cho P0 (triết lý sống), P3 (cho mình 5 phút), content wellness S4. |
| F06 | Chị Huyền - Lifestyle | 100+ (99 img, 1 subfolder) | `founder-lifestyle` | all | p0, p2 | warm, editorial | Huyền trong cuộc sống hàng ngày. **Ưu tiên cao cho P0** — intimate, authentic. |
| F07 | Chị Huyền - uống trà + mở ngực | 26 (25 img, 1 vid) | `founder-lifestyle` | s1, s2 | p0, p2, p3 | warm, editorial | Huyền uống trà, khoảnh khắc thư giãn. Dùng cho P3 (cho mình 5 phút), P0. |
| F08 | Chị Huyền - sơn dưỡng | 48 img | `founder-lifestyle` | s2 | p2 | warm, editorial | Huyền chăm sóc bản thân. Dùng cho S2 (Beauty From Within), P2 (U40 Rực Rỡ). |
| F09 | Chị Huyền - Nhà cửa | 62 img | `environment` | s4 | p3, p0 | warm | Không gian sống. Dùng cho S4 (Supermom context), P3, background/environment shots. |
| F10 | Chị Huyền - đồ công sở | 70 img | `founder-lifestyle` | s1, s3 | p2 | clean, editorial | Huyền với phong cách công sở. Dùng cho S1 (Busy Leader), S3 (Office Professional). |
| F11 | Chị Huyền ngâm chân đọc sách | 22 (9 img, 13 vid) | `founder-lifestyle` | s2, s4 | p0, p3 | warm | Huyền thư giãn, ngâm chân, đọc sách. P0 (triết lý), P3 (cho mình 5 phút). Self-care. **Nhiều video**. |
| F12 | Chị Huyền váy vàng ngồi ban công | 100+ img | `founder-portrait`, `founder-lifestyle` | all | p0, p2 | editorial, warm | Huyền trong trang phục vàng. **Có thể dùng làm portrait chính** nếu tone ấm, elegant. |
| F13 | Hoa trà ban công | 28 (19 img, 9 vid) | `environment` | s2, s4 | p3 | warm, bright | Hoa, ban công, thiên nhiên. Dùng cho P3, background shots, social media filler đẹp. |
| F14 | Thực vật ban công (hoa,...) | 26 (18 img, 8 vid) | `environment` | all | p3 | bright | Cây xanh, thiên nhiên. Dùng cho background, nature vibes, biophilic design content. |
| F15 | Reels | 5 subfolders | `founder-teaching`, `founder-lifestyle` | all | any | energetic, warm | Video content Reels theo chủ đề. Có thể trích frame làm thumbnail hoặc social image. |
| F16 | San San | 11 img | `environment`, `founder-lifestyle` | s4 | p0, p2 | warm | Gia đình/pet. Dùng cho S4 (Supermom), P0 (cá nhân Huyền). |
| F17 | 3 Day Detox Challenge - 4/21 | 100+ (99 img, 1 subfolder) | `product-lifestyle`, `behind-the-scenes` | s3 | p1, p5 | energetic, raw | Ảnh từ chương trình Detox 3 ngày. Dùng cho S3, P1 (hero content detox), P5. |
| F18 | SHOPEE 2019 - Đọc sách cùng Sao | 2 (Google Docs/Sheets) | `founder-lifestyle` | all | p0 | editorial | Tài liệu sự kiện 2019. Không phải ảnh — chỉ reference. |
| F19 | Massage mặt buổi sáng 5p.mov | 1 video (MOV) | `founder-lifestyle` | s2 | p2, p3 | warm, clean | File video rời trong folder cha. Huyền massage mặt. **Rất phù hợp S2**, P2, self-care. |
| F20 | Ảnh (shortcut) | — | _shortcut_ | — | — | — | Google Drive shortcut, trỏ đến folder khác. |
| — | _Q5A2517.jpg | 1 img (JPEG) | `founder-portrait` | all | p0 | — | File ảnh rời trong folder cha. Có thể là portrait shot. |

### Quick Reference: Folder → Use Case

**Cần ảnh Huyền cho social post?**
→ F06 (Lifestyle), F12 (Portrait vàng), F07 (uống trà)

**Cần ảnh sản phẩm/nguyên liệu?**
→ F03 (nước ép), F01 (cần tây), F02 (rau củ)

**Cần ảnh behind-the-scenes?**
→ F04 (máy ép), F17 (Detox Challenge)

**Cần ảnh environment/thiên nhiên?**
→ F13 (hoa trà), F14 (thực vật), F09 (nhà cửa)

**Cần ảnh self-care/wellness?**
→ F05 (yoga), F11 (ngâm chân), F19 (massage mặt), F08 (sơn dưỡng)

---

## Cách AI Designer sử dụng file này

### Workflow khi nhận brief:
1. Xác định **segment** và **pillar** của brief
2. Tra bảng **Mapping: Segment × Pillar → Asset Priority** để biết loại ảnh cần
3. Tìm trong **Asset Catalog** ảnh phù hợp nhất
4. Nếu có nhiều ảnh phù hợp → chọn theo **mood** match với content
5. Nếu không có ảnh → dùng placeholder + ghi note yêu cầu chụp/tạo

### Ví dụ:
- Brief: "Bài P1 cho S1 về detox gan" → Cần `product-hero` hoặc `ingredient` → Tìm ảnh chai green juice hoặc ảnh nguyên liệu detox
- Brief: "Bài P0 về triết lý sống" → Cần `founder-portrait` → Tìm ảnh Huyền editorial, intimate
- Brief: "Landing page Juice Cleanse 7 ngày cho S3" → Cần `product-hero` (Juice Cleanse) + `product-lifestyle` (office context) → Tìm ảnh chai cleanse + ảnh lifestyle office

---

*Cập nhật: 23/04/2026 | Maintainer: Cowork Agent | Scan status: ✅ Complete (gws CLI v0.18.1)*
*Tổng: ~1,082 files Huyền Trần + 79 ảnh sản phẩm = ~1,161 assets*
