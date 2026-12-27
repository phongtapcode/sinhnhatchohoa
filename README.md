# 🎂 Món quà sinh nhật

Trang web chúc mừng sinh nhật bằng tiếng Việt, xưng “tớ – cậu”. Mở `index.html` trong trình duyệt để xem. Trang dùng HTML, CSS và JavaScript thuần, không cần cài đặt hay biên dịch.

## Mở quà

- Bấm **Có** để đi qua các câu hỏi mở đầu.
- Chọn **Lời chúc** để xem 6 điều ước cho tuổi mới.
- Chọn **Lá thư**, đợi chữ hiện hết rồi chạm vào thư để đọc lời nhắn bí mật.
- Bấm 🎵 để phát hoặc tạm dừng nhạc.

## Tùy chỉnh

Trong `index.html`, sửa `questions` để đổi câu hỏi, `textParts` để viết thư và `SECRET_MESSAGE` để đổi lời nhắn cuối. Các lời chúc nằm trong phần `memory-wrap`.

Để hiện thời gian quen nhau, điền ngày thật vào `ANNIVERSARY_DATE` theo dạng `YYYY-MM-DDT00:00:00`. Để trống nếu muốn ẩn bộ đếm.

Đặt ảnh vào thư mục [images](images/) theo [bảng tên ảnh và lời chúc](images/HUONG-DAN.md). Giữ nhạc nền bên cạnh `index.html`.

| Tệp | Nội dung |
| --- | --- |
| `background.jpg` | Ảnh nền |
| `music.mp3` | Nhạc nền |
| `profile.jpg` | Ảnh đại diện tùy chọn, mặc định là bánh sinh nhật |
| `memory1.jpg` đến `memory6.jpg` | Ảnh tùy chọn cho từng lời chúc. Khi thiếu ảnh, trang hiện biểu tượng tương ứng. |

Trang tải phông chữ từ Google Fonts và thư viện pháo giấy canvas-confetti từ jsDelivr khi có mạng.

## Đưa trang lên mạng

- Với Vercel, nhập kho mã nguồn và chọn **Deploy**.
- Với GitHub Pages, vào **Settings → Pages**, chọn nhánh chứa trang và thư mục gốc rồi lưu.

Xem điều khoản sử dụng mã nguồn trong [giấy phép](LICENSE).
# sinhnhatchohoa
