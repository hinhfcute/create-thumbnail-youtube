# Create Thumbnail YouTube — True Juice

Skill nội bộ dùng để tạo thumbnail YouTube True Juice từ một `Mã bài` trong Master Calendar, kiểm tra theo brand guide, tải file hoàn chỉnh lên Google Drive và ghi lại link vào cột `Thumb youtube`.

## Skill làm gì?

1. Tìm đúng dòng trong sheet `Lich San Xuat` theo `Mã bài` do người dùng cung cấp.
2. Đọc kịch bản ở cột `Link kich ban`; nếu không có thì dùng caption ở cột `Link caption`.
3. Chọn ảnh từ kho ảnh True Juice trên Google Drive và đề xuất bố cục, hook, ảnh nguồn.
4. Dừng để chờ người dùng duyệt kế hoạch.
5. Tạo thumbnail 1280×720 px, kiểm tra logo, font, màu sắc và khả năng đọc trên màn hình nhỏ.
6. Upload `<Mã bài>.png` lên thư mục review của Drive.
7. Ghi link đã xác minh vào cột O — `Thumb youtube` — của đúng dòng trong Master Calendar.

## Yêu cầu trước khi dùng

- Chạy trong môi trường Codex/agent có thể đọc skill từ workspace.
- Đã kết nối Google Drive và có quyền đọc/ghi Master Calendar, thư mục review và hai thư mục ảnh nguồn.
- Có skill `design-poster` và công cụ tạo/chỉnh ảnh `imagegen`.
- Người dùng phải cung cấp một `Mã bài`; skill không tự chọn bài.

Các nguồn online skill đang sử dụng:

- [Product Photos](https://drive.google.com/drive/folders/1TKVX8PoZR0Lp0-Hlt4B757EG6w6VnMCr)
- [Huyền Trần Photos](https://drive.google.com/drive/folders/1av4fVgNmeslEEGCj0NSdsIfUvhXHDKJv)
- Master Calendar và thư mục review được khai báo trong `SKILL.md`.

## Cài đặt

Clone repo vào thư mục skill của workspace:

```powershell
git clone https://github.com/hinhfcute/create-thumbnail-youtube.git .codex/skills/create-thumbnail-youtube-upload-drive
```

Sau khi clone, kiểm tra có các file chính:

```text
create-thumbnail-youtube-upload-drive/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    ├── brand/
    ├── fonts/
    ├── logo/
    └── references/
```

Nếu workspace chưa có thư mục đầu ra, tạo:

```text
03_Design/Assets/images/Thumbnail-youtube/
```

## Cách sử dụng

Yêu cầu ngắn gọn:

```text
Dùng skill create-thumbnail-youtube-upload-drive tạo thumbnail cho Mã bài P3.06.13.
```

Yêu cầu có lựa chọn layout:

```text
Tạo thumbnail YouTube cho Mã bài P1.05.08, dùng layout botanical P1.05.08.
```

Agent sẽ trình bày kế hoạch gồm layout, ảnh tham chiếu, hook tiếng Việt và ảnh Drive được đề xuất. Chỉ cần trả lời xác nhận khi các thông tin đó đúng. Sau lần duyệt này, skill sẽ thực hiện tiếp phần tạo ảnh, upload và cập nhật Master Calendar.

## Asset đi kèm

| Thư mục | Nội dung |
|---|---|
| `assets/brand/` | Brand Guide 2026, guideline cũ để đối chiếu và asset registry |
| `assets/fonts/` | Newsreader cho headline, Inter cho supporting text |
| `assets/logo/` | Logo tối và logo trắng nền trong suốt |
| `assets/references/` | Mẫu bố cục mặc định và mẫu botanical P1.05.08 |

Ảnh sản phẩm và ảnh founder không được sao chép toàn bộ vào repo; skill lấy đúng ảnh gốc từ các thư mục Google Drive ở trên theo từng `Mã bài`.

## Kết quả mong đợi

- PNG 1280×720 px, tên file `<Mã bài>.png`.
- Link Drive đã được kiểm tra.
- Ô cột O của đúng dòng trong `Lich San Xuat` đã được cập nhật và đọc lại.

Nếu upload thành công nhưng ghi sheet thất bại, skill phải báo link Drive và chỉ thử lại bước ghi sheet, không upload thêm bản trùng.

## Lỗi thường gặp

- **Không tìm thấy `Mã bài`:** kiểm tra chính tả và chắc chắn mã chỉ xuất hiện ở một dòng.
- **Không đọc được kịch bản/caption:** cấp quyền cho link hoặc gửi trực tiếp nội dung cho agent.
- **Không tải được ảnh nguồn:** kiểm tra quyền truy cập hai thư mục ảnh Drive.
- **Không cập nhật được cột O:** kiểm tra quyền chỉnh sửa Master Calendar; không upload lại thumbnail nếu Drive đã có file.
- **Thiếu font/logo/reference:** pull lại repo và kiểm tra thư mục `assets/` còn nguyên vẹn.

## Ghi chú

Repo không kèm giấy phép cho toàn bộ project. Hai font Newsreader và Inter giữ giấy phép SIL Open Font License trong `assets/fonts/`.
