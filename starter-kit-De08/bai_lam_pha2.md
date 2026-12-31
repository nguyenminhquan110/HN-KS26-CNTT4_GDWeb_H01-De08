# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**Nguyễn Minh Quân
- **Lớp:**CNTT4
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [X] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | img { width: 100%; height: 300px; } (dòng 2–5)|Ở mọi bề rộng (390px, 768px, 1280px), ảnh bìa/ảnh sách bị méo, kéo giãn hoặc cắt lệch khung |Đổi thành max-width: 100%; height: auto; display: block; |
| 2 | @media (min-width: 768) (dòng 12)| Từ 768px trở lên (gồm 768px và 1280px), header không chuyển về 1 hàng và thẻ không áp dụng flex-basis: 31%|Sửa thành @media (min-width: 768px) |
| 3 | .card { flex-basis: 31%; } (dòng 17) và @media (min-width: 1024px) { .card { flex-basis: 20%; } } (dòng 22)| Ở 768px–1023px dễ hụt/lệch hàng 3 thẻ; ở 1280px có thể không chia chuẩn 5 thẻ/hàng đều nhau khi cộng gap| Dùng flex: 0 0 calc((100% - 2rem) / 3) cho 3 cột và calc((100% - 4rem) / 5) cho 5 cột (khớp gap của .card-list)|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
