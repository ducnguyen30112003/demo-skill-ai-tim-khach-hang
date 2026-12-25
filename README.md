# Demo skill AI hỗ trợ tìm khách hàng (video 1 phút)

Video quay lại một lần chạy thử của một **skill AI trong Claude**, giúp nhân viên kinh doanh tìm danh sách doanh nghiệp tiềm năng chỉ bằng một lệnh. Video không có tiếng, có phụ đề tiếng Việt giải thích từng bước.

**Xem video:** [Demo_skill_tim_khach_hang.mp4](Demo_skill_tim_khach_hang.mp4)

## Skill làm gì

Nhân viên chỉ gõ một lệnh và nêu giải pháp cần bán (ví dụ: bảo hành điện tử). Skill tự chạy các bước:

| Bước | Việc skill làm |
|---|---|
| Cổng 0 | Tự kiểm tra môi trường: trình duyệt, Google, hệ thống khách hàng, kho tri thức |
| Gợi ý từ khóa | Đọc kho tri thức của công ty, gợi ý các từ khóa sản phẩm phù hợp để nhân viên chọn 1 từ khóa bắt đầu |
| Bước 1 | Mở rộng thành khoảng 25 từ khóa con, tìm khoảng 60 ứng viên trên Google, sàn thương mại điện tử, danh bạ |
| Bước 2 | Kiểm tra từng ứng viên: website, bao bì, mã số thuế, số điện thoại, chính sách bảo hành |
| Bước 3 | Chạy liên tục (khoảng 40 phút), đối chiếu hệ thống để loại khách đã có người phụ trách, chỉ xuất file khi đủ 20 doanh nghiệp đạt chuẩn |
| Kết quả | File Excel gồm các sheet: Kết quả, Gần đạt, Bị loại (kèm lý do), Từ khóa, Giải pháp – sản phẩm |

## Điểm đáng chú ý

- **Chỉ xuất kết quả khi đạt chuẩn:** các cổng kiểm tra bắt buộc ngăn skill trả danh sách thiếu hoặc chưa xác minh.
- **Có lý do cho mỗi loại:** doanh nghiệp bị loại đều ghi rõ lý do, người dùng tự kiểm tra lại được.
- **Giảm trùng việc:** tự đối chiếu để bỏ khách đã có người phụ trách.
- **Thời gian chờ được tua nhanh trong video:** lần chạy thật mất khoảng 40 phút.

## Lưu ý

Video chỉ thể hiện cách skill vận hành. Danh sách doanh nghiệp trong video lấy từ thông tin công khai trên mạng.
