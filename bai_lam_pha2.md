# BÀI LÀM PHA 2 – HACKATHON 01 (ĐỀ ÔN TẬP)

- **Mã đề:** Ôn tập
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file cinesao/css/style.css.

- [x] Ảnh co giãn
- [x] Thẻ phim 1 / 2 / 3 mỗi hàng
- [x] Header, hero, chân trang xếp dọc dưới 768px
- [x] Sidebar dưới nội dung dưới 1024px, bên phải từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Thiếu .hero-img { width: 100%; } ở base và thiếu align-items: stretch; width: 100%; cho .layout / .sidebar dưới 1024px | Ở màn < 768px và < 1024px, ảnh hero không rộng hết khung và sidebar không trải hết chiều ngang khi xếp dọc   | Thêm width: 100% cho .hero-img ở mobile-first; đặt align-items: stretch cho .layout và flex: 1 1 auto; width: 100% cho .sidebar dưới 1024px |
| 2 | @media (min-width: 1024px) đặt .movie-card { flex-basis: 33.33%; } | Ở màn >= 1024px (như 1280px), 3 thẻ cộng gap: 1.5rem vượt khung hoặc không khớp yêu cầu flex-basis: 30% ở đề |Đổi thành flex-basis: 30%; (hoặc calc((100% - 3rem) / 3)) |
| 3 | Thiếu quy tắc mobile-first cho .movie-card { flex-basis: 100%; } và không xử lý position: sticky / align-self của .sidebar ở mobile | Thiếu quy tắc mobile-first cho .movie-card { flex-basis: 100%; } và không xử lý position: sticky / align-self của .sidebar ở mobile | Thêm .movie-card { flex-basis: 100%; } ở gốc và reset .sidebar { position: static; align-self: stretch; } dưới 1024px |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ phim trên hàng đầu | Chiều rộng thẻ phim đầu tiên (px) | Sidebar nằm bên phải hay bên dưới | Trang có cuộn ngang không |
|---|---|---|---|---|
| 390px | 1 | 351px | bên dưới | không |
| 768px | 2 | 331.77px | bên dưới  | không |
| 1280px | 3 | 253.8px | bên phải | không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Toàn bộ số đo về số thẻ phim trên mỗi hàng (1/2/3), vị trí sidebar (bên dưới ở 390px và 768px, bên phải ở 1280px) và việc không có cuộn ngang đều khớp yêu cầu ở Mục 4.7
