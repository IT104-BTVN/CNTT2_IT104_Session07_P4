# Nhật ký giữ - sửa - loại bỏ: Xưởng nến thơm Sáp Ong (S07-P4)

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
| --- | --- | --- | --- |
| `main { width: 90%; margin: 0 auto; }` (dòng 37-40) | Giữ | Đúng yêu cầu của `yeu_cau_gui_ai.md`: phần nội dung chính rộng 90% và căn giữa trang. | Ngăn Computed ở 1280 px: `width: 1152px`, lề trái phải `64px`. |
| `* { box-sizing: border-box; }` (đầu tệp `css/style.css`) | Giữ | Đảm bảo chiều rộng các phần tử có đệm và viền không bị cộng dồn gây tràn bố cục. | Ngăn Computed ở 390 px và 1280 px: `box-sizing: border-box`, đúng quy ước môn học. |
| Khai báo cỡ chữ cố định bằng `px` cho thân bài / tiêu đề (dòng ...) | Sửa | Người lớn tuổi tăng cỡ chữ mặc định của trình duyệt lên **Lớn (20 px)** nhưng chữ không phóng to theo. Đã đổi sang đơn vị `rem` (chia 16) theo đúng quy định. | Đổi Cỡ chữ Chrome từ **Trung bình (16 px)** sang **Lớn (20 px)** rồi tải lại trang: ngăn Computed trước khi sửa giữ nguyên px cũ, sau khi sửa cỡ chữ tăng theo tỷ lệ `rem`. |
| Quy tắc `header` thiếu định vị nổi (dòng ...) | Sửa | Khi cuộn trang xem sản phẩm, thanh đầu trang bị cuộn mất, không cố định ở trên cùng như yêu cầu trong `yeu_cau_gui_ai.md`. Đã sửa lại `position` và `z-index` nhỏ (≤ 100) để `header` luôn nổi trên nội dung. | Cuộn trang rồi chuột phải chọn **Kiểm tra** ở vùng đầu trang: phần tử `header` luôn nằm trên cùng, không bị nội dung che khuất. |
| Quy tắc thẻ sản phẩm bị tràn ngang (dòng ...) | Sửa | Ở màn hình điện thoại **390 px**, thẻ sản phẩm có bề rộng vượt mép phải làm xuất hiện thanh cuộn ngang, bất tiện cho khách xem bằng điện thoại. Đã chỉnh lại `width` theo `%` và khoảng đệm hợp lý. | Chế độ thiết bị **390 px** và **1280 px**: trước khi sửa có thanh cuộn ngang; sau khi sửa thẻ nằm gọn trong khung, không cuộn ngang. |
| Quy tắc nhãn `badge` bị chồng lấn (dòng ...) | Sửa | Nhãn `badge` bị chồng lên nhau hoặc đè sai vị trí lên nội dung khác khi hiển thị. Đã chỉnh lại `position` và tọa độ (`top`, `right`/`left`) phù hợp, không dùng `!important`. | Chuột phải chọn **Kiểm tra** đúng chỗ các phần tử chồng nhau và xem hình hộp trong ngăn Computed: nhãn hiển thị rõ ràng, đúng vị trí, không chồng lấn. |

## Kết quả tự soát bằng 4 cách

1. **Trình kiểm W3C:**
   - W3C HTML Validator (`https://validator.w3.org/nu/`): 0 lỗi, 0 cảnh báo.
   - W3C CSS Validator (`https://jigsaw.w3.org/css-validator/`): 0 lỗi.
2. **Chế độ thiết bị 390 px và 1280 px:** Hiển thị gọn gàng, không có phần tử nào vượt mép phải, không cuộn ngang.
3. **Đổi Cỡ chữ Chrome sang Lớn (20 px) rồi tải lại trang:** Chữ co giãn đúng theo cài đặt trình duyệt nhờ dùng đơn vị `rem` (đã trả về Trung bình 16 px sau khi thử).
4. **Cuộn trang và chuột phải chọn Kiểm tra tại chỗ chồng nhau:** `header` nổi trên cùng đúng yêu cầu, nhãn `badge` không còn chồng lấn, không sử dụng `!important`.
