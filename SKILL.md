---
name: create-thumbnail-youtube-upload-drive
description: "Create a True Juice YouTube thumbnail for a Master Calendar Mã bài using its script or backup caption, validate brand and asset rules, upload the finished thumbnail to Drive, and write its verified link into Master Calendar column O."
---

# Create Thumbnail Youtube Upload Drive

Create, quality-check, and deliver one True Juice YouTube thumbnail from the Master Calendar. The user supplies a `Mã bài`; do not select an arbitrary row. Treat this as a workflow: do not start generation, editing, or upload until the user explicitly approves the proposed plan.

## Defaults

- Canvas: `16:9` YouTube thumbnail.
- Local thumbnail folder: `03_Design/Assets/images/Thumbnail-youtube/`.
- Drive review folder ID: `1-be2sSQCLXCH1ogD0RiwfNtO7owJrpBO`.
- Master Calendar spreadsheet ID: `1Q72--HwV_i-t0UpuqXvRVPcpi8kHDqUwtCX_Ru92fX4`, sheet: `Lich San Xuat`.
- Brand authority: read both `assets/brand/Brand_Guide_2026.md` and `assets/brand/Brand_Guideline.md` for every thumbnail. Apply both where compatible. If a rule conflicts, follow `Brand_Guide_2026.md` (including Newsreader for headlines, Inter for support, and the current palette).
- Logo: use only `assets/logo/logo.png` or `assets/logo/logo_w.png`. It must remain transparent, be placed in the top-right corner, and never sit on a separately added white, pearl, boxed, or decorated background.
- Human imagery: when the user identifies a person or source image, use only that approved person/image. Do not introduce another person.
- Source photo groups: use [Product Photos](https://drive.google.com/drive/folders/1TKVX8PoZR0Lp0-Hlt4B757EG6w6VnMCr) for juice, product, and ingredient imagery and [Huyền Trần Photos](https://drive.google.com/drive/folders/1av4fVgNmeslEEGCj0NSdsIfUvhXHDKJv) for founder imagery. These are the source folders listed in `assets/brand/asset_registry.md`. Both groups work with the default full-bleed layout. Prefer juice imagery when the hook centers on a recipe, ingredient, or product. Prefer founder imagery when Huyền Trần is central to the story, advice, or demonstration.
- Batch imagery: represent both photo groups across a batch when they fit its hooks. Assign a distinct Drive source file ID to each thumbnail.
- Typography: render headline text with `assets/fonts/Newsreader-Normal-700.ttf`; render supporting text with the bundled Inter files in `assets/fonts/`. Never ask an image model to draw final text, and never substitute a `Newsreader-like` approximation.
- Default YouTube layout: **Ảnh tràn khung, phủ mờ bên trái**. Use `assets/references/P3.05.13-youtube-1200x720-faded.png` as the visual reference when the request supplies a `Mã bài` without choosing a layout.
- Alternate YouTube layout: Use `assets/references/P1.05.08.png` when the user specifically requests the `P1.05.08` template or the previous botanical layout. Reproduce its light, image-right composition exactly: the large dark-green Newsreader headline and Inter support copy remain in the same left reading area; the subject image remains in the same right-side field; the transparent dark logo remains in the same top-right position; and the lime botanical/line accents retain the same placement, scale, and visual restraint. Preserve the template's negative space, alignment, proportions, and soft image-to-text transition. Do not introduce vertical/curved split panels, oversized graphic shapes, alternate decorative systems, or a different typography treatment. Only the approved Vietnamese copy and the background/subject image may change for each video. The reference photo and copy themselves may not be reused.

## Master Calendar input

Require `Mã bài` as the input. Locate exactly one matching row in `Lich San Xuat`; inspect the header row to identify the Mã bài column rather than assuming its position. Use the script in column J (`Link kich ban`) as the primary content source. If there is no script, use the caption in column M (`Link caption`) of that same row automatically, without a separate source confirmation. Read the selected content, following its link if needed. If neither source is available, ask the user for the script or caption.

Do not read, write, or use the YouTube Upload Queue as part of this workflow. Do not infer or add medical, performance, product, or testimonial claims beyond the selected script or caption.

Select source imagery exclusively from the approved Drive photo folders above and their subfolders. Use the selected script or caption to choose an image that fits the hook and follows the user's image or person requirements. If access is blocked or neither folder has a suitable photo, report the issue and ask for access or an eligible Drive photo link.

## Workflow

1. Locate and read the Master Calendar row by `Mã bài`, then read the content selected under Master Calendar input and both brand guides listed above before designing.
2. Select the layout before requesting approval. Use **Ảnh tràn khung, phủ mờ bên trái** by default and follow a different layout when the user explicitly selects one. Inspect the selected layout reference. If it cannot be visually inspected, ask for access or a supplied copy before proceeding.
   - Use the Google Drive connector to browse both photo groups and relevant subfolders. Follow pagination for the folders being searched and shortlist downloadable image files. Inspect the candidates in the Drive viewer or open temporary copies for visual review. When both groups fit, present one juice candidate and one founder candidate with the exact filename and regular Drive file link. Identify the recommended photo and explain how it supports the hook. When only one group fits or the user specifies an eligible Drive photo, present that choice.
   - State the layout name, reference filename, Vietnamese hook, and recommended Drive photo in the proposed plan. Wait for explicit approval.
3. Use the approved Drive photo's file ID to retrieve the original. Confirm the MIME type and source URL using Drive metadata, then use the Google Drive `fetch` action with `download_raw_file=true` and `include_base64=false`. Use the materialized path when available. If the connector returns only an authenticated `file_uri.download_url`, transfer the bytes to temporary work storage and verify the original opens as an image. Use the host's approved network access if the renderer's sandbox blocks that transfer. Refer to the regular Drive file link in user-facing reports. Render the 16:9 thumbnail while preserving protected source imagery and person identity.
   - For **Ảnh tràn khung, phủ mờ bên trái**, use `design-poster` Pattern A. Scale the selected photo proportionally to fill the canvas and frame the subject on the right. Place the copy over the photo on the left. Compose a soft pearl (`#fbfaf5`) overlay that fades from left to right behind the copy and becomes transparent before the main subject. Keep the face, glass or product, and visible packaging clear. Reserve an area of the photo with clear contrast for the official logo in the top-right corner. Use the photo, typography, and official logo as the layout elements.
   - For the alternate `P1.05.08` layout, reproduce its locked composition using `design-poster` and `imagegen` as appropriate.
4. Compose the final Vietnamese typography deterministically using embedded local font files: Newsreader for headlines and Inter for support copy. Do not rely on an image model to render final text.
5. Composite the official transparent logo as the final branding step. Keep it in the top-right corner with clear contrast and breathing room; use the white variant only when the local image area is dark.
6. Verify the final PNG is 1280×720 px, uses the approved Drive photo and brand colors, and follows the 2026 brand guide. Check Vietnamese diacritics, the Newsreader headline and Inter supporting text, and contrast and clear space around the official transparent logo at the top right. Open a mobile-size preview and compare the PNG with the approved layout reference.
   - For the default **Ảnh tràn khung, phủ mờ bên trái** layout, match the full-bleed photo, right-side subject, left-side copy, and smooth pearl fade of the Doctor Green reference. Verify that the copy, subject details, and logo remain clear at mobile size. Use the reference for composition and export the final PNG at the workflow size.
   - For the alternate `P1.05.08` layout, match its text and subject areas, alignment, scale, whitespace, logo, and botanical accents.
7. Open the final PNG and verify the official transparent True Juice logo is visible in the top-right. Keep source photo and preview copies in temporary staging only and clean them up after rendering and verification. The Drive file is the deliverable.
8. Upload `<Mã bài>.png` immediately after quality checks under the approved run, without a separate upload confirmation. Verify its file ID, URL, and destination folder. If an upload result is uncertain, check the folder before retrying to avoid duplicates.
9. Re-resolve the exact `Mã bài` in `Lich San Xuat` and confirm column O is `Thumb youtube`. Write the verified Drive URL only to column O on that unique matching row, then read the cell back. If the sheet write fails, report the verified Drive URL and retry the write without repeating the upload.

## Deliverable report

Report the verified Drive link and updated cell for review. Report which step succeeded if delivery is incomplete.
