# Kho video ngữ pháp công khai — Học Tiếng Trung 123

Kho chứa video cho màn hình "Học ngữ pháp qua video" trong app
https://hoctiengtrung-123.pages.dev/ . App tải `manifest.json` từ repo này
mỗi lần mở màn hình, nên thêm video mới không cần build lại app.

## Thêm video mới

1. Đẩy file mp4 (dọc 720×1280) vào thư mục `videos/`, tên file không dấu,
   ví dụ `videos/ngu-phap-ba.mp4`.
2. Thêm 1 mục vào `manifest.json`:
   `{ "id": "ngu-phap-ba", "title": "...", "grammar": "把", "hsk": 3, "file": "videos/ngu-phap-ba.mp4", "description": "..." }`
3. Xong — app tự hiện video mới. Lưu ý jsDelivr cache tối đa vài giờ;
   muốn thấy ngay thì app đã có fallback raw.githubusercontent.com.

Quy trình dựng video: xem `QUY-TRINH-VIDEO-NGU-PHAP.md` trong repo
bighead135/hoctiengtrung123-videos.
