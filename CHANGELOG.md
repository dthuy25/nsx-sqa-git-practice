# Lịch sử phiên bản (CHANGELOG)

Tài liệu này ghi nhận các thay đổi quan trọng của dự án **Nhà sách Ngôi Sao Xanh (`NSX`)** theo chuẩn **Keep a Changelog** và **Semantic Versioning (`vMAJOR.MINOR.PATCH`)**.

## [Unreleased]
- Dự kiến khắc phục các lỗi bảo mật mức Cao còn lại từ `NSX_TestCase.xlsx` (`BUG-04` XSS, `BUG-32`/`BUG-33` API `/staff`, `BUG-35` kiểm tra đơn hàng, `BUG-36` kiểm tra phiếu thu).
- Dự kiến tích hợp kiểm tra tự động bằng GitHub Actions (HTMLHint / kiểm tra cú pháp).

## [v1.1.0] - 2026-12-31 (Kịch bản thực hành GitHub Flow)
### Đã thêm
- Bộ tài liệu SQA Plan hoàn chỉnh (`docs/SQA_Plan_NhaSachNgoiSaoXanh.md`).
- Báo cáo Bài tập lớn SQA (`docs/BaoCao_BTL_SQA.md`).
- Bộ biểu mẫu (`templates/`) và checklist tự rà soát (`checklists/`).
- Mẫu GitHub Issue & Pull Request (`.github/`).

### Đã sửa (minh họa trong kịch bản nhánh ngắn & PR)
- `feature/ui-login-placeholder`: Bổ sung `placeholder` watermark gợi ý cho ô Email/SĐT và Mật khẩu tại màn hình Đăng nhập (liên quan `BUG-01`).
- `fix/login-empty-validation`: Bổ sung kiểm tra bỏ trống tài khoản trước khi xác thực đăng nhập (liên quan `BUG-06`).
- Mô phỏng và xử lý xung đột (merge conflict) trên vùng footer giao diện.

## [v1.0.0] - 2026-12-18 (Baseline ban đầu)
### Đã thêm
- Phiên bản nền (baseline) của sản phẩm web `Nhà sách Ngôi Sao Xanh.html` cùng thư mục tài nguyên `Nhà sách Ngôi Sao Xanh_files/`.
- Hồ sơ Đồ án 2 (`DoAn2_DoThiThuy.docx`, `PhuLuc_DoAn2_DoThiThuy.docx`).
- Bộ kịch bản kiểm thử và báo cáo lỗi `NSX_TestCase.xlsx` (547 test cases, 38 lỗi).

<<<<<<< HEAD
Phien ban hien tai: v1.1.0 - A
=======
Phien ban hien tai: v1.1.0 - B
>>>>>>> fix/update-footer-b
