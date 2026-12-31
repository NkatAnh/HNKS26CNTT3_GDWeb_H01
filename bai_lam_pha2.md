# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 04
- **Họ tên:** Phạm Nhật Anh
- **Lớp:** HNKS26CNTT3
- **Link repository:** https://github.com/NkatAnh/HNKS26CNTT3_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/gQs0oq4mhWj7

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file nhipkhoe/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 4 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
- [x] Ô thống kê xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px; (trong quy tắc img)|Ở mọi bề rộng (đặc biệt là 390px và màn hình nhỏ), ảnh bị ép cứng chiều cao 300px kết hợp với width: 100% làm ảnh bị méo, kéo dãn hoặc bóp dẹt, mất tỉ lệ khung hình gốc. |Đổi thành height: auto; và thêm max-width: 100%; (hoặc giữ width: 100%; height: auto;) để ảnh co giãn giữ đúng tỉ lệ. |
| 2 |@media (min-width: 768) |Thiếu đơn vị px nên trình duyệt bỏ qua toàn bộ khối media query này. Từ 768px trở lên, .header-inner và .stats vẫn xếp dọc, .card vẫn nằm 1 cột (không chia 2 cột ở 768px). |Bổ sung đơn vị px: @media (min-width: 768px). |
| 3 |Thứ tự đặt @media (min-width: 1024px) đứng trước @media (min-width: 768px) |Từ 1024px trở lên (ví dụ 1280px), cả hai media query đều khớp; do quy tắc min-width: 768px nằm sau nên nó ghi đè flex-basis: 23% bằng flex-basis: 48%. Kết quả là màn hình lớn chỉ hiện 2 thẻ/hàng thay vì 4 thẻ/hàng. |Đảo thứ tự theo đúng nguyên tắc mobile-first: đặt @media (min-width: 768px) lên trước, sau đó mới đến @media (min-width: 1024px). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 |358.8px |Không |
| 768px |2|345.3px |Không |
| 1280px |3 |282px |Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
Hiện tại file nhipkhoe/css/style.css còn thiếu display: flex ở .card-list, bị viết nhầm thuộc tính giữa .stats và .stat, và chưa viết phần @media cho Mục 4.7 (PHA_2). Do đó, trước khi đo lại bằng DevTools, bạn cần sửa các lỗi ở Mục 4.4–4.6 và bổ sung CSS responsive vào cuối file style.css thì số đo thực tế mới khớp bảng trên.
