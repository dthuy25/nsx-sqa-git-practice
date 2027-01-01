# Dự án: Nhà sách Ngôi Sao Xanh — Thực hành SQA & Quản lý cấu hình bằng Git

> **Bài tập lớn môn:** Đảm bảo chất lượng phần mềm (SQA)  
> **Đề tài 2:** Phân tích các yếu tố cấu thành kế hoạch phát triển phần mềm. Thực hành quản lý cấu hình bằng Git  
> **Sinh viên thực hiện (Cá nhân):** Đỗ Thị Thuý – MSSV: `10124303` – Lớp: `12524T.1`  
> **Giảng viên hướng dẫn:** ThS. Đỗ Thị Đào  
> **Ngành:** Kỹ thuật phần mềm – Chuyên ngành: Kiểm thử và Đảm bảo chất lượng phần mềm  

---

## 1. Giới thiệu

Kho lưu trữ (repository) này được xây dựng nhằm áp dụng **kế hoạch phát triển phần mềm**, **Kế hoạch Đảm bảo chất lượng phần mềm (SQA Plan)** và quy trình quản lý cấu hình **GitHub Flow** lên sản phẩm thực tế của Đồ án 2: **Website bán sách & quản lý nhà sách Ngôi Sao Xanh (mã dự án: `NSX`)**.

Toàn bộ hoạt động trong dự án được thực hiện theo **mô hình cá nhân (1 người thực hiện)**, trong đó sinh viên kiêm nhiệm các vai trò (Phân tích/PM, Developer, Tester, SQA Lead, Configuration Manager) theo từng giai đoạn, kết hợp **Self-PR** và **checklist tự rà soát** để đảm bảo tính khách quan.

## 2. Cấu trúc thư mục

```text
BTL_SQA_Output/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md              # Mẫu báo cáo lỗi trên GitHub Issues
│   └── PULL_REQUEST_TEMPLATE.md       # Mẫu Pull Request kèm checklist tự review
├── checklists/
│   ├── srs_review_checklist.md        # Checklist rà soát SRS
│   ├── pr_review_checklist.md         # Checklist rà soát mã nguồn / Pull Request
│   └── release_checklist.md           # Checklist trước khi gắn tag / phát hành
├── templates/
│   ├── srs_template.md                # Biểu mẫu đặc tả yêu cầu
│   ├── test_case_template.md          # Biểu mẫu ca kiểm thử
│   ├── bug_report_template.md         # Biểu mẫu báo cáo lỗi
│   └── review_minutes_template.md     # Biểu mẫu biên bản tự rà soát
├── docs/
│   ├── BaoCao_BTL_SQA.md              # Báo cáo chính môn SQA
│   ├── SQA_Plan_NhaSachNgoiSaoXanh.md # Bản SQA Plan hoàn chỉnh cho dự án NSX
│   └── images/                        # Thư mục lưu ảnh minh chứng
├── src/                               # Sao chép Nhà sách Ngôi Sao Xanh.html & _files/ vào đây khi đưa lên Git
├── test/                              # Sao chép NSX_TestCase.xlsx vào đây khi đưa lên Git
├── .gitignore
├── CHANGELOG.md
└── README.md
```

## 3. Tóm tắt kết quả kiểm thử hiện tại (`NSX_TestCase.xlsx`)

| Hạng mục | Số lượng |
| :--- | :---: |
| Tổng số ca kiểm thử (Test Case) | **547** |
| Số ca đạt (**Pass**) | **500** |
| Số ca không đạt (**Fail**) | **38** |
| Chưa thực hiện (**NT**) | **3** |
| Không áp dụng (**N/A**) | **6** |
| Độ phủ kiểm thử (*Test coverage*) | **98,35%** |
| Tỷ lệ thành công (*Test successful coverage*) | **92,94%** |
| Tổng số lỗi phát hiện | **38** (15 Cao · 13 Trung bình · 10 Thấp) |

## 4. Quy trình làm việc GitHub Flow (áp dụng cho cá nhân)

- **`main`**: Nhánh chính luôn giữ trạng thái ổn định, đã qua tự kiểm tra và có thể bàn giao.
- **`feature/<ten-tinh-nang>`**: Nhánh ngắn để phát triển tính năng/cải tiến giao diện mới (ví dụ: `feature/ui-login-placeholder`).
- **`fix/<ten-loi>`**: Nhánh ngắn để sửa lỗi đã ghi nhận từ `BugList` (ví dụ: `fix/login-empty-validation`).
- **`docs/<ten-tai-lieu>`**: Nhánh ngắn để thêm hoặc cập nhật tài liệu, SQA Plan, checklist, biểu mẫu (ví dụ: `docs/add-sqa-plan`).

**Quy ước Commit Message (Conventional Commits):**

```text
<loại>(<phạm-vi>): <mô tả ngắn gọn bằng tiếng Việt không dấu hoặc tiếng Anh>
```

Ví dụ: `feat(auth): bo sung placeholder cho form dang nhap (BUG-01)`, `fix(auth): chan dang nhap khi bo trong tai khoan (BUG-06)`, `docs(sqa): them ke hoach SQA Plan cho du an NSX`.

## 5. Tài liệu chính

- Báo cáo đầy đủ: [docs/BaoCao_BTL_SQA.md](docs/BaoCao_BTL_SQA.md)
- Kế hoạch SQA Plan: [docs/SQA_Plan_NhaSachNgoiSaoXanh.md](docs/SQA_Plan_NhaSachNgoiSaoXanh.md)
- Lịch sử phiên bản: [CHANGELOG.md](CHANGELOG.md)

## 6. Lien ket kho luu tru
- GitHub Repository: https://github.com/dthuy25/nsx-sqa-git-practice
