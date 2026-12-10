# Russian Listening Lab (A1–A2)

Thư viện học nghe tiếng Nga theo podcast. Mở `index.html` trong trình duyệt để chọn Episode 1–8.

## Cấu trúc
- `index.html`: trang chủ chọn bài.
- `lessons/lesson-XX.html`: trang học của từng tập.
- `lessons/lesson-XX.json`: dữ liệu nội dung có cấu trúc của Episode 3–8.
- `lessons/lesson-XX.srt`: phụ đề gốc theo mốc thời gian, Episode 3–8.
- `audio/lesson-XX.mp3`: audio gốc của từng tập.

## Tính năng Episode 3–8
- Nghe audio toàn bài.
- Nhấn nút Play ở đầu từng khối phụ đề để nghe đoạn tương ứng.
- Tự động tô sáng khối đang phát theo mốc thời gian SRT.
- Bản dịch tiếng Việt theo từng khối phụ đề.
- Từ vựng theo chủ đề có đánh dấu trọng âm, nghĩa và ghi chú.
- Mẫu câu, ngữ pháp và bài tập tự kiểm tra.

**Lưu ý:** Một số khối SRT chứa nhiều câu nói. Nút Play từng dòng phát theo đúng khoảng thời gian của khối phụ đề, không tách cắt nhỏ hơn dữ liệu SRT gốc.

## Đưa lên GitHub Pages
1. Upload toàn bộ nội dung thư mục này vào thư mục gốc của repository.
2. Đảm bảo thư mục `audio/` và `lessons/` được giữ nguyên cấu trúc.
3. Vào Settings → Pages → Deploy from a branch → chọn `main` và `/ (root)`.
4. Địa chỉ trang thường có dạng `https://<username>.github.io/<repository>/`.

Không đổi tên các file MP3 nếu không đồng thời cập nhật đường dẫn trong các trang HTML.
