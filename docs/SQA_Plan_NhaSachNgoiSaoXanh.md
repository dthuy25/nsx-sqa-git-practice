# TRƯỜNG ĐẠI HỌC CÔNG NGHỆ KỸ THUẬT HƯNG YÊN  
# KHOA CÔNG NGHỆ THÔNG TIN  

---

# KẾ HOẠCH ĐẢM BẢO CHẤT LƯỢNG PHẦN MỀM  
## (SOFTWARE QUALITY ASSURANCE PLAN – SQA PLAN)

**Học phần:** Đảm bảo chất lượng phần mềm  
**Dự án:** Nhà sách Ngôi Sao Xanh – Website bán sách & quản lý nhà sách (Mã dự án: `NSX`)  
**Hình thức thực hiện:** Bài tập lớn cá nhân (1 sinh viên tự thực hiện và kiêm nhiệm các vai trò)  
**Lớp:** 12524T.1  
**Sinh viên thực hiện:** Đỗ Thị Thuý – MSSV: `10124303`  
**Giảng viên hướng dẫn:** ThS. Đỗ Thị Đào  

*Hưng Yên, tháng 12 năm 2026*

---

## LỊCH SỬ THAY ĐỔI TÀI LIỆU

| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi | Người duyệt |
| :---: | :---: | :--- | :--- | :--- |
| 1.0 | 31/12/2026 | Đỗ Thị Thuý (10124303) | Tạo mới bản SQA Plan cho dự án Nhà sách Ngôi Sao Xanh (`NSX`) theo chuẩn `SQA_Plan_Mau.docx` (IEEE Std 730 & Galin), áp dụng mô hình cá nhân và liên kết trực tiếp dữ liệu từ `NSX_TestCase.xlsx`. | ThS. Đỗ Thị Đào |

## PHÊ DUYỆT TÀI LIỆU

| Vai trò | Họ tên | Chữ ký | Ngày |
| :--- | :--- | :---: | :---: |
| Sinh viên thực hiện (kiêm PM / Dev / Tester / SQA Lead / CM) | Đỗ Thị Thuý – `10124303` | *(Đã ký)* | 31/12/2026 |
| Giảng viên hướng dẫn | ThS. Đỗ Thị Đào | | |

---

## 1. GIỚI THIỆU

### 1.1. Mục đích
Tài liệu này quy định kế hoạch, chuẩn mực, độ đo, hoạt động rà soát, kiểm thử, quản lý lỗi và quản lý cấu hình bằng Git/GitHub cho dự án **“Nhà sách Ngôi Sao Xanh – Website bán sách & quản lý nhà sách” (mã dự án: `NSX`)**. Mục đích là giúp cá nhân sinh viên kiểm soát chất lượng xuyên suốt từ tài liệu đặc tả yêu cầu, mã nguồn giao diện đến kiểm thử và đóng gói bàn giao một cách có hệ thống, đo lường được và truy vết được.

Đối tượng đọc tài liệu gồm: sinh viên thực hiện (để tuân thủ trong quá trình phát triển/kiểm thử/quản lý cấu hình) và giảng viên hướng dẫn (để theo dõi, thẩm định và đánh giá mức độ đáp ứng yêu cầu học phần Đảm bảo chất lượng phần mềm).

### 1.2. Mục tiêu

#### 1.2.1. Mục tiêu tổng quát
Đảm bảo sản phẩm và hồ sơ chất lượng của dự án **Nhà sách Ngôi Sao Xanh (`NSX`)** được kiểm soát chặt chẽ, phát hiện sớm các lỗi chức năng, bảo mật và toàn vẹn dữ liệu; đồng thời thiết lập quy trình quản lý cấu hình nhất quán trên nền tảng Git/GitHub Flow phù hợp với quy mô **bài tập lớn cá nhân (1 người thực hiện)**, giúp dễ bảo trì và mở rộng.

#### 1.2.2. Mục tiêu cụ thể (SMART)

| Mã | Mục tiêu | Chỉ số đo | Ngưỡng mục tiêu | Cách đo / Nguồn dữ liệu | Thời điểm đo |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **QG01** | Yêu cầu rõ ràng, kiểm chứng và truy vết được | % yêu cầu chức năng (`FR-*`) có tiêu chí chấp nhận và test case tương ứng | **100%** | Rà soát `DoAn2_DoThiThuy.docx` bằng `srs_review_checklist.md` & RTM | Cuối pha rà soát SRS (M1) |
| **QG02** | Tuân thủ quy ước quản lý cấu hình GitHub Flow | % thay đổi đưa vào `main` thực hiện qua nhánh ngắn & Self-PR có tích checklist | **100%** | Lịch sử commit & Pull Request trên GitHub | Mỗi lần merge vào `main` |
| **QG03** | Độ phủ kiểm thử chức năng & API đủ rộng | *Test coverage* = (Pass + Fail) / Tổng số test case × 100% | **≥ 95%** | Sheet `TestReport` trong `NSX_TestCase.xlsx` | Sau mỗi đợt kiểm thử (M3) |
| **QG04** | Tỷ lệ ca kiểm thử đạt yêu cầu | *Test successful coverage* = Pass / (Pass + Fail) × 100% | **≥ 90%** *(hiện đạt 92,94%)* | Sheet `TestReport` trong `NSX_TestCase.xlsx` | Sau mỗi đợt kiểm thử (M3) |
| **QG05** | Kiểm soát và phân loại đầy đủ lỗi nghiêm trọng | % lỗi phát hiện được phân loại Severity/Priority, mô tả bước tái hiện & hướng xử lý; lỗi Cao còn mở trước bản phát hành chính thức = 0 | **100%** phân loại; **0** lỗi Cao mở *(mục tiêu v2.0)* | Sheet `BugList`, `BugReport_API` & GitHub Issues | Trước khi gắn tag phát hành (M4) |
| **QG06** | Tính toàn vẹn và khả năng phục hồi tài sản dự án | % tài liệu, mã nguồn, test case được lưu trong Git và có tag baseline | **100%** | Kiểm tra `git status`, `git tag`, GitHub repo | Trước bàn giao (M4) |

> *Ghi chú trung thực về dữ liệu hiện tại:* Tại baseline `v1.0.0` (ghi nhận ngày 18/12/2026 trong `NSX_TestCase.xlsx`), `QG03` đạt **98,35%**, `QG04` đạt **92,94%**, nhưng vẫn còn **38 lỗi ở trạng thái Mới** (trong đó có **15 lỗi mức Cao**). Các lỗi này được lập kế hoạch ưu tiên xử lý ở các vòng lặp tiếp theo, trước mắt minh họa quy trình sửa lỗi & kiểm chứng trên nhánh `fix/` và `feature/`.

