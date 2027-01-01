# Checklist Phát hành / Đóng gói phiên bản (Release Checklist)

> Sử dụng trước khi gắn tag phát hành (`v1.0.0`, `v1.1.0`...) và nộp/bảo vệ bài tập lớn.

| STT | Tiêu chí kiểm tra phát hành | Đạt | Không đạt | Ghi chú |
| :---: | :--- | :---: | :---: | :--- |
| 1 | Toàn bộ các nhánh cần phát hành đã được merge vào `main` thông qua Pull Request; `working tree` sạch (`git status`). | [ ] | [ ] | |
| 2 | Đã kiểm tra không còn conflict marker hay file rác/tạm trong repository. | [ ] | [ ] | |
| 3 | Đã chạy kiểm tra hồi quy cho các chức năng đã sửa; kết quả `NSX_TestCase.xlsx` đã được cập nhật số liệu mới nhất. | [ ] | [ ] | |
| 4 | Mức độ lỗi còn mở (đặc biệt lỗi mức Cao) đã được đánh giá, giải trình rõ nếu chưa thể khắc phục trong phiên bản này. | [ ] | [ ] | |
| 5 | Số phiên bản tuân theo Semantic Versioning (`vMAJOR.MINOR.PATCH`) và đã cập nhật trong `CHANGELOG.md`. | [ ] | [ ] | |
| 6 | Tài liệu `README.md`, `docs/SQA_Plan_NhaSachNgoiSaoXanh.md` và `docs/BaoCao_BTL_SQA.md` đồng nhất số liệu và tên phiên bản. | [ ] | [ ] | |
| 7 | Đã gắn annotated tag (`git tag -a vX.Y.Z -m "..."`) và kiểm tra tag hiển thị đúng trên GitHub Releases. | [ ] | [ ] | |
| 8 | Đã sao lưu đầy đủ minh chứng ảnh chụp màn hình và kiểm tra link GitHub repo truy cập được công khai. | [ ] | [ ] | |
