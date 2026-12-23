## P4. Phản biện tệp CSS do AI viết cho xưởng nến thơm

- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-2 (được nhờ AI giải thích hiện tượng và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng bằng công cụ và ghi vào nhật ký; không dán cả tệp `css/style.css` cho AI để nhờ tìm lỗi: tự soát bằng công cụ trước, chỉ hỏi AI về từng hiện tượng đã thấy, kèm một đoạn mã ngắn và số đo)
- Kiến thức: cả ba lesson của buổi

**Bối cảnh.** Chị Hằng, chủ xưởng nến thơm Sáp Ong, gửi trợ lý AI yêu cầu trong `yeu_cau_gui_ai.md` và nhận về `css/style.css`. Mở trên máy tính, trang trông gọn gàng nên chị định đưa lên mạng ngay. Khách của xưởng phần lớn xem bằng điện thoại, nhiều người lớn tuổi. Chị nhờ bạn soát trước.

**Yêu cầu.** Tệp có một số vấn đề thuộc phạm vi buổi học; đề không nói bao nhiêu và ở đâu.

1. Soát bằng ít nhất bốn cách: trình kiểm W3C cho HTML và trình kiểm CSS; chế độ thiết bị 390 px và 1280 px; đổi Cỡ chữ của Chrome sang Lớn rồi tải lại; cuộn trang và chuột phải, chọn Kiểm tra ở chỗ các phần tử chồng nhau. Đối chiếu từng ý của yêu cầu.
2. Với mỗi vấn đề: chỉ ra dòng, nêu hậu quả với khách, sửa trong tệp (không sửa HTML).
3. Ghi nhật ký giữ - sửa - loại bỏ, ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn đã soát và thấy đúng.

Tệp phát: `P4.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `index.html`, `css/style.css`, `yeu_cau_gui_ai.md` trong thư mục `P4`.

**Đầu ra.** `css/style.css` đã sửa và `nhat_ky.md` theo mẫu, dòng đầu là ví dụ:

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `main { width: 90%; margin: 0 auto; }` (dòng 37-40) | Giữ | Đúng ý 3 của yêu cầu: rộng 90%, nằm giữa | Ngăn Computed ở 1280 px: `width: 1152px`, lề trái phải 64px |
| ... | Giữ, Sửa hoặc Loại bỏ | ... | Thông báo của trình kiểm, kiểu tính toán, hình hộp, phần tử được chọn khi Kiểm tra |