### 1.3. Phạm vi
- **Trong phạm vi:**
  - Áp dụng cho toàn bộ 6 phân hệ chức năng (`UC01`–`UC06`), 139 ca kiểm thử API Postman (`API_POSTMAN`) và ma trận phân quyền (`Permission Matrix`) của dự án **Nhà sách Ngôi Sao Xanh (`NSX`)**.
  - Áp dụng cho các tài sản cấu hình được lưu trong kho Git: mã nguồn giao diện (`Nhà sách Ngôi Sao Xanh.html` và thư mục `Nhà sách Ngôi Sao Xanh_files/`), tài liệu đặc tả & báo cáo (`DoAn2_DoThiThuy.docx`, `PhuLuc_DoAn2_DoThiThuy.docx`, `SQA_Plan_NhaSachNgoiSaoXanh.md`), bộ test case (`NSX_TestCase.xlsx`), bộ biểu mẫu và checklist.
- **Ngoài phạm vi:**
  - Không bao gồm kiểm thử tải/hiệu năng quy mô lớn (trên 1.000 người dùng đồng thời).
  - Không bao gồm triển khai máy chủ backend production thực thụ hay tích hợp cổng thanh toán trực tuyến thật.
  - Không áp dụng cơ cấu nhiều nhân sự chéo vì đây là bài tập lớn cá nhân (1 người thực hiện).

### 1.4. Tổng quan dự án

| Hạng mục | Nội dung |
| :--- | :--- |
| Tên dự án | Nhà sách Ngôi Sao Xanh – Website bán sách & quản lý nhà sách (`NSX`) |
| Bối cảnh / Khách hàng | Dự án học phần Đồ án 2, kế thừa làm Case Study thực tế cho BTL môn Đảm bảo chất lượng phần mềm |
| Mô hình quy trình | Lặp tăng dần kết hợp **GitHub Flow** (nhánh ngắn, Self-PR liên tục) |
| Công nghệ & sản phẩm | HTML/CSS/JavaScript (giao diện web đóng gói trong `Nhà sách Ngôi Sao Xanh.html` & `_files/`), kiểm thử API qua Postman Runner (`http://localhost:3000`) |
| Quy mô tài liệu & kiểm thử | 19 Use Case, 6 nhóm `FR-*`, 547 Test Cases (`500 Pass`, `38 Fail`, `3 NT`, `6 N/A`), 38 lỗi (`15 Cao`, `13 TB`, `10 Thấp`) |
| Nhân sự | **1 sinh viên duy nhất** (Đỗ Thị Thuý – `10124303`) tự thực hiện và kiêm nhiệm các vai trò |
| Thời gian thực hiện | Tháng 11/2026 – Tháng 12/2026 (baseline kiểm thử `18/12/2026`; hoàn thiện SQA Plan & GitHub Flow `31/12/2026`) |

### 1.5. Tài liệu tham chiếu

| Mã | Tên tài liệu | Phiên bản | Nguồn / Vị trí lưu |
| :---: | :--- | :---: | :--- |
| **TL01** | Báo cáo Đồ án 2: *Triển khai kiểm thử và đảm bảo chất lượng phần mềm cho trang web quản lý nhà sách Ngôi Sao Xanh* | 1.0 | `BTL_SQA/Tài liệu của Đồ án 2/DoAn2_DoThiThuy.docx` |
| **TL02** | Phụ lục Đồ án 2 | 1.0 | `BTL_SQA/Tài liệu của Đồ án 2/PhuLuc_DoAn2_DoThiThuy.docx` |
| **TL03** | Bộ kịch bản kiểm thử và báo cáo lỗi dự án NSX | `18/12/2026` | `test/NSX_TestCase.xlsx` |
| **TL04** | Đề cương bài giảng *Đảm bảo chất lượng phần mềm* | Nội bộ | `BTL_SQA/Bai_giang_Dam_bao_chat_luong_phan_mem.pdf` |
| **TL05** | Tài liệu *Hướng dẫn sử dụng Git, GitHub* | 2023 | `BTL_SQA/HDSD GIT_GITHUB.docx` |
| **TL06** | Mẫu kế hoạch *SQA_Plan_Mau.docx* (tham chiếu IEEE Std 730-2014 & Galin 2004) | Mẫu học phần | `BTL_SQA/SQA_Plan_Mau.docx` |

### 1.6. Định nghĩa và từ viết tắt

| Thuật ngữ | Giải nghĩa |
| :--- | :--- |
| **BVA** | Boundary Value Analysis – Kỹ thuật phân tích giá trị biên |
| **CM** | Configuration Management – Quản lý cấu hình phần mềm |
| **CR** | Change Request – Yêu cầu thay đổi |
| **DRE** | Defect Removal Efficiency – Hiệu quả loại bỏ lỗi |
| **DVCS** | Distributed Version Control System – Hệ thống quản lý phiên bản phân tán (ví dụ: Git) |
| **EP** | Equivalence Partitioning – Kỹ thuật phân vùng tương đương |
| **FR / IR** | Functional Requirement (yêu cầu chức năng) / Integrity Rule (quy tắc toàn vẹn dữ liệu) |
| **NSX** | Mã dự án *Nhà sách Ngôi Sao Xanh* |
| **NT / N/A** | Not Tested (chưa kiểm thử) / Not Applicable (không áp dụng) |
| **PR** | Pull Request – Yêu cầu hợp nhất nhánh trên GitHub |
| **RACI** | Ma trận trách nhiệm: Responsible, Accountable, Consulted, Informed |
| **RTM** | Requirements Traceability Matrix – Ma trận truy vết yêu cầu – kiểm thử |
| **SQA** | Software Quality Assurance – Đảm bảo chất lượng phần mềm |
| **SRS** | Software Requirements Specification – Đặc tả yêu cầu phần mềm |
| **UAT** | User Acceptance Testing – Kiểm thử chấp nhận của người dùng |
| **XSS** | Cross-Site Scripting – Lỗ hổng chèn mã kịch bản độc hại |

---

## 2. QUẢN LÝ

### 2.1. Tổ chức dự án và hoạt động SQA (Mô hình cá nhân 1 người)
Do đây là **bài tập lớn cá nhân**, không có nhóm nhiều thành viên, toàn bộ 5 vai trò chuyên môn được đảm nhiệm bởi **1 sinh viên (Đỗ Thị Thuý – `10124303`)** dưới sự định hướng và thẩm định học thuật của **Giảng viên hướng dẫn (ThS. Đỗ Thị Đào)**.

