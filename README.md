# Demo skill AI hỗ trợ tìm khách hàng

Video 1 phút quay lại một lần chạy thử của một **skill AI trong Claude**: nhân viên kinh doanh chỉ gõ một lệnh, skill tự tìm và kiểm tra danh sách doanh nghiệp tiềm năng, rồi xuất ra file Excel.

**Xem video:** [Demo_skill_tim_khach_hang.mp4](Demo_skill_tim_khach_hang.mp4)

Video không có tiếng, có phụ đề tiếng Việt giải thích từng bước. Các đoạn chờ được tua nhanh.

> **Ghi chú:** đây là skill do chính tôi xây dựng trong thời gian làm việc tại công ty cũ. Vì thuộc nội dung nội bộ của công ty nên tôi chỉ mô tả khái quát và không công bố chi tiết cách vận hành, mã nguồn hay dữ liệu.

## Tóm tắt

- Đầu vào: một lệnh và giải pháp cần bán.
- Skill tự kiểm tra môi trường, gợi ý hướng tìm để người dùng chọn, tìm và kiểm tra từng ứng viên, đối chiếu để bỏ khách trùng.
- Đầu ra: file Excel gồm danh sách đạt chuẩn, danh sách gần đạt và danh sách bị loại kèm lý do.

## Bài toán

Tìm danh sách khách hàng tiềm năng thủ công tốn nhiều giờ: tra Google, mở từng website, kiểm tra thông tin doanh nghiệp, rồi đối chiếu xem khách đã có người phụ trách chưa. Dễ sót, dễ trùng và khó kiểm tra lại.

## Cách tiếp cận

- Biến cả quy trình thành **một lệnh**, nhân viên chỉ cần chọn hướng tìm.
- Mỗi doanh nghiệp được kiểm tra theo cùng một bộ tiêu chí, kết quả có lý do rõ ràng để người dùng tự đối chiếu.
- Chỉ xuất danh sách khi đã đủ chuẩn, tránh gửi đi file thiếu hoặc chưa xác minh.

## Công cụ

Claude (skill), trình duyệt tự động, Google, Excel.
