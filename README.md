# Kho video ngữ pháp công khai — Học Tiếng Trung 123

Kho chứa video cho tab "Video" trong màn Ngữ pháp của app
https://hoctiengtrung-123.pages.dev/ . App tải `manifest.json` từ repo này
mỗi lần mở tab và chỉ hiện video đúng cấp HSK người dùng đang học,
nên thêm video mới không cần build lại app.

## Cấu trúc thư mục

Video chia theo cấp HSK:

```
videos/
  hsk1/   hsk2/   hsk3/   hsk4/   hsk5/   hsk6/
manifest.json
```

## Thêm video mới

1. Đẩy file mp4 (dọc 720×1280) vào thư mục cấp tương ứng, tên file không dấu,
   ví dụ `videos/hsk3/ngu-phap-ba.mp4`.
2. Thêm 1 mục vào `manifest.json`, đường dẫn file kèm thư mục cấp:
   `{ "id": "ngu-phap-ba", "title": "...", "grammar": "把", "hsk": 3, "file": "videos/hsk3/ngu-phap-ba.mp4", "description": "..." }`
3. Xong — app tự hiện video mới cho người học ở cấp đó. Lưu ý jsDelivr cache
   tối đa vài giờ; muốn thấy ngay thì app đã có fallback raw.githubusercontent.com.

Quy trình dựng video: xem `QUY-TRINH-VIDEO-NGU-PHAP.md` trong repo
bighead135/hoctiengtrung123-videos. Video mới đăng TikTok thì đẩy luôn sang
repo này theo đúng cấu trúc trên.