Để hạn chế thiên kiến chủ quan khi *người tạo sản phẩm* đồng thời là *người kiểm tra* (nguyên tắc độc lập tương đối trong SQA), dự án áp dụng 3 cơ chế bù đắp:
1. **Tách pha thời gian:** Không tự review ngay khi vừa viết xong; thực hiện rà soát ở phiên làm việc khác.
2. **Rà soát bằng checklist cứng:** Dùng `srs_review_checklist.md`, `pr_review_checklist.md` và `release_checklist.md` làm thước đo khách quan thay vì cảm tính.
3. **Kiểm chứng độc lập bằng công cụ & GVHD:** Sử dụng Postman Runner, DevTools Console, Git diff và tiếp thu góp ý đánh giá từ giảng viên hướng dẫn.

```text
   ┌────────────────────────────────────────────────────────────┐
   │        Giảng viên hướng dẫn (ThS. Đỗ Thị Đào)              │
   │     Định hướng, phê duyệt SQA Plan & đánh giá kết quả      │
   └─────────────────────────────┬──────────────────────────────┘
                                 │ Báo cáo / nộp bài / phản biện
   ┌─────────────────────────────▼──────────────────────────────┐
   │           Sinh viên thực hiện (Đỗ Thị Thuý - 10124303)     │
   │  Kiêm nhiệm theo từng giai đoạn (có tách pha & checklist): │
   │  [PM / BA] → [Developer] → [Tester] → [SQA Lead] → [CM]    │
   └────────────────────────────────────────────────────────────┘
```

### 2.2. Vai trò và trách nhiệm (Ma trận RACI thích ứng cho cá nhân)
*Ghi chú: Vì 1 sinh viên kiêm nhiệm nhiều vai trò, các cột vai trò chuyên môn thể hiện "mũ chức năng" mà sinh viên đảm nhiệm ở từng thời điểm. Mỗi hoạt động luôn có đúng một trách nhiệm cuối cùng (`A`).*

| Hoạt động SQA | Vai trò PM/BA *(Đ.T. Thuý)* | Vai trò Developer *(Đ.T. Thuý)* | Vai trò Tester *(Đ.T. Thuý)* | Vai trò SQA Lead *(Đ.T. Thuý)* | Vai trò CM *(Đ.T. Thuý)* | GVHD *(ThS. Đ.T. Đào)* |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Lập & cập nhật SQA Plan | C | I | C | **R, A** | C | I / Góp ý |
| Tự rà soát SRS (`srs_review_checklist`) | C | I | C | **R, A** | I | I |
| Thiết kế & thực thi test (`NSX_TestCase.xlsx`) | I | C | **R, A** | C | I | I |
| Sửa mã nguồn trên nhánh `feature/*`, `fix/*` | I | **R, A** | C | I | C | I |
| Self-PR Review (`pr_review_checklist`) | I | C | C | **R, A** | C | I |
| Quản lý lỗi (`BugList`, GitHub Issues) | C | R | R | **A** | I | I |
| Quản lý nhánh, merge, tag Release (`vX.Y.Z`) | I | C | I | C | **R, A** | I |
| Audit hồ sơ & nghiệm thu cuối kỳ | C | I | C | **R** | C | **A** *(Đánh giá)* |

### 2.3. Nhiệm vụ SQA theo giai đoạn vòng đời

| Giai đoạn | Hoạt động SQA | Sản phẩm kiểm soát | Vai trò thực hiện (Đ.T. Thuý) | Đầu ra (Output) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Yêu cầu** | Rà soát SRS, kiểm tra mã `FR-*`, `IR-*`, phân quyền | `DoAn2_DoThiThuy.docx` (Chương 3) | BA / SQA Lead | Biên bản tự rà soát, bảng điểm phát hiện |
| **2. Lập kế hoạch** | Lập SQA Plan, chuẩn hóa biểu mẫu & checklist | `SQA_Plan_NhaSachNgoiSaoXanh.md`, `templates/`, `checklists/` | PM / SQA Lead | Bản SQA Plan v1.0 |
| **3. Thiết kế kiểm thử** | Thiết kế ma trận ca kiểm thử theo EP/BVA/GUI/API | `NSX_TestCase.xlsx` (`MaTC`, `UC01`–`UC06`, `API_POSTMAN`) | Tester | Bộ 547 Test Cases |
| **4. Thực thi kiểm thử & ghi lỗi** | Chạy test thủ công HTML & API Postman, ghi nhận lỗi | Bản build HTML, `http://localhost:3000` | Tester / SQA Lead | Sheet `TestReport`, `BugList`, `BugReport_API` |
| **5. Sửa lỗi & quản lý cấu hình** | Tạo nhánh ngắn `feature/*`, `fix/*`, `docs/*`, xử lý conflict, Self-PR | `src/Nhà sách Ngôi Sao Xanh.html`, tài liệu | Developer / CM | Commit chuẩn, PR đã merge, đồ thị nhánh Git |
| **6. Đóng gói & bàn giao** | Kiểm tra `release_checklist.md`, gắn tag `v1.0.0`/`v1.1.0`, đối chiếu mục tiêu | Toàn bộ repo `nsx-sqa-git-practice` | SQA Lead / CM | `CHANGELOG.md`, Tag Release, Báo cáo BTL |

### 2.4. Lịch và mốc kiểm soát chất lượng (Milestones)

| Mốc | Hoạt động chất lượng | Thời điểm | Phụ trách | Tiêu chí qua mốc (Exit Gate) |
| :---: | :--- | :---: | :--- | :--- |
| **M1** | Hoàn tất đặc tả & tự rà soát SRS dự án NSX | Tuần 1–2 (11/2026) | Đỗ Thị Thuý (BA/SQA) | 100% chức năng trong 6 phân hệ có mã `FR-*`, phân quyền và Use Case đầy đủ |
| **M2** | Thiết kế bộ Test Case & hoàn tất chạy kiểm thử API/UI | 18/11–18/12/2026 | Đỗ Thị Thuý (Tester) | Đạt *Test coverage* ≥ 95% (thực tế 98,35%), mọi lỗi `Fail` đều ghi vào `BugList` |
| **M3** | Lập SQA Plan, bộ biểu mẫu, checklist & baseline Git `v1.0.0` | 31/12/2026 | Đỗ Thị Thuý (SQA/CM) | Đủ 14 mục SQA Plan, đủ template/checklist, repo có tag `v1.0.0` |
| **M4** | Hoàn thành thực hành GitHub Flow (nhánh, PR, conflict, tag `v1.1.0`) & báo cáo | Trước ngày nộp/bảo vệ | Đỗ Thị Thuý (Dev/CM) | Toàn bộ ảnh minh chứng rõ nét, `git status` sạch, báo cáo hoàn chỉnh |

