# Checklist rà soát Pull Request & Mã nguồn (PR Review Checklist)

> Sử dụng khi tự rà soát Pull Request trên GitHub trước khi merge vào nhánh `main`.

| STT | Tiêu chí rà soát | Đạt | Không đạt | Ghi chú |
| :---: | :--- | :---: | :---: | :--- |
| 1 | Tên nhánh đúng quy ước GitHub Flow (`feature/*`, `fix/*`, `docs/*`). | [ ] | [ ] | |
| 2 | Thông điệp commit tuân theo Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`). | [ ] | [ ] | |
| 3 | Thay đổi chỉ gói gọn trong phạm vi mục tiêu của PR, không sửa lan man sang phần không liên quan. | [ ] | [ ] | |
| 4 | Có mô tả PR rõ ràng và liên kết đúng mã lỗi/yêu cầu (`BUG-XX`, `FR-XX`). | [ ] | [ ] | |
| 5 | Không còn dấu conflict marker (`<<<<<<<`, `=======`, `>>>>>>>`) trong bất kỳ file nào. | [ ] | [ ] | |
| 6 | Không commit dữ liệu nhạy cảm, mật khẩu thật, khóa bí mật hoặc file tạm (`~$*`, `.DS_Store`, `Thumbs.db`). | [ ] | [ ] | |
| 7 | Mã HTML/CSS/JS sạch sẽ, thụt lề thống nhất, không phát sinh lỗi cú pháp trên DevTools Console. | [ ] | [ ] | |
| 8 | Đã mở `src/Nhà sách Ngôi Sao Xanh.html` kiểm tra lại giao diện/chức năng vừa thay đổi và không làm hỏng phần cũ. | [ ] | [ ] | |
| 9 | Đã cập nhật tài liệu liên quan (`README.md`, `CHANGELOG.md`, `NSX_TestCase.xlsx`) nếu thay đổi ảnh hưởng đến nghiệp vụ/kiểm thử. | [ ] | [ ] | |
| 10 | Đã tự rà soát lại toàn bộ diff tại tab **Files changed** trên GitHub sau ít nhất một khoảng nghỉ ngắn. | [ ] | [ ] | |
