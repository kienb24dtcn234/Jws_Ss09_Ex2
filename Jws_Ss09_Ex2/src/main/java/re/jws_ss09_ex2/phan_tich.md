# Phân tích: Phân loại Log Levels cho 3 trường hợp

- **Áp dụng mã thành công (VIP):** Dùng **INFO** — đây là thông tin nghiệp vụ bình thường, chứng minh luồng ứng dụng hoạt động đúng.
- **Mã giảm giá hết hạn (EXPIRED):** Dùng **WARN** — lỗi do người dùng nhập sai, hệ thống vẫn tự xử lý được, không cần báo động khẩn cấp.
- **Mất kết nối DB:** Dùng **ERROR** — lỗi nghiêm trọng, hệ thống thất bại khi thực hiện chức năng, cần kích hoạt báo động để sửa gấp.