### 2.5. Nguồn lực
- **Nhân lực:** 1 sinh viên (Đỗ Thị Thuý – `10124303`). Tỷ trọng công sức dành cho hoạt động SQA (lập kế hoạch, rà soát, kiểm thử, quản lý cấu hình) chiếm khoảng **25–35%** tổng thời gian thực hiện bài tập lớn (cao hơn mức 10–20% của dự án phát triển mới thông thường vì trọng tâm học phần là SQA & SCM).
- **Công cụ & hạ tầng:** Máy tính cá nhân hệ điều hành Windows, Git CLI, GitHub (gói Free public repo), VS Code, Microsoft Word/Excel, Postman, trình duyệt Chrome/Edge.
- **Kinh phí:** 0 đồng (sử dụng toàn bộ công cụ miễn phí/học thuật).

---

## 3. TÀI LIỆU

### 3.1. Tài liệu dự án cần kiểm soát

| Mã | Tên tài liệu | Chủ sở hữu | Hình thức review | Mẫu / Chuẩn |
| :---: | :--- | :--- | :--- | :--- |
| **D01** | Báo cáo Đồ án 2 (`DoAn2_DoThiThuy.docx`) | Đỗ Thị Thuý | Self-review theo checklist | Mẫu báo cáo khoa CNTT, IEEE |
| **D02** | Phụ lục Đồ án 2 (`PhuLuc_DoAn2_DoThiThuy.docx`) | Đỗ Thị Thuý | Self-review | Mẫu phụ lục kèm Đồ án 2 |
| **D03** | Bộ kịch bản & báo cáo kiểm thử (`NSX_TestCase.xlsx`) | Đỗ Thị Thuý | Kiểm tra công thức & truy vết | Tương thích IEEE 829 / 29119-3 |
| **D04** | Báo cáo BTL SQA (`BaoCao_BTL_SQA.md`) | Đỗ Thị Thuý | Self-review & GVHD góp ý | `mẫu báo cáo của môn đề tài - IEEE&Backlog.pdf` |
| **D05** | Hướng dẫn kho mã (`README.md`, `CHANGELOG.md`) | Đỗ Thị Thuý | Kiểm tra trước release | Markdown / Keep a Changelog |

### 3.2. Tài liệu do hoạt động SQA tạo ra
- Kế hoạch đảm bảo chất lượng: `docs/SQA_Plan_NhaSachNgoiSaoXanh.md` (tài liệu này).
- Bộ biểu mẫu chuẩn: `templates/srs_template.md`, `templates/test_case_template.md`, `templates/bug_report_template.md`, `templates/review_minutes_template.md`.
- Bộ checklist: `checklists/srs_review_checklist.md`, `checklists/pr_review_checklist.md`, `checklists/release_checklist.md`.
- Mẫu GitHub: `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/PULL_REQUEST_TEMPLATE.md`.
- Báo cáo lỗi & kiểm thử: sheet `TestReport`, `BugList`, `BugReport_API` trong `test/NSX_TestCase.xlsx`.
- Hồ sơ ảnh chụp minh chứng thực hành Git/GitHub: `docs/images/`.

### 3.3. Tiêu chí review tài liệu
Mọi tài liệu kiểm soát được đánh giá dựa trên 6 tiêu chí chung: **đầy đủ**, **nhất quán** (tên dự án `NSX`, số liệu 547 TC / 38 lỗi khớp nhau giữa Word/Excel/Markdown), **rõ ràng không mơ hồ**, **kiểm chứng được**, **truy vết được** (`FR-*` ↔ `TC-*` ↔ `BUG-*`) và **đúng mẫu chuẩn**. Tiêu chí chi tiết đặt tại `checklists/`.

---

## 4. CHUẨN, QUY ƯỚC VÀ ĐỘ ĐO

### 4.1. Chuẩn áp dụng
- **IEEE Std 730-2014:** Tham chiếu cấu trúc và nội dung cốt lõi của kế hoạch SQA.
- **ISO/IEC 25010:** Tham chiếu các đặc tính chất lượng sản phẩm web (tính đúng đắn chức năng, tính bảo mật, tính khả dụng, độ tin cậy, khả năng bảo trì).
- **IEEE 829 / ISO/IEC/IEEE 29119-3 (vận dụng):** Tham chiếu cấu trúc test case, báo cáo lỗi và báo cáo tổng hợp kiểm thử.
- **Chuẩn trích dẫn IEEE:** Đánh số tài liệu tham khảo `[1]`, `[2]`,... theo thứ tự xuất hiện trong báo cáo.

