## 1. Sự khác biệt cơ bản

| Đặc điểm | Web truyền thống (Session-based) | REST API (Stateless/Token-based) |
|----------|----------------------------------|-----------------------------------|
| **Xác thực** | Session cookie tự động gửi kèm mọi request | Token (JWT, OAuth2) gửi trong Header (Authorization) |
| **Trạng thái** | Có trạng thái (server lưu session) | Không trạng thái (server không lưu context client) |
| **CSRF nguy cơ** | Rất cao do cookie tự động đính kèm | Thấp vì token không tự động gửi, cần chủ động thêm vào header |
| **Cơ chế bảo vệ CSRF** | Bắt buộc phải có (synchronizer token pattern) | Có thể vô hiệu hóa an toàn nếu client không dùng cookie auth |
| **Form login mặc định** | Phù hợp | Không phù hợp (gây chuyển hướng, lỗi 403) |

## 2. Giải thích: Vì sao vô hiệu hóa CSRF mù quáng lại nguy hiểm?

Trong ứng dụng web truyền thống (ví dụ: ngân hàng trực tuyến, admin dashboard):

- Người dùng đăng nhập → server tạo session → lưu session ID trong cookie (HttpOnly, tự động gửi kèm mọi request)
- Kẻ tấn công có thể tạo trang web độc hại chứa form ẩn hoặc JavaScript gửi request tới server đích
- Vì cookie session tự động đính kèm, server không phân biệt được request hợp lệ hay tấn công CSRF

**Nếu vô hiệu hóa CSRF trong trường hợp này:**
- Kẻ tấn công có thể thực hiện chuyển tiền, đổi mật khẩu, xóa dữ liệu mà nạn nhân không hề hay biết
- Không cần đánh cắp session, chỉ cần lừa nạn nhân click vào link độc hại khi đã đăng nhập
