# Biểu mẫu Ca kiểm thử (Test Case Template)

> Thiết kế tương thích với cấu trúc các sheet `UC01`–`UC06` và `API_POSTMAN` trong `NSX_TestCase.xlsx`.

| Trường thông tin | Mô tả / Giá trị mẫu |
| :--- | :--- |
| **Test Case ID** | (ví dụ: `DN-KH-06`, `API-15`) |
| **Mã yêu cầu liên kết (FR/IR)** | (ví dụ: `FR-KH-02`, `IR-05`) |
| **Nhóm kiểm thử** | Chức năng / Giao diện (GUI) / Giá trị biên (BVA) / Phân vùng tương đương (EP) / Bảo mật / API |
| **Tên ca kiểm thử** | Kiểm tra đăng nhập khi bỏ trống ô tài khoản và nhập mật khẩu mặc định `123456` |
| **Điều kiện tiên quyết (Pre-condition)** | Mở màn hình Đăng nhập của trang web *Nhà sách Ngôi Sao Xanh* |
| **Các bước thực hiện (Test Steps)** | 1. Để trống ô Email/SĐT<br>2. Nhập `123456` vào ô Mật khẩu<br>3. Nhấn nút Đăng nhập |
| **Dữ liệu kiểm thử (Test Data)** | Tài khoản: `""`, Mật khẩu: `123456` |
| **Kết quả mong đợi (Expected Result)** | Hệ thống từ chối đăng nhập và hiển thị thông báo yêu cầu nhập Email/SĐT |
| **Kết quả thực tế (Actual Result)** | Hệ thống cho phép đăng nhập trái phép |
| **Trạng thái (Result)** | `Pass` / `Fail` / `NT` / `N/A` |
| **Mã lỗi liên kết (Bug ID)** | `BUG-06` (nếu `Fail`) |
| **Người thực hiện / Ngày kiểm thử** | Đỗ Thị Thuý / `dd/mm/yyyy` |