### 4.2. Quy ước
- **Mã yêu cầu:** `FR-<NHÓM>-<STT>` (ví dụ: `FR-KH-02`, `FR-DM-01`, `FR-GD-01`, `FR-BC-01`, `FR-HT-01`, `FR-CH-01`) và quy tắc toàn vẹn `IR-<STT>`.
- **Mã Test Case:** Theo nhóm chức năng (`DK-*`, `DN-KH-*`, `GD-DN-*`, `QMK-*`, `API-*`).
- **Mã lỗi:** `BUG-01` đến `BUG-38`.
- **Tên nhánh Git (GitHub Flow):** `main`, `feature/<mo-ta-ngan>`, `fix/<mo-ta-ngan>`, `docs/<mo-ta-ngan>` (chữ thường, dùng dấu gạch ngang `-`).
- **Commit message (Conventional Commits):** `<type>(<scope>): <mo-ta>` với `<type>` gồm `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.
- **Đánh phiên bản (SemVer):** `vMAJOR.MINOR.PATCH` (ví dụ: `v1.0.0`, `v1.0.1`, `v1.1.0`).

### 4.3. Độ đo chất lượng (Metrics)

| Mã | Độ đo | Công thức | Ngưỡng mục tiêu | Giá trị thực tế (`v1.0.0`) | Nguồn dữ liệu | Tần suất |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **M01** | Độ phủ kiểm thử (*Test coverage*) | `(Pass + Fail) / Tổng TC × 100%` | ≥ 95% | **98,35%** *(538/547)* | `NSX_TestCase.xlsx` (`TestReport`) | Mỗi đợt test |
| **M02** | Tỷ lệ test đạt (*Successful coverage*) | `Pass / (Pass + Fail) × 100%` | ≥ 90% | **92,94%** *(500/538)* | `NSX_TestCase.xlsx` (`TestReport`) | Mỗi đợt test |
| **M03** | Số lượng lỗi mức Cao còn mở | Đếm các bug có Severity = `Cao` và Trạng thái ≠ `Đóng` | 0 *(bản phát hành chính thức)* | **15 lỗi** *(cần ưu tiên xử lý)* | `NSX_TestCase.xlsx` (`BugList`) | Trước release |
| **M04** | Tỷ lệ lỗi nghiêm trọng / tổng lỗi | `Lỗi Cao / Tổng lỗi × 100%` | ≤ 15% | **39,47%** *(15/38)* | `NSX_TestCase.xlsx` (`BugList`) | Mỗi đợt test |
| **M05** | Tỷ lệ tuân thủ PR & Commit convention | `Số PR hợp lệ / Tổng PR merged × 100%` | 100% | *Đo trong Chương 4* | Lịch sử GitHub PR & `git log` | Mỗi release |

### 4.4. Hành động khi vượt ngưỡng
- Nếu **M01 < 95%** hoặc **M02 < 90%**: tạm dừng gắn tag phát hành chính thức, bổ sung kiểm thử hoặc sửa lỗi ở nhánh `fix/*`, kiểm thử hồi quy lại phân hệ liên quan.
- Nếu **M03 > 0** hoặc **M04 > 15%**: bắt buộc lập danh sách ưu tiên (*triage*), thực hiện phân tích nguyên nhân gốc rễ (mục 7.4) đối với nhóm lỗi xác thực/bảo mật trước khi nâng phiên bản lên `v2.0.0`.
- Nếu **M05 < 100%**: rà soát lại quy trình trước khi tạo PR mới; không được *force push* trực tiếp đè lên `main`.

---

## 5. REVIEW VÀ AUDIT

### 5.1. Kế hoạch review

| Loại review | Đối tượng | Thời điểm | Người thực hiện | Tiêu chí hoàn thành |
| :--- | :--- | :--- | :--- | :--- |
| Self-review (Desk Check) | Tài liệu SRS (`DoAn2_DoThiThuy.docx`) | Cuối pha yêu cầu (M1) | Đỗ Thị Thuý (`srs_review_checklist.md`) | Không còn yêu cầu mơ hồ hoặc mâu thuẫn |
| Self-review PR | Mọi Pull Request trước khi merge vào `main` | Mỗi lần tạo PR | Đỗ Thị Thuý (`pr_review_checklist.md`) | Hoàn thành 10/10 mục checklist, không conflict |
| Release Audit | Toàn bộ repo, `CHANGELOG.md`, tài liệu & tag | Trước khi nộp bài (M4) | Đỗ Thị Thuý (`release_checklist.md`) | Hoàn thành 8/8 mục checklist phát hành |

### 5.2. Quy trình tự rà soát cá nhân
1. **Hoàn thành sản phẩm trên nhánh riêng** (commit rõ ràng).
2. **Tạo khoảng nghỉ tách pha** (để giảm thiên kiến chủ quan khi đọc lại công việc của chính mình).
3. **Mở tab `Files changed` / tài liệu và đối chiếu từng dòng checklist**.
4. **Ghi nhận phát hiện** vào biên bản (`templates/review_minutes_template.md`) hoặc mục bình luận PR.
5. **Khắc phục, commit bổ sung và xác nhận đóng** trước khi nhấn Merge.

### 5.3. Audit chất lượng định kỳ
Trước mỗi mốc phát hành (`v1.0.0`, `v1.1.0`), sinh viên tự thực hiện audit cấu hình dựa trên `git status`, `git log --graph --oneline --all`, kiểm tra file tạm lọt vào repo, đối chiếu số liệu trong `BaoCao_BTL_SQA.md` với `NSX_TestCase.xlsx`. Mọi điểm không phù hợp phải sửa xong trong vòng **24 giờ** trước khi chốt tag.

### 5.4. Xử lý kết quả review và audit
Các phát hiện mức Cao/Trung bình phải được ghi rõ mã (`BUG-XX` hoặc mục checklist chưa đạt), gán nhãn theo dõi, khắc phục và kiểm tra lại (follow-up) trên nhánh tương ứng. Review chỉ coi là hoàn tất khi toàn bộ phát hiện mức Cao đã được đóng hoặc ghi nhận rõ trong mục *Hạn chế / Known Issues*.

---

## 6. KIỂM THỬ

### 6.1. Chiến lược kiểm thử
Dự án áp dụng kết hợp **kiểm thử thủ công hộp đen** (trên giao diện `Nhà sách Ngôi Sao Xanh.html` bằng kỹ thuật EP, BVA, đoán lỗi, bảng quyết định), **kiểm thử ma trận phân quyền** (`Permission Matrix`) và **kiểm thử API tự động** bằng Postman Collection Runner (`139` test cases). Mọi ca kiểm thử đều được liên kết truy vết về mã yêu cầu (`FR-*`, `IR-*`) hoặc Use Case (`UC01`–`UC06`).

### 6.2. Các mức kiểm thử

| Mức / Loại kiểm thử | Mục tiêu | Người thực hiện | Kỹ thuật | Công cụ | Kết quả / Tiêu chí hoàn thành |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Kiểm thử chức năng giao diện (`UC01`–`UC06`) | Kiểm tra đúng luồng nghiệp vụ, biên dữ liệu, thông báo | Đỗ Thị Thuý | Hộp đen (EP, BVA, GUI) | Trình duyệt, `NSX_TestCase.xlsx` | 389 TC (350 Pass, 30 Fail, 3 NT, 6 N/A) |
| Kiểm thử API (`API_POSTMAN`) | Kiểm tra mã HTTP, dữ liệu trả về, validation, xác thực | Đỗ Thị Thuý | Hộp đen / tự động assertion | Postman Runner | 139 TC (133 Pass, 6 Fail) |
| Kiểm thử phân quyền (`Permission Matrix`) | Đảm bảo đúng quyền giữa Khách hàng, Nhân viên, Admin | Đỗ Thị Thuý | Ma trận quyền | Trình duyệt / Postman | 19 TC (17 Pass, 2 Fail) |
| Kiểm thử hồi quy (sau khi sửa trên nhánh `fix/*`, `feature/*`) | Đảm bảo thay đổi mới không làm hỏng chức năng cũ | Đỗ Thị Thuý | Chạy lại TC liên quan | Trình duyệt, DevTools | 100% TC của nhánh đạt trước khi merge |

### 6.3. Tiêu chí vào, ra, tạm dừng và tiếp tục
- **Tiêu chí vào (Entry):** File `Nhà sách Ngôi Sao Xanh.html` mở được không lỗi tải trang; máy chủ API thử nghiệm (`http://localhost:3000`) hoạt động (với bộ API); danh sách test case đã sẵn sàng.
- **Tiêu chí ra (Exit):** *Test coverage* ≥ 95%, *Test successful coverage* ≥ 90%, mọi lỗi `Fail` đều được ghi nhận đầy đủ vào `BugList` / `BugReport_API`, và với bản phát hành chính thức không còn lỗi `Cao` mở.
- **Tiêu chí tạm dừng (Suspension):** Lỗi nghiêm trọng làm trang trắng/không mở được hoặc máy chủ API ngừng phản hồi khiến > 30% test case không chạy được.
- **Tiêu chí tiếp tục (Resumption):** Đã khắc phục nguyên nhân chặn và xác nhận kiểm thử sơ bộ (smoke test) đạt.

### 6.4. Môi trường và dữ liệu kiểm thử
- **Phần cứng & HĐH:** Máy tính cá nhân Windows.
- **Trình duyệt / Công cụ:** Google Chrome / Microsoft Edge (DevTools Console), Postman Collection Runner (`http://localhost:3000`), Microsoft Excel.
- **Dữ liệu kiểm thử:** Sử dụng hoàn toàn dữ liệu giả lập (ví dụ tài khoản khách `KH001`, nhân viên `NV01`, sách thử nghiệm giá/tồn kho âm). **Không sử dụng dữ liệu cá nhân thật của người dùng.**

### 6.5. Kiểm thử chấp nhận
Giảng viên hướng dẫn (ThS. Đỗ Thị Đào) đóng vai trò nghiệm thu học phần thông qua báo cáo, bản SQA Plan, kho GitHub công khai, đồ thị nhánh, bộ minh chứng chụp màn hình và phần trình bày/phản biện.

---

## 7. BÁO CÁO LỖI VÀ HÀNH ĐỘNG KHẮC PHỤC

### 7.1. Phân loại mức độ nghiêm trọng và độ ưu tiên
Thống nhất với `NSX_TestCase.xlsx` (`BugList` & `BugReport_API`), sử dụng 3 mức phân loại:

| Mức độ | Mô tả | Ví dụ thực tế trong dự án NSX | Hạn xử lý khuyến nghị |
| :---: | :--- | :--- | :---: |
| **Cao** | Lỗ hổng bảo mật, vượt qua xác thực, sai lệch dữ liệu tài chính/đơn hàng/công nợ nghiêm trọng | `BUG-04` (XSS họ tên), `BUG-06` (đăng nhập khi bỏ trống tài khoản với mật khẩu `123456`), `BUG-32`/`BUG-33` (`GET /staff` không cần token & lộ `pw`), `BUG-35` (tạo đơn âm) | 24–48 giờ (ưu tiên số 1) |
| **Trung bình** | Sai sót logic xử lý dữ liệu hoặc ràng buộc nghiệp vụ nhưng có thể phòng tránh tạm thời | `BUG-02` (email trùng khác hoa/thường), `BUG-07` (đăng nhập email viết hoa bị từ chối), `BUG-09` (mất phiên khi F5), `BUG-34` (`POST /books` nhận giá/tồn kho âm) | 3–5 ngày |
| **Thấp** | Lỗi giao diện, hiển thị, thông báo chưa tối ưu, không làm sai dữ liệu lõi | `BUG-01` (thiếu watermark gợi ý ô đăng nhập), `BUG-03` (tên 1 ký tự), `BUG-08` (sai màu thông báo tài khoản khóa) | Khi bảo trì giao diện |

### 7.2. Vòng đời của lỗi
```text
Mới → Đang phân tích → Đang sửa (trên nhánh fix/*) → Đã sửa (mở PR) → Đang xác nhận (retest) → Đóng
                                                                      └── (Nếu chưa đạt) → Mở lại
```

### 7.3. Công cụ và nội dung phiếu báo lỗi
- **Công cụ:** Ghi nhận tập trung tại sheet `BugList` (38 lỗi) và `BugReport_API` (6 lỗi API) trong `test/NSX_TestCase.xlsx`; quản lý đồng bộ khi sửa lỗi bằng **GitHub Issues** theo mẫu `.github/ISSUE_TEMPLATE/bug_report.md`.
- **Trường bắt buộc:** Mã lỗi, Tiêu đề, Module/Phiên bản, Test Case ID, Các bước tái hiện, Kết quả mong đợi, Kết quả thực tế, Mức nghiêm trọng/Ưu tiên, Môi trường, Nhóm nguyên nhân, Trạng thái, Đề xuất khắc phục.

### 7.4. Phân tích nguyên nhân gốc rễ (5 Whys) & hành động phòng ngừa
Áp dụng cho nhóm lỗi mức Cao tiêu biểu (`BUG-32`, `BUG-33` – `GET /staff` lộ danh sách & mật khẩu `pw` khi không có token):
1. *Vì sao bất kỳ ai cũng xem được mật khẩu nhân viên?* → Vì API trả thẳng trường `pw` mà không kiểm tra token.
2. *Vì sao API không kiểm tra token và không ẩn trường nhạy cảm?* → Vì backend mẫu chưa cài middleware xác thực/phân quyền và DTO lọc trường.
3. *Vì sao mật khẩu lại lưu dạng văn bản thuần?* → Vì dữ liệu mẫu chưa áp dụng hàm băm (bcrypt/Argon2).
4. *Vì sao không phát hiện sớm trước khi kiểm thử API?* → Vì chưa có checklist rà soát bảo mật API khi thiết kế.
5. *Hành động phòng ngừa:* Bổ sung kiểm tra phân quyền server-side, băm mật khẩu, lọc trường `pw` khỏi response, và đưa tiêu chí “không lộ dữ liệu nhạy cảm / có kiểm tra xác thực” vào `pr_review_checklist.md`.

---

## 8. CÔNG CỤ, KỸ THUẬT VÀ PHƯƠNG PHÁP

| Mục đích | Công cụ | Phiên bản / Ghi chú | Phụ trách |
| :--- | :--- | :--- | :--- |
| Quản lý cấu hình & mã nguồn | Git / GitHub | Git CLI & GitHub Web (public repo) | Đỗ Thị Thuý |
| Soạn thảo mã & giải quyết conflict | Visual Studio Code | Trình soạn thảo chính, hỗ trợ diff/merge | Đỗ Thị Thuý |
| Quản lý ca kiểm thử & thống kê lỗi | Microsoft Excel | File `NSX_TestCase.xlsx` (14 sheets) | Đỗ Thị Thuý |
| Kiểm thử API | Postman Collection Runner | Môi trường `http://localhost:3000` (139 TC) | Đỗ Thị Thuý |
| Kiểm thử giao diện | Chrome / Edge + DevTools | Mở trực tiếp `Nhà sách Ngôi Sao Xanh.html` | Đỗ Thị Thuý |
| Soạn thảo báo cáo & tài liệu SQA | Markdown / Microsoft Word | `BaoCao_BTL_SQA.md`, `SQA_Plan_*.md` | Đỗ Thị Thuý |

---

## 9. QUẢN LÝ CẤU HÌNH VÀ KIỂM SOÁT MÃ NGUỒN

### 9.1. Định danh cấu hình (SCI) và baseline
Các hạng mục cấu hình được quản lý phiên bản trong repository gồm: `src/` (HTML & tài nguyên), `test/` (`NSX_TestCase.xlsx`), `docs/` (báo cáo, SQA Plan, ảnh minh chứng), `templates/`, `checklists/`, `.github/`, `.gitignore`, `README.md`, `CHANGELOG.md`.

- **Baseline `v1.0.0`:** Trạng thái nền ổn định ban đầu gồm đầy đủ sản phẩm Đồ án 2 và kết quả kiểm thử ngày `18/12/2026`.
- **Baseline `v1.1.0`:** Trạng thái sau khi hoàn tất SQA Plan, bộ biểu mẫu/checklist và thực hành các nhánh `docs/*`, `feature/*`, `fix/*`, xử lý conflict trên GitHub Flow.

### 9.2. Quy ước nhánh và phiên bản (GitHub Flow)
- `main`: nhánh bảo vệ logic, chỉ nhận thay đổi qua Pull Request đã tự review đạt checklist.
- `feature/*`: nhánh ngắn cho tính năng/cải tiến giao diện mới.
- `fix/*`: nhánh ngắn cho sửa lỗi từ `BugList`.
- `docs/*`: nhánh ngắn cho tài liệu, SQA Plan, biểu mẫu, checklist.
- Gắn nhãn phát hành bằng annotated tag theo **Semantic Versioning** (`git tag -a v1.0.0 -m "..."`).

### 9.3. Kiểm soát thay đổi (Change Control)
Mọi thay đổi đối với mã nguồn hoặc tài liệu baseline đều tuân theo luồng: **Ghi nhận yêu cầu/lỗi (CR/Bug ID) → Tạo nhánh ngắn từ `main` → Thực hiện sửa đổi & commit chuẩn → Tự kiểm thử lại → Tạo PR & tích `pr_review_checklist.md` → Merge vào `main` → Cập nhật `CHANGELOG.md`**.

### 9.4. Sao lưu và kiểm soát phương tiện lưu trữ
- Bản chính lưu cục bộ trên máy tính cá nhân (`BTL_SQA_Output/`) kết hợp đồng bộ Git remote trên GitHub.
- Không sửa trực tiếp hay ghi đè lên thư mục dữ liệu gốc `BTL_SQA/`.
- Sử dụng `.gitignore` để loại bỏ file tạm Office (`~$*`), file hệ thống (`.DS_Store`, `Thumbs.db`) và file chứa thông tin nhạy cảm (`.env`).

---

## 10. KIỂM SOÁT NHÀ CUNG CẤP VÀ THÀNH PHẦN BÊN NGOÀI
Dự án không thuê ngoài phần mềm hay mua dịch vụ thương mại. Tuy nhiên, giao diện `Nhà sách Ngôi Sao Xanh.html` sử dụng một số tài nguyên tĩnh đi kèm trong thư mục `Nhà sách Ngôi Sao Xanh_files/` (file `.svg`, `m=el_main_css`, `saved_resource*.html`) và công cụ bên thứ ba (Git, GitHub, Postman, VS Code). Biện pháp kiểm soát: chỉ tải công cụ từ trang chủ chính thức, cố định phiên bản tài nguyên đi kèm trong repo và không nhúng script lạ từ nguồn không tin cậy.

---

## 11. HỒ SƠ CHẤT LƯỢNG

| Hồ sơ | Nơi lưu | Người giữ | Thời hạn lưu |
| :--- | :--- | :--- | :--- |
| Kế hoạch SQA Plan | `docs/SQA_Plan_NhaSachNgoiSaoXanh.md` | Đỗ Thị Thuý | Hết học phần & lưu trữ đồ án |
| Bộ Test Case & Báo cáo lỗi | `test/NSX_TestCase.xlsx` | Đỗ Thị Thuý | Hết học phần & lưu trữ đồ án |
| Bộ biểu mẫu & checklist đã điền | `templates/`, `checklists/` | Đỗ Thị Thuý | Hết học phần |
| Lịch sử commit, PR, Tag, Release | GitHub repository (`main` & Releases) | Đỗ Thị Thuý | Lâu dài trên GitHub |
| Ảnh chụp minh chứng thực hành | `docs/images/` | Đỗ Thị Thuý | Hết học phần |

---

## 12. ĐÀO TẠO (TỰ BỒI DƯỠNG KỸ NĂNG CÁ NHÂN)

| Nội dung tự học / củng cố | Đối tượng | Thời điểm | Hình thức |
| :--- | :--- | :--- | :--- |
| Chuẩn cấu trúc SQA Plan (IEEE 730 & Galin) | Đỗ Thị Thuý | Trước M1 | Nghiên cứu `Bai_giang_...pdf` & `SQA_Plan_Mau.docx` |
| Thành thạo Git CLI, GitHub Flow, xử lý conflict | Đỗ Thị Thuý | Trước M3 | Thực hành theo `HDSD GIT_GITHUB.docx` |
| Kỹ thuật kiểm thử API với Postman | Đỗ Thị Thuý | Trong Đồ án 2 | Tự thực hành & kiểm chứng trên `localhost:3000` |

---

## 13. QUẢN LÝ RỦI RO

| Mã | Rủi ro | Khả năng (1–5) | Tác động (1–5) | Mức (K×T) | Biện pháp giảm thiểu | Phụ trách |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **R01** | Thiếu tính khách quan khi 1 người vừa phát triển vừa kiểm tra | 4 | 4 | **16** | Tách pha thời gian, bắt buộc dùng checklist cứng và tham chiếu phản hồi từ GVHD | Đỗ Thị Thuý |
| **R02** | Còn nhiều lỗi mức Cao (15 lỗi) chưa sửa hết kịp thời hạn BTL | 4 | 4 | **16** | Ưu tiên phân loại và giải trình trung thực trong báo cáo; minh họa sửa các lỗi đại diện trên nhánh `fix/*` & `feature/*`, lập lộ trình bản `v2.0` | Đỗ Thị Thuý |
| **R03** | Trễ tiến độ hoặc xung đột mã khi thao tác nhiều nhánh Git | 3 | 3 | **9** | Luôn chạy `git status` & `git pull` trước khi rẽ nhánh; giữ nhánh ngắn, commit nhỏ thường xuyên | Đỗ Thị Thuý |
| **R04** | Mất dữ liệu hoặc commit nhầm file rác/nhạy cảm lên GitHub public | 2 | 4 | **8** | Cấu hình `.gitignore` ngay từ đầu, sao lưu song song local & remote, rà soát `Files changed` trước merge | Đỗ Thị Thuý |
| **R05** | Số liệu báo cáo không khớp với file Excel kiểm thử | 2 | 3 | **6** | Đối chiếu trực tiếp sheet `TestReport` (547 TC / 500 Pass / 38 Fail / 98,35% / 92,94%) tại bước `release_checklist.md` | Đỗ Thị Thuý |

---

## 14. QUY TRÌNH THAY ĐỔI SQA PLAN
SQA Plan được cập nhật khi có một trong các sự kiện: thay đổi phạm vi dự án, điều chỉnh lịch/mốc kiểm soát, cập nhật độ đo/ngưỡng chất lượng, hoặc theo góp ý của giảng viên hướng dẫn. Quy trình thực hiện: tạo nhánh `docs/update-sqa-plan` → chỉnh sửa nội dung và tăng số phiên bản (`1.0` → `1.1` hoặc `2.0`) → ghi đầy đủ vào bảng **Lịch sử thay đổi tài liệu** ở đầu file → tự rà soát → merge qua PR vào `main`.

---

## PHỤ LỤC CỦA SQA PLAN

### Phụ lục A. Mẫu biên bản tự rà soát
Xem và sử dụng file chuẩn tại: [`templates/review_minutes_template.md`](../templates/review_minutes_template.md).

### Phụ lục B. Bộ checklist review (SRS, PR/Code, Release)
- Checklist rà soát SRS: [`checklists/srs_review_checklist.md`](../checklists/srs_review_checklist.md)
- Checklist rà soát Pull Request / Mã nguồn: [`checklists/pr_review_checklist.md`](../checklists/pr_review_checklist.md)
- Checklist phát hành: [`checklists/release_checklist.md`](../checklists/release_checklist.md)

### Phụ lục C. Mẫu phiếu báo lỗi (minh họa thực tế với `BUG-32` từ `NSX_TestCase.xlsx`)

| Trường | Nội dung |
| :--- | :--- |
| **Mã lỗi** | `BUG-32` |
| **Tiêu đề** | `GET /staff` truy cập được khi không có token |
| **Module / Phiên bản** | API Quản trị nhân viên / `v1.0.0` (Test case `API-15`, nhóm request 1.4) |
| **Các bước tái hiện** | Gửi request `GET http://localhost:3000/staff` không kèm token xác thực và không có body |
| **Kết quả mong đợi** | `401 Unauthorized` hoặc `403 Forbidden` |
| **Kết quả thực tế** | `200 OK`, trả về toàn bộ danh sách nhân viên (32 ms, 852 B) |
| **Mức nghiêm trọng / Ưu tiên** | **Cao / Cao** |
| **Môi trường** | Postman Collection Runner, môi trường “Nhà sách Ngôi Sao Xanh”, `http://localhost:3000`, ngày `18/11/2026` |
| **Người báo / Ngày** | Đỗ Thị Thuý / `18/11/2026` |
| **Người xử lý / Trạng thái** | Đỗ Thị Thuý / `Mới` (đề xuất yêu cầu token xác thực ở phía máy chủ) |

### Phụ lục D. Ma trận truy vết yêu cầu – kiểm thử (RTM trích xuất đại diện)

| Mã phân hệ / Yêu cầu | Nội dung yêu cầu / Chức năng | Sheet / Mã Test Case | Kết quả hiện tại (`NSX_TestCase.xlsx`) |
| :--- | :--- | :--- | :--- |
| `UC01` (`FR-KH-01`..`07`, `FR-HT-01`) | Đăng ký, đăng nhập, quên/đổi mật khẩu, tài khoản | `UC01` (79 TC) | 64 Pass · 13 Fail · 0 NT · 2 N/A |
| `UC02` (`FR-KH-08`..`16`) | Trang chủ, tìm kiếm và xem chi tiết sách | `UC02` (60 TC) | 53 Pass · 4 Fail · 1 NT · 2 N/A |
| `UC03` (`FR-KH-17`..`27`) | Giỏ hàng, khuyến mãi, đặt hàng, theo dõi đơn | `UC03` (58 TC) | 52 Pass · 5 Fail · 0 NT · 1 N/A |
| `UC04` (`FR-DM-01`..`08`) | Quản lý sách, thể loại, tác giả, NXB, NCC | `UC04` (61 TC) | 59 Pass · 2 Fail · 0 NT · 0 N/A |
| `UC05` (`FR-GD-01`..`14`, `FR-DM-09`) | Bán hàng tại quầy, nhập hàng, xử lý đơn online, công nợ | `UC05` (81 TC) | 76 Pass · 3 Fail · 1 NT · 1 N/A |
| `UC06` (`FR-BC-01`..`06`, `FR-HT-02`..`12`) | Thống kê – báo cáo, quản lý người dùng & phân quyền | `UC06` (50 TC) | 46 Pass · 3 Fail · 1 NT · 0 N/A |
| `API` (`IR-01`, `IR-05`, `IR-06`…) | Kiểm thử API tự động bằng Postman | `API_POSTMAN` (139 TC) | 133 Pass · 6 Fail · 0 NT · 0 N/A |
| `RBAC` | Ma trận phân quyền Khách hàng / Nhân viên / Admin | `Permission Matrix` (19 TC) | 17 Pass · 2 Fail · 0 NT · 0 N/A |
| **Tổng cộng** | | **547 TC** | **500 Pass · 38 Fail · 3 NT · 6 N/A** *(Coverage 98,35% · Pass rate 92,94%)* |
