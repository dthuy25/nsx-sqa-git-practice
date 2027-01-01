# BỘ GIÁO DỤC VÀ ĐÀO TẠO
# TRƯỜNG ĐẠI HỌC CÔNG NGHỆ KỸ THUẬT HƯNG YÊN
# KHOA CÔNG NGHỆ THÔNG TIN

---

# BÀI TẬP LỚN
## MÔN: ĐẢM BẢO CHẤT LƯỢNG PHẦN MỀM

### ĐỀ TÀI 2:
## PHÂN TÍCH CÁC YẾU TỐ CẤU THÀNH KẾ HOẠCH PHÁT TRIỂN PHẦN MỀM. THỰC HÀNH QUẢN LÝ CẤU HÌNH BẰNG GIT

| Thông tin | Chi tiết |
| :--- | :--- |
| **NGÀNH** | KỸ THUẬT PHẦN MỀM |
| **CHUYÊN NGÀNH** | KIỂM THỬ VÀ ĐẢM BẢO CHẤT LƯỢNG PHẦN MỀM |
| **SINH VIÊN** | ĐỖ THỊ THUÝ – `10124303` |
| **MÃ LỚP** | `12524T.1` |
| **GIẢNG VIÊN HƯỚNG DẪN** | ThS. ĐỖ THỊ ĐÀO |

*Hưng Yên, 2026*

---

## NHẬN XÉT CỦA GIẢNG VIÊN HƯỚNG DẪN

.......................................................................................................................................  
.......................................................................................................................................  
.......................................................................................................................................  
.......................................................................................................................................  
.......................................................................................................................................  
.......................................................................................................................................  
.......................................................................................................................................  
.......................................................................................................................................  

**GIẢNG VIÊN HƯỚNG DẪN**  
*(Ký và ghi rõ họ tên)*  

---

## LỜI CAM ĐOAN

Em xin cam đoan bài tập lớn môn Đảm bảo chất lượng phần mềm với đề tài **“Phân tích các yếu tố cấu thành kế hoạch phát triển phần mềm. Thực hành quản lý cấu hình bằng Git”** là kết quả nghiên cứu, tổng hợp và thực hành cá nhân do bản thân em thực hiện dưới sự hướng dẫn của cô **ThS. Đỗ Thị Đào**.

Các nội dung lý thuyết, chuẩn mực và dữ liệu kế thừa từ Đồ án 2 (*Nhà sách Ngôi Sao Xanh*) đều được trích dẫn, đối chiếu rõ ràng trong phần Tài liệu tham khảo theo chuẩn IEEE. Toàn bộ kết quả phân tích, bản kế hoạch SQA Plan, bộ biểu mẫu, checklist và quy trình thực hành quản lý cấu hình bằng Git đều phản ánh trung thực phạm vi một sinh viên tự thực hiện. Nếu vi phạm lời cam đoan này, em xin chịu hoàn toàn trách nhiệm trước Khoa và Nhà trường.

*Hưng Yên, ngày 31 tháng 12 năm 2026*  
**Sinh viên thực hiện**  
Đỗ Thị Thuý

---

## LỜI CẢM ƠN

Để hoàn thành bài tập lớn này, lời đầu tiên em xin gửi lời cảm ơn chân thành tới Bộ môn Đảm bảo chất lượng phần mềm, Khoa Công nghệ thông tin – Trường Đại học Công nghệ Kỹ thuật Hưng Yên đã tạo điều kiện thuận lợi cho em trong quá trình học tập và thực hiện đề tài.

Đặc biệt, em xin trân trọng cảm ơn cô **ThS. Đỗ Thị Đào** đã tận tình giảng dạy, định hướng phương pháp làm việc và góp ý chi tiết giúp em hiểu sâu hơn về mối liên hệ giữa lập kế hoạch phát triển phần mềm, đảm bảo chất lượng (SQA) và quản lý cấu hình bằng Git/GitHub.

Mặc dù bản thân em đã nỗ lực hoàn thiện bài làm một cách nghiêm túc, song do kinh nghiệm thực tế còn hạn chế, báo cáo khó tránh khỏi những thiếu sót nhất định. Em rất mong nhận được ý kiến nhận xét, đóng góp quý báu từ Cô để tiếp tục hoàn thiện kiến thức và kỹ năng nghề nghiệp.

Em xin trân trọng cảm ơn!

---

## MỤC LỤC

- **LỜI CAM ĐOAN**
- **LỜI CẢM ƠN**
- **DANH MỤC THUẬT NGỮ VÀ TỪ VIẾT TẮT**
- **DANH MỤC BẢNG BIỂU**
- **DANH MỤC HÌNH VẼ**
- **CHƯƠNG 1: GIỚI THIỆU CHUNG**
  - 1.1. Lý do chọn đề tài
  - 1.2. Mục tiêu của đề tài
  - 1.3. Giới hạn và phạm vi của đề tài
  - 1.4. Nội dung thực hiện
  - 1.5. Phương pháp tiếp cận
- **CHƯƠNG 2: CƠ SỞ LÝ THUYẾT**
  - 2.1. Tổng quan về chất lượng phần mềm và SQA
  - 2.2. Các yếu tố cấu thành kế hoạch phát triển phần mềm
  - 2.3. Kế hoạch đảm bảo chất lượng phần mềm (SQA Plan)
  - 2.4. Thủ tục, khuôn mẫu, checklist và độ đo chất lượng
  - 2.5. Quản lý cấu hình phần mềm (SCM) và công cụ Git/GitHub
  - 2.6. Quy trình làm việc GitHub Flow
- **CHƯƠNG 3: ÁP DỤNG KẾ HOẠCH PHÁT TRIỂN, BỘ BIỂU MẪU VÀ ĐÁNH GIÁ CHẤT LƯỢNG CHO DỰ ÁN “NHÀ SÁCH NGÔI SAO XANH”**
  - 3.1. Tổng quan Case Study “Nhà sách Ngôi Sao Xanh” (`NSX`)
  - 3.2. Phân tích 11 yếu tố kế hoạch phát triển & Ma trận tiêu chí đo
  - 3.3. Thiết kế bộ biểu mẫu (templates) chuẩn hóa cho dự án
  - 3.4. Đánh giá mức độ đáp ứng mẫu biểu hiện tại của dự án
  - 3.5. Tóm tắt kế hoạch SQA Plan của dự án `NSX`
- **CHƯƠNG 4: THỰC HÀNH QUẢN LÝ CẤU HÌNH BẰNG GIT VÀ GITHUB FLOW**
  - 4.1. Tổ chức kho mã nguồn (Repository) và chuẩn bị môi trường
  - 4.2. Quy ước đặt tên nhánh, commit message và phiên bản phát hành
  - 4.3. Bộ lệnh Git mẫu cho kịch bản cá nhân và đối chiếu kịch bản nhóm
  - 4.4. Kịch bản thực hành GitHub Flow và mô phỏng xử lý xung đột (Conflict)
  - 4.5. Checklist review Pull Request và bộ câu hỏi phản biện
- **CHƯƠNG 5: KẾT QUẢ ĐẠT ĐƯỢC VÀ KẾT LUẬN**
  - 5.1. Kết quả đạt được
  - 5.2. Đánh giá ưu điểm và hạn chế
  - 5.3. Hướng phát triển và bài học kinh nghiệm
  - 5.4. Danh mục sản phẩm bàn giao
- **TÀI LIỆU THAM KHẢO (CHUẨN IEEE)**
- **PHỤ LỤC A: KẾ HOẠCH ĐẢM BẢO CHẤT LƯỢNG PHẦN MỀM (SQA PLAN) – DỰ ÁN `NSX`**

---

## DANH MỤC THUẬT NGỮ VÀ TỪ VIẾT TẮT

| STT | Thuật ngữ | Tên đầy đủ tiếng Anh | Giải nghĩa tiếng Việt |
| :---: | :--- | :--- | :--- |
| 1 | **BVA** | Boundary Value Analysis | Phân tích giá trị biên |
| 2 | **CM / SCM** | Software Configuration Management | Quản lý cấu hình phần mềm |
| 3 | **CR** | Change Request | Yêu cầu thay đổi |
| 4 | **DRE** | Defect Removal Efficiency | Hiệu quả loại bỏ lỗi |
| 5 | **DVCS** | Distributed Version Control System | Hệ thống quản lý phiên bản phân tán |
| 6 | **EP** | Equivalence Partitioning | Phân vùng tương đương |
| 7 | **FR / IR** | Functional Requirement / Integrity Rule | Yêu cầu chức năng / Quy tắc toàn vẹn dữ liệu |
| 8 | **IEEE** | Institute of Electrical and Electronics Engineers | Viện Kỹ sư Điện và Điện tử |
| 9 | **NSX** | – | Mã dự án *Nhà sách Ngôi Sao Xanh* |
| 10 | **PR** | Pull Request | Yêu cầu hợp nhất nhánh trên GitHub |
| 11 | **RACI** | Responsible, Accountable, Consulted, Informed | Ma trận phân công trách nhiệm |
| 12 | **RMA** | Risk Management Action | Hành động quản lý rủi ro |
| 13 | **RTM** | Requirements Traceability Matrix | Ma trận truy vết yêu cầu – kiểm thử |
| 14 | **SCI** | Software Configuration Item | Hạng mục cấu hình phần mềm |
| 15 | **SQA** | Software Quality Assurance | Đảm bảo chất lượng phần mềm |
| 16 | **SRS** | Software Requirements Specification | Đặc tả yêu cầu phần mềm |
| 17 | **TC** | Test Case | Ca / trường hợp kiểm thử |
| 18 | **UAT** | User Acceptance Testing | Kiểm thử chấp nhận người dùng |
| 19 | **XSS** | Cross-Site Scripting | Lỗ hổng chèn mã kịch bản độc hại |

---

## DANH MỤC BẢNG BIỂU

- Bảng 2.1. Các thành phần cấu thành kế hoạch phát triển phần mềm và ý nghĩa
- Bảng 2.2. Các thành phần cốt lõi của kế hoạch chất lượng (SQA Plan)
- Bảng 2.3. So sánh Git với SVN, CVS và Visual SourceSafe
- Bảng 2.4. Hệ thống nhánh trong quy trình GitHub Flow áp dụng cho dự án
- Bảng 3.1. Ma trận các yếu tố kế hoạch phát triển & tiêu chí đo trên dự án `NSX`
- Bảng 3.2. Biểu mẫu Đặc tả yêu cầu minh họa (`FR-KH-02`)
- Bảng 3.3. Biểu mẫu Ca kiểm thử minh họa (`DN-KH-06`)
- Bảng 3.4. Biểu mẫu Báo cáo lỗi minh họa (`BUG-04`)
- Bảng 3.5. Biểu mẫu Biên bản tự rà soát cá nhân
- Bảng 3.6. Đánh giá mức độ đáp ứng mẫu biểu của dự án hiện tại
- Bảng 3.7. Tổng hợp kết quả kiểm thử từ `NSX_TestCase.xlsx`
- Bảng 4.1. Quy ước đặt tên nhánh, thông điệp commit và thẻ phiên bản
- Bảng 4.2. Bộ lệnh Git mẫu và đối chiếu áp dụng (Cá nhân vs. Nhóm)
- Bảng 4.3. Checklist tự review Pull Request (PR)
- Bảng 5.1. Đối chiếu kết quả đạt được với các mục tiêu chất lượng `QG01`–`QG06`

---

## DANH MỤC HÌNH VẼ

- `Hình 3.1` – Tổng hợp kết quả kiểm thử tại sheet `TestReport` (`NSX_TestCase.xlsx`)
- `Hình 3.2` – Danh sách lỗi phát hiện tại sheet `BugList` (`NSX_TestCase.xlsx`)
- `Hình 4.1` – Kiểm tra phiên bản và cấu hình Git ban đầu (`git --version`, `git config --list`)
- `Hình 4.2` – Cấu trúc cây thư mục dự án trên máy cục bộ và kho GitHub public
- `Hình 4.3` – Khởi tạo kho mã, commit baseline và gắn tag `v1.0.0`
- `Hình 4.4` – Tạo nhánh ngắn `docs/add-sqa-plan`, `feature/ui-login-placeholder`, `fix/login-empty-validation`
- `Hình 4.5` – Giao diện tạo và tự rà soát Pull Request trên GitHub (kèm checklist PR)
- `Hình 4.6` – Tình huống mô phỏng Merge Conflict trên file HTML trong VS Code/terminal
- `Hình 4.7` – Giải quyết conflict thành công, kiểm tra `git status` sạch và merge vào `main`
- `Hình 4.8` – Đồ thị lịch sử nhánh (`git log --graph --oneline --all`)
- `Hình 4.9` – Giao diện Tag & Release `v1.1.0` trên GitHub

---

## CHƯƠNG 1: GIỚI THIỆU CHUNG

### 1.1. Lý do chọn đề tài
Trong kỹ nghệ phần mềm hiện đại, chất lượng sản phẩm không thể chỉ dựa vào việc kiểm tra ở giai đoạn cuối mà phải được hoạch định ngay từ đầu thông qua **kế hoạch phát triển phần mềm**, **kế hoạch đảm bảo chất lượng (SQA Plan)** và **quản lý cấu hình phần mềm (SCM)** [1], [4]. Thực tế cho thấy nhiều dự án học phần hoặc dự án quy mô nhỏ thường thiếu tài liệu kế hoạch, thiếu chuẩn biểu mẫu và không kiểm soát phiên bản chặt chẽ, dẫn đến khó truy vết thay đổi, dễ phát sinh lỗi lặp lại và mất thời gian khôi phục mã nguồn.

Xuất phát từ nhu cầu đó, đề tài **“Phân tích các yếu tố cấu thành kế hoạch phát triển phần mềm. Thực hành quản lý cấu hình bằng Git”** được thực hiện nhằm hệ thống hóa cơ sở lý thuyết, áp dụng trực tiếp vào một sản phẩm web có sẵn từ Đồ án 2 là **Website bán sách & quản lý nhà sách Ngôi Sao Xanh (`NSX`)** [5], đồng thời triển khai quy trình **GitHub Flow** kết hợp **SQA Plan** và bộ biểu mẫu chuẩn hóa theo đúng bối cảnh một sinh viên tự thực hiện.

### 1.2. Mục tiêu của đề tài
- **Mục tiêu tổng quát:** Phân tích đầy đủ các yếu tố cấu thành kế hoạch phát triển phần mềm và áp dụng quy trình quản lý cấu hình Git/GitHub Flow gắn với SQA Plan lên dự án web thực tế *Nhà sách Ngôi Sao Xanh*.
- **Mục tiêu cụ thể:**
  1. Hệ thống hóa lý thuyết về 11 yếu tố kế hoạch phát triển phần mềm, 5 thành phần cốt lõi của kế hoạch chất lượng, khuôn mẫu/checklist, quản lý cấu hình (SCM) và quy trình GitHub Flow [1], [2].
  2. Xây dựng **bảng ma trận yếu tố kế hoạch & tiêu chí đo**, thiết kế 4 biểu mẫu chuẩn và đánh giá thực trạng mẫu biểu của dự án `NSX`.
  3. Soạn thảo hoàn chỉnh bản **SQA Plan** cho dự án `NSX` dựa trên `SQA_Plan_Mau.docx` (IEEE Std 730 & Galin) và liên kết chặt chẽ dữ liệu thực tế từ `NSX_TestCase.xlsx` [3], [4], [5].
  4. Thực hành quy trình **GitHub Flow** (phân nhánh `main`, `feature/*`, `fix/*`, `docs/*`, Self-PR, mô phỏng & xử lý conflict, gắn tag phát hành) trên kho mã của dự án `NSX`.

### 1.3. Giới hạn và phạm vi của đề tài
- **Đối tượng nghiên cứu:** Các yếu tố kế hoạch phát triển phần mềm, kế hoạch SQA Plan, quy trình quản lý cấu hình GitHub Flow và bộ tài sản của dự án *Nhà sách Ngôi Sao Xanh (`NSX`)*.
- **Phạm vi thực hiện:** Bài tập lớn được triển khai theo **mô hình cá nhân (1 sinh viên thực hiện: Đỗ Thị Thuý – `10124303`)**, kiêm nhiệm các vai trò PM/BA, Developer, Tester, SQA Lead và CM. Tài sản đưa vào quản lý cấu hình gồm mã nguồn giao diện (`Nhà sách Ngôi Sao Xanh.html` và thư mục `Nhà sách Ngôi Sao Xanh_files/`), bộ kiểm thử (`NSX_TestCase.xlsx`), tài liệu báo cáo, SQA Plan, biểu mẫu và checklist.
- **Giới hạn:** Chưa triển khai máy chủ backend production/CI-CD tự động; các tình huống Pull Request và xử lý xung đột (conflict) được mô phỏng sát thực tế trong bối cảnh làm việc cá nhân.

### 1.4. Nội dung thực hiện
1. Tổng hợp cơ sở lý thuyết về chất lượng phần mềm, kế hoạch phát triển, SQA Plan, SCM và GitHub Flow (Chương 2).
2. Phân tích Case Study `NSX`, lập ma trận yếu tố kế hoạch & tiêu chí đo, thiết kế 4 biểu mẫu, rà soát mức độ đáp ứng mẫu biểu hiện tại và xây dựng SQA Plan (Chương 3 & Phụ lục A).
3. Tổ chức kho mã nguồn GitHub, chuẩn hóa bộ lệnh Git, thực hành GitHub Flow, mô phỏng conflict, lập checklist review PR và câu hỏi phản biện (Chương 4).
4. Tổng hợp kết quả đạt được, đánh giá hạn chế và đề xuất hướng phát triển (Chương 5).

### 1.5. Phương pháp tiếp cận
- **Nghiên cứu tài liệu:** Tổng hợp từ đề cương bài giảng SQA [1], tài liệu hướng dẫn Git/GitHub [2], chuẩn IEEE Std 730 [3] và giáo trình Galin [4].
- **Phân tích Case Study:** Kế thừa dữ liệu thực tế từ `DoAn2_DoThiThuy.docx` và `NSX_TestCase.xlsx` [5] để minh họa và đo lường định lượng.
- **Thực hành thực nghiệm:** Thực thi trực tiếp các thao tác Git/GitHub Flow trên máy cục bộ và GitHub public repository.
- **Tự rà soát bằng checklist:** Tách biệt thời điểm tạo sản phẩm và thời điểm rà soát nhằm tăng tính khách quan khi làm việc cá nhân.

---

## CHƯƠNG 2: CƠ SỞ LÝ THUYẾT

### 2.1. Tổng quan về chất lượng phần mềm và SQA
Theo đề cương bài giảng học phần Đảm bảo chất lượng phần mềm [1], phần mềm khác biệt rõ rệt với sản phẩm công nghiệp truyền thống ở ba đặc điểm cốt lõi: **(1) độ phức tạp cao** (rất nhiều trạng thái và phương thức vận hành), **(2) tính vô hình** (khó nhìn thấy khuyết điểm bằng mắt thường) và **(3) tiến trình phát triển đặc thù** (không có pha sản xuất lặp lại hàng loạt). Lỗi phần mềm có thể bắt nguồn từ hiểu sai yêu cầu, thiếu sót trong thiết kế, lỗi lập trình, thay đổi không kiểm soát hoặc thiếu kiểm thử.

**Đảm bảo chất lượng phần mềm (SQA)** là tập hợp các hoạt động có kế hoạch và có hệ thống được tích hợp xuyên suốt vòng đời phát triển, nhằm cung cấp niềm tin thích đáng rằng sản phẩm và quy trình phát triển đáp ứng các chuẩn mực và yêu cầu đã đặt ra [1], [4].

### 2.2. Các yếu tố cấu thành kế hoạch phát triển phần mềm
Căn cứ Bài 5 (mục 5.1.1 & 5.1.2) trong đề cương bài giảng [1], một kế hoạch phát triển phần mềm nhằm đạt 5 mục tiêu: lập thời gian biểu khả thi, phân bổ nguồn lực, giải quyết rủi ro, cài đặt hoạt động SQA và cung cấp dữ liệu kiểm soát dự án. Kế hoạch phát triển được cấu thành từ **11 yếu tố cơ bản**:

*Bảng 2.1. Các thành phần cấu thành kế hoạch phát triển phần mềm và ý nghĩa [1]*

| STT | Thành phần kế hoạch | Nội dung chính cần xác định |
| :---: | :--- | :--- |
| 1 | **Sản phẩm dự án** | Các tài liệu thiết kế, sản phẩm phần mềm, hướng dẫn/đào tạo nghiệp vụ kèm ngày bàn giao cụ thể. |
| 2 | **Giao diện dự án** | Giao diện với gói phần mềm hiện có, phần cứng liên quan và các nhóm/bên phối hợp. |
| 3 | **Phương pháp luận và công cụ phát triển** | Mô hình quy trình, công nghệ, IDE, công cụ kiểm thử & quản lý cấu hình phù hợp năng lực thực hiện. |
| 4 | **Thủ tục và chuẩn phát triển** | Danh sách chuẩn lập trình, chuẩn tài liệu, quy ước đặt tên và thủ tục kiểm soát chất lượng. |
| 5 | **Ánh xạ quá trình phát triển** | Chia nhỏ từng giai đoạn (đầu vào, đầu ra, ước tính thời gian, phụ thuộc) trực quan hóa bằng Gantt/CPM/PERT. |
| 6 | **Các mốc dự án (Milestones)** | Các điểm kiểm soát quan trọng kèm ngày hoàn thành và sản phẩm bắt buộc tại mốc. |
| 7 | **Tổ chức nhân viên** | Cơ cấu vai trò, yêu cầu chuyên môn, phân công nhân sự theo từng giai đoạn (dự án cá nhân sẽ kiêm nhiệm theo pha). |
| 8 | **Các nhân tố phát triển** | Phần cứng, phần mềm, môi trường phát triển, không gian làm việc và thời gian cần sử dụng. |
| 9 | **Rủi ro phát triển** | Nhận diện rủi ro (công nghệ, nhân sự, phụ thuộc), đánh giá và lập kế hoạch hành động quản lý rủi ro (RMA). |
| 10 | **Phương pháp kiểm soát** | Cơ chế theo dõi tiến độ, báo cáo định kỳ và rà soát tại các mốc để phát hiện sớm sai lệch. |
| 11 | **Ước lượng chi phí dự án** | Dự toán nguồn lực, nỗ lực (man-days/giờ công) và chi phí phát sinh cho các tài nguyên cần thiết. |

**Đặc thù đối với dự án nhỏ và dự án nội bộ** *(Bài 5, mục 5.1.4)* [1]: Các dự án quy mô nhỏ hoặc thực hiện cá nhân không cần áp dụng bộ thủ tục cồng kềnh như dự án công nghiệp lớn, nhưng **vẫn bắt buộc tinh gọn và duy trì các thành phần cốt lõi** gồm: sản phẩm bàn giao, các mốc chuẩn, rủi ro chính, ước lượng nỗ lực, mục tiêu chất lượng, rà soát, kiểm thử và quản lý cấu hình. Điều này giúp hiểu rõ nhiệm vụ, kiểm soát tiến độ sớm và tránh bỏ sót lỗi quan trọng.

### 2.3. Kế hoạch đảm bảo chất lượng phần mềm (SQA Plan)
Theo Bài 5 (mục 5.1.3) [1] và chuẩn IEEE Std 730-2014 [3], một kế hoạch chất lượng gồm 5 nhóm thành phần cốt lõi:

*Bảng 2.2. Các thành phần cốt lõi của kế hoạch chất lượng (SQA Plan) [1]*

| STT | Thành phần | Nội dung trọng tâm |
| :---: | :--- | :--- |
| 1 | **Mục tiêu chất lượng** | Ưu tiên các mục tiêu **định lượng** (ngưỡng cụ thể, đo được, thỏa tiêu chí SMART) phản ánh kỳ vọng người dùng. |
| 2 | **Kế hoạch đánh giá (Review)** | Phạm vi, loại hình (inspection, walkthrough, desk check), lịch, thủ tục và người chịu trách nhiệm. |
| 3 | **Kế hoạch kiểm thử** | Đối tượng kiểm thử, mức/kỹ thuật kiểm thử, lịch biểu, môi trường, tiêu chí vào/ra. |
| 4 | **Kiểm thử chấp nhận thành phần ngoài** | Kế hoạch kiểm tra phần mềm mua sẵn, mã nguồn mở hoặc tài nguyên/công cụ bên thứ ba. |
| 5 | **Quản lý cấu hình** | Công cụ, quy ước nhánh, phiên bản và thủ tục kiểm soát thay đổi xuyên suốt dự án. |

### 2.4. Thủ tục, khuôn mẫu, checklist và độ đo chất lượng
Theo Bài 9 và Bài 13 của giáo trình [1]:
- **Khuôn mẫu (Templates):** Chuẩn hóa cấu trúc tài liệu (SRS, Test Case, Bug Report, Review Minutes), giảm bỏ sót thông tin và tăng tính nhất quán.
- **Danh mục kiểm tra (Checklists):** Hỗ trợ kiểm tra khách quan từng tiêu chí cụ thể, đặc biệt hữu ích khi **1 cá nhân tự rà soát sản phẩm của chính mình**.
- **Độ đo chất lượng (Metrics):** Cung cấp số liệu khách quan phục vụ theo dõi tiến trình và sản phẩm (ví dụ: *Test coverage*, *Tỷ lệ test đạt*, *Mật độ lỗi*, *Hiệu quả loại bỏ lỗi DRE*, *Số lỗi mức Cao còn mở*).

### 2.5. Quản lý cấu hình phần mềm (SCM) và công cụ Git/GitHub
**Quản lý cấu hình phần mềm (SCM)** *(Bài 11)* [1] là hoạt động xác định các hạng mục cấu hình (SCI – mã nguồn, tài liệu, test case), thiết lập bản chuẩn (**baseline**), kiểm soát thay đổi (CR) và đảm bảo lưu trữ, truy vết phiên bản an toàn.

**Git** là hệ thống quản lý phiên bản phân tán (**DVCS**) lưu trữ lịch sử thay đổi dưới dạng các *snapshot* (ảnh chụp toàn trạng thái) [2]. Mỗi tập tin trong Git trải qua 3 trạng thái: **Modified** (đã sửa ở Working Directory) → **Staged** (đã đánh dấu bằng `git add` tại Staging Area) → **Committed** (đã lưu an toàn trong `.git` Repository). **GitHub** là nền tảng lưu trữ kho Git trên nền web, bổ sung các tính năng cộng tác và kiểm soát chất lượng như **Issues**, **Pull Requests**, **Network Graph**, **Releases/Tags** và công cụ bảo mật [2].

*Bảng 2.3. So sánh Git với SVN, CVS và Visual SourceSafe [2]*

| Tiêu chí | Git / GitHub (DVCS) | SVN / CVS / Visual SourceSafe (Tập trung) |
| :--- | :--- | :--- |
| Kiến trúc kho chứa | Phân tán (mỗi máy có đầy đủ lịch sử) | Tập trung tại 1 máy chủ duy nhất |
| Cơ chế lưu phiên bản | Ảnh chụp (*snapshot*) nhanh, nhẹ | Lưu khác biệt (*delta*) theo từng file |
| Làm việc ngoại tuyến | Rất tốt (commit, log, branch offline) | Hạn chế, phụ thuộc kết nối máy chủ |
| Phân nhánh & hợp nhất | Nhanh, linh hoạt, khuyến khích nhánh ngắn | Tốn chi phí hơn, dễ xung đột khi gộp nhánh dài |

### 2.6. Quy trình làm việc GitHub Flow
**GitHub Flow** là quy trình quản lý mã nguồn tinh gọn, xoay quanh nguyên tắc: **nhánh `main` luôn ổn định; mọi thay đổi đều thực hiện trên nhánh ngắn tách từ `main`; tích hợp qua Pull Request (PR) và rà soát trước khi merge**.

Để phù hợp với đặc thù dự án web *Nhà sách Ngôi Sao Xanh* (có cả mã nguồn HTML, lỗi cần sửa và hồ sơ tài liệu SQA), đề tài áp dụng bộ 4 loại nhánh chuẩn:

*Bảng 2.4. Hệ thống nhánh trong quy trình GitHub Flow áp dụng cho dự án*

| Loại nhánh | Quy ước đặt tên | Mục đích & cách sử dụng | Ý nghĩa trong SQA |
| :--- | :--- | :--- | :--- |
| **`main`** | `main` | Lưu trữ phiên bản ổn định, đã qua rà soát và có thể đóng gói/gắn tag phát hành. **Không commit trực tiếp các thay đổi chưa kiểm chứng.** | Đóng vai trò **baseline** đáng tin cậy, bảo vệ sản phẩm bàn giao. |
| **`feature/*`** | `feature/<ten-tinh-nang>` | Tách từ `main` để thêm tính năng hoặc cải tiến giao diện mới (ví dụ: `feature/ui-login-placeholder`). Xóa nhánh sau khi merge. | Cô lập rủi ro, không làm ảnh hưởng code ổn định khi tính năng chưa hoàn tất. |
| **`fix/*`** | `fix/<ten-loi>` | Tách từ `main` để sửa lỗi cụ thể có mã `BUG-XX` từ `BugList` (ví dụ: `fix/login-empty-validation`). | Truy vết rõ ràng từ báo cáo lỗi đến commit sửa và kết quả kiểm thử lại. |
| **`docs/*`** | `docs/<ten-tai-lieu>` | Tách từ `main` để bổ sung/cập nhật tài liệu, SQA Plan, `README.md`, `CHANGELOG.md`, checklist (ví dụ: `docs/add-sqa-plan`). | Kiểm soát phiên bản đồng bộ giữa mã nguồn và tài liệu dự án. |

Trong bối cảnh **bài tập lớn cá nhân (1 người thực hiện)**, cơ chế Pull Request vẫn được giữ nguyên dưới dạng **Self-PR**: tách pha viết code và pha rà soát, tự mở tab `Files changed`, đối chiếu `pr_review_checklist.md` rồi mới nhấn **Merge**.

---

## CHƯƠNG 3: ÁP DỤNG KẾ HOẠCH PHÁT TRIỂN, BỘ BIỂU MẪU VÀ ĐÁNH GIÁ CHẤT LƯỢNG CHO DỰ ÁN “NHÀ SÁCH NGÔI SAO XANH”

### 3.1. Tổng quan Case Study “Nhà sách Ngôi Sao Xanh” (`NSX`)
Dự án **Nhà sách Ngôi Sao Xanh** (mã dự án: `NSX`) là hệ thống website bán sách trực tuyến kết hợp quản lý cửa hàng sách, được xây dựng trong Đồ án 2 [5] với 3 tác nhân (**Khách hàng**, **Nhân viên**, **Quản trị viên/Admin**), **19 Use Case** chia thành 6 phân hệ chính:
- `UC01`: Đăng ký / Đăng nhập / Tài khoản (`FR-KH-01`..`07`, `FR-HT-01`)
- `UC02`: Tìm kiếm & Xem sách (`FR-KH-08`..`16`)
- `UC03`: Giỏ hàng & Đặt hàng (`FR-KH-17`..`27`)
- `UC04`: Quản lý sách & Danh mục (`FR-DM-01`..`08`)
- `UC05`: Bán hàng / Nhập hàng / Công nợ (`FR-GD-01`..`14`, `FR-DM-09`)
- `UC06`: Báo cáo & Phân quyền (`FR-BC-01`..`06`, `FR-HT-02`..`12`)

Tài sản thực tế của dự án được kế thừa gồm: `Nhà sách Ngôi Sao Xanh.html` (kèm thư mục tài nguyên `Nhà sách Ngôi Sao Xanh_files/` gồm 9 file SVG/CSS/HTML phụ), `DoAn2_DoThiThuy.docx`, `PhuLuc_DoAn2_DoThiThuy.docx` và `NSX_TestCase.xlsx`.

### 3.2. Phân tích 11 yếu tố kế hoạch phát triển & Ma trận tiêu chí đo
Áp dụng khung lý thuyết tại Bảng 2.1 vào dự án `NSX` theo quy mô **1 sinh viên tự thực hiện**, bảng ma trận dưới đây liên kết trực tiếp từng yếu tố kế hoạch với tiêu chí đo lường định lượng và nguồn minh chứng:

*Bảng 3.1. Ma trận các yếu tố kế hoạch phát triển & tiêu chí đo trên dự án `NSX`*

| STT | Yếu tố kế hoạch | Nội dung áp dụng tại dự án `NSX` (Cá nhân) | Tiêu chí đo / KPI định lượng | Ngưỡng đạt | Nguồn minh chứng / Cách đo |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | Sản phẩm dự án | File web HTML & tài nguyên, `NSX_TestCase.xlsx`, SQA Plan, bộ biểu mẫu/checklist, Báo cáo BTL, repo GitHub | Số hạng mục bàn giao đầy đủ theo danh mục | **100%** đủ mục | Cấu trúc repo `BTL_SQA_Output/` |
| 2 | Giao diện dự án | Giao diện trình duyệt (HTML/CSS/JS) và API kiểm thử `http://localhost:3000` qua Postman | Tỷ lệ kiểm thử API & giao diện không lỗi tải trang | API ≥ **95%** *(thực tế 95,68%)* | Sheet `API_POSTMAN` (133/139 Pass) |
| 3 | Phương pháp luận & công cụ | Lặp tăng dần + GitHub Flow; Git, GitHub, VS Code, Postman, Excel, Chrome DevTools | % công cụ cấu hình đúng và có minh chứng sử dụng | **100%** | Ảnh chụp cấu hình & repo |
| 4 | Thủ tục & chuẩn phát triển | Chuẩn IEEE Std 730, trích dẫn IEEE, Conventional Commits, SemVer, 4 template, 3 checklist | % commit/PR tuân thủ quy ước đặt tên | **100%** | Lịch sử `git log` & GitHub PR |
| 5 | Ánh xạ quá trình phát triển | 6 pha tuần tự (Yêu cầu → SQA Plan → Thiết kế TC → Chạy test → GitHub Flow → Bàn giao) | Tỷ lệ hoàn thành đầu ra đúng theo từng pha | **100%** (6/6 pha) | Bảng 2.3 trong SQA Plan |
| 6 | Các mốc dự án (Milestones) | 4 mốc kiểm soát `M1` (SRS), `M2` (Test), `M3` (SQA Plan & tag `v1.0.0`), `M4` (GitHub Flow & báo cáo) | % mốc vượt qua *Exit Gate* đúng hạn | **4/4 mốc** | Mục 2.4 trong SQA Plan |
| 7 | Tổ chức nhân viên | **1 sinh viên kiêm nhiệm** (PM/BA, Dev, Tester, SQA Lead, CM), có tách pha & GVHD đánh giá | Mọi hoạt động RACI đều có đúng 1 vai trò chịu trách nhiệm cuối (`A`) | **100%** hoạt động | Ma trận RACI (Mục 2.2 SQA Plan) |
| 8 | Nhân tố phát triển | Laptop cá nhân Windows, môi trường offline/online đồng bộ GitHub | Môi trường sẵn sàng, không mất dữ liệu | **0** sự cố mất file | `git status` & bản sao lưu GitHub |
| 9 | Rủi ro phát triển | 5 rủi ro trọng yếu (`R01`–`R05`), nổi bật là thiên kiến tự review và 15 lỗi mức Cao còn mở | % rủi ro mức ≥ 12 có biện pháp giảm thiểu rõ | **100%** (`R01`, `R02`) | Mục 13 trong SQA Plan |
| 10 | Phương pháp kiểm soát | Self-review theo checklist, audit trước release, đối chiếu số liệu Excel – báo cáo | *Test coverage* & *Successful coverage* | ≥ **95%** & ≥ **90%** | `TestReport` (`98,35%` / `92,94%`) |
| 11 | Ước lượng nỗ lực/chi phí | Chi phí công cụ: 0 đồng; tỷ trọng nỗ lực cho SQA & SCM chiếm 25–35% thời gian BTL | Đúng tiến độ và trong ngân sách 0 đồng | **0 VNĐ** | Kế hoạch nguồn lực SQA Plan |

### 3.3. Thiết kế bộ biểu mẫu (templates) chuẩn hóa cho dự án
Toàn bộ 4 biểu mẫu chuẩn đã được thiết kế thành file độc lập trong thư mục `templates/` của kho mã nguồn. Dưới đây là nội dung tóm lược kèm minh họa bằng dữ liệu thật của dự án `NSX`:

1. **Biểu mẫu Đặc tả yêu cầu (`templates/srs_template.md`)** – *Bảng 3.2 (minh họa `FR-KH-02`)*:

| Trường | Nội dung minh họa |
| :--- | :--- |
| Mã yêu cầu | `FR-KH-02` |
| Tên yêu cầu | Đăng nhập tài khoản khách hàng |
| Phân hệ / Tác nhân | `UC01` / Khách hàng |
| Ràng buộc & đầu vào | Email/SĐT không được để trống, mật khẩu khớp tài khoản đã đăng ký |
| Tiêu chí chấp nhận | Nếu bỏ trống tài khoản hoặc sai mật khẩu → từ chối đăng nhập và báo lỗi rõ ràng |
| Test case liên kết | `DN-KH-01` .. `DN-KH-12` (trong đó `DN-KH-06` phát hiện `BUG-06`) |

2. **Biểu mẫu Ca kiểm thử (`templates/test_case_template.md`)** – *Bảng 3.3 (minh họa `DN-KH-06`)*:

| Trường | Nội dung minh họa |
| :--- | :--- |
| Test Case ID / FR | `DN-KH-06` / `FR-KH-02` |
| Bước thực hiện | 1. Để trống Email/SĐT → 2. Nhập `123456` vào Mật khẩu → 3. Nhấn Đăng nhập |
| Kết quả mong đợi | Từ chối đăng nhập, yêu cầu nhập Email/SĐT |
| Kết quả thực tế / Trạng thái | Cho phép đăng nhập trái phép → **`Fail`** (`BUG-06`) |

3. **Biểu mẫu Báo cáo lỗi (`templates/bug_report_template.md`)** – *Bảng 3.4 (minh họa `BUG-04`)*:

| Trường | Nội dung minh họa |
| :--- | :--- |
| Bug ID / TC liên quan | `BUG-04` / `DK-15` (`UC01`) |
| Tiêu đề | Lỗ hổng XSS: họ tên chứa mã HTML được thực thi ở mục Khách hàng |
| Mức độ / Ưu tiên | **Cao / Cao** |
| Nhóm nguyên nhân / Trạng thái | Xác thực và phân quyền / `Mới` |

4. **Biểu mẫu Biên bản tự rà soát (`templates/review_minutes_template.md`)** – *Bảng 3.5*: Ghi rõ tên sản phẩm/nhánh, phiên bản/Commit SHA, hình thức *Self-Review / Desk Check* của cá nhân Đỗ Thị Thuý, checklist đã dùng, kết luận (`Chấp nhận` / `Chấp nhận có chỉnh sửa` / `Rà soát lại`) và bảng danh sách phát hiện cần khắc phục.

### 3.4. Đánh giá mức độ đáp ứng mẫu biểu hiện tại của dự án
Thực hiện rà soát trung thực bộ tài liệu Đồ án 2 hiện có trước khi bổ sung các file mới trong BTL này:

*Bảng 3.6. Đánh giá mức độ đáp ứng mẫu biểu của dự án hiện tại*

| STT | Công cụ / Mẫu biểu | Đã có? | Minh chứng hiện có | Cần cải thiện / Bổ sung |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **Mẫu báo cáo lỗi** | **Đã có** | Sheet `BugList` (38 lỗi) và `BugReport_API` (6 lỗi API) trong `NSX_TestCase.xlsx`. | Chuẩn hóa thêm mẫu GitHub Issue (`.github/ISSUE_TEMPLATE/bug_report.md`) để gắn trực tiếp với nhánh sửa lỗi và PR. |
| 2 | **Mẫu biên bản họp / rà soát** | **Chưa có** *(dạng tách riêng)* | Đồ án 2 có bảng phát hiện rà soát SRS trong nội dung báo cáo, nhưng chưa có biểu mẫu biên bản rời. | Đã bổ sung `templates/review_minutes_template.md` điều chỉnh cho bối cảnh **cá nhân tự rà soát theo mốc**. |
| 3 | **Quy ước commit và đặt tên** | **Chưa có** | Chưa có tài liệu quy định Conventional Commits và quy tắc đặt tên nhánh Git. | Đã bổ sung quy ước đầy đủ trong `README.md`, `SQA_Plan` (Mục 4.2) và Mục 4.2 báo cáo này. |
| 4 | **Checklist rà soát mã (PR)** | **Chưa có** | Chỉ có checklist rà soát SRS và hoạt động kiểm thử trong Đồ án 2. | Đã bổ sung `checklists/pr_review_checklist.md` và `.github/PULL_REQUEST_TEMPLATE.md`. |
| 5 | **Checklist phát hành** | **Chưa có** | Chưa có danh sách kiểm tra trước khi gắn tag/đóng gói bản bàn giao. | Đã bổ sung `checklists/release_checklist.md` kiểm tra trước mỗi tag `vX.Y.Z`. |

### 3.5. Tóm tắt kế hoạch SQA Plan của dự án `NSX`
Bản kế hoạch **SQA Plan hoàn chỉnh** gồm đủ 14 mục và 4 phụ lục theo chuẩn `SQA_Plan_Mau.docx` được đính kèm tại file độc lập [`SQA_Plan_NhaSachNgoiSaoXanh.md`](SQA_Plan_NhaSachNgoiSaoXanh.md) (và dẫn chiếu ở **Phụ lục A**). Dữ liệu kiểm thử thực tế từ `NSX_TestCase.xlsx` (`18/12/2026`) được tổng hợp như sau:

*Bảng 3.7. Tổng hợp kết quả kiểm thử từ `NSX_TestCase.xlsx`*

| STT | Hạng mục kiểm thử | Pass | Fail | NT | N/A | Tổng TC |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | `UC01` – Đăng ký / Đăng nhập / Tài khoản | 64 | 13 | 0 | 2 | 79 |
| 2 | `UC02` – Tìm kiếm & Xem sách | 53 | 4 | 1 | 2 | 60 |
| 3 | `UC03` – Giỏ hàng & Đặt hàng | 52 | 5 | 0 | 1 | 58 |
| 4 | `UC04` – Quản lý sách & Danh mục | 59 | 2 | 0 | 0 | 61 |
| 5 | `UC05` – Bán hàng / Nhập hàng / Công nợ | 76 | 3 | 1 | 1 | 81 |
| 6 | `UC06` – Báo cáo & Phân quyền | 46 | 3 | 1 | 0 | 50 |
| 7 | `API_POSTMAN` – Kiểm thử API (Postman) | 133 | 6 | 0 | 0 | 139 |
| 8 | `Permission Matrix` – Ma trận phân quyền | 17 | 2 | 0 | 0 | 19 |
| | **Tổng cộng** | **500** | **38** | **3** | **6** | **547** |

- **Độ phủ kiểm thử (*Test coverage*):** `(500 + 38) / 547 =` **98,35%** *(đạt ngưỡng ≥ 95%)*.
- **Tỷ lệ thành công (*Test successful coverage*):** `500 / (500 + 38) =` **92,94%** *(đạt ngưỡng ≥ 90%)*.
- **Phân bố 38 lỗi:** **15 lỗi mức Cao** (39,47%), **13 lỗi mức Trung bình** (34,21%), **10 lỗi mức Thấp** (26,32%).

![Hình 3.1 – Tổng hợp kết quả kiểm thử tại sheet TestReport (NSX_TestCase.xlsx)](images/hinh_3_1_test_report.png)
*Hình 3.1. Tổng hợp kết quả kiểm thử tại sheet `TestReport` trong file `NSX_TestCase.xlsx`.*

![Hình 3.2 – Danh sách lỗi phát hiện tại sheet BugList (NSX_TestCase.xlsx)](images/hinh_3_2_bug_list.png)
*Hình 3.2. Danh sách lỗi phát hiện tại sheet `BugList` trong file `NSX_TestCase.xlsx`.*

---

## CHƯƠNG 4: THỰC HÀNH QUẢN LÝ CẤU HÌNH BẰNG GIT VÀ GITHUB FLOW

### 4.1. Tổ chức kho mã nguồn (Repository) và chuẩn bị môi trường
Kho mã nguồn được đặt tên gợi nhớ `nsx-sqa-git-practice`, cấu trúc rõ ràng nhằm tách biệt mã nguồn (`src/`), kiểm thử (`test/`), tài liệu báo cáo (`docs/`), biểu mẫu (`templates/`), checklist (`checklists/`), cấu hình GitHub (`.github/`), kèm `.gitignore`, `README.md` và `CHANGELOG.md`.

**Kiểm tra và cấu hình Git ban đầu** *(bám sát mục 2.2.1.2 của `HDSD GIT_GITHUB.docx` [2])*:

```bash
git --version
git config --global user.name "Do Thi Thuy"
git config --global user.email "<email-github-cua-dthuy25>"
git config --list
```

![Hình 4.1 – Kiểm tra phiên bản và cấu hình Git ban đầu](images/hinh_4_1_git_config.png)
*Hình 4.1. Kiểm tra phiên bản và cấu hình Git ban đầu (`git --version`, `git config --list`).*

![Hình 4.2 – Cấu trúc cây thư mục dự án trên kho GitHub public](images/hinh_4_2_cau_truc_repo.png)
*Hình 4.2. Cấu trúc cây thư mục dự án trên kho GitHub public (`https://github.com/dthuy25/nsx-sqa-git-practice`).*

### 4.2. Quy ước đặt tên nhánh, commit message và phiên bản phát hành

*Bảng 4.1. Quy ước đặt tên nhánh, thông điệp commit và thẻ phiên bản*

| Đối tượng | Quy ước chuẩn | Ví dụ áp dụng cho dự án `NSX` |
| :--- | :--- | :--- |
| Nhánh tính năng | `feature/<mo-ta-ngan>` | `feature/ui-login-placeholder` |
| Nhánh sửa lỗi | `fix/<mo-ta-loi>` | `fix/login-empty-validation` |
| Nhánh tài liệu | `docs/<mo-ta-tai-lieu>` | `docs/add-sqa-plan` |
| Commit message | `<type>(<scope>): <mô tả>` | `feat(auth): them placeholder form dang nhap (BUG-01)` |
| Tag phát hành | `vMAJOR.MINOR.PATCH` | `v1.0.0` (baseline), `v1.1.0` (sau thực hành GitHub Flow) |

### 4.3. Bộ lệnh Git mẫu cho kịch bản cá nhân và đối chiếu kịch bản nhóm
Bảng dưới tổng hợp các nhóm lệnh cốt lõi theo `HDSD GIT_GITHUB.docx` [2], đồng thời đối chiếu cách áp dụng giữa **thực tế bài tập lớn cá nhân** và **khi mở rộng làm việc nhóm nhiều người**:

*Bảng 4.2. Bộ lệnh Git mẫu và đối chiếu áp dụng (Cá nhân vs. Nhóm)*

| Nhóm thao tác | Câu lệnh Git mẫu | Áp dụng trong BTL cá nhân (1 người) | Khi mở rộng cho kịch bản nhóm |
| :--- | :--- | :--- | :--- |
| Khởi tạo / sao chép | `git init` / `git clone <url>` | Khởi tạo repo `nsx-sqa-git-practice` từ thư mục bàn giao | Thành viên clone repo chung về máy |
| Theo dõi & lưu | `git status`, `git add .`, `git commit -m "..."`, `git diff` | Kiểm tra thay đổi, commit nhỏ theo từng nhiệm vụ | Tương tự; commit rõ ràng giúp đồng đội đọc review |
| Lịch sử & đồ thị | `git log --graph --oneline --all` | Quan sát trực quan luồng nhánh và điểm merge | Theo dõi đóng góp song song của nhiều thành viên |
| Phân nhánh | `git branch <ten>`, `git checkout -b <ten>` | Tạo nhánh ngắn `docs/*`, `feature/*`, `fix/*` | Mỗi thành viên làm trên nhánh riêng, tránh đụng code |
| Đồng bộ & PR | `git fetch origin`, `git pull origin main`, `git push -u origin <nhanh>` | Đẩy nhánh lên GitHub, mở Self-PR & tích checklist | Đẩy nhánh, chỉ định Reviewer chéo phê duyệt PR |
| Hợp nhất & gỡ rối | `git merge <nhanh>`, xử lý conflict, `git commit` | Mô phỏng & xử lý conflict giữa 2 nhánh của bản thân | Xử lý conflict khi 2 người sửa chung file |
| Hoàn tác & gắn nhãn | `git revert <commit>`, `git reset`, `git tag -a v1.0.0 -m "..."` | Tạo baseline `v1.0.0`, release `v1.1.0`, hoàn tác an toàn | Chốt bản release và rollback nhanh khi lỗi production |

### 4.4. Kịch bản thực hành GitHub Flow và mô phỏng xử lý xung đột (Conflict)

#### Bước 1: Khởi tạo repo, commit baseline và gắn tag `v1.0.0`
```bash
git init
git branch -M main
git add .
git commit -m "chore: khoi tao baseline du an NSX va bo tai lieu SQA"
git tag -a v1.0.0 -m "Baseline v1.0.0: Tai lieu Do an 2, TestCase va cau truc chuan"
git remote add origin https://github.com/dthuy25/nsx-sqa-git-practice.git
git push -u origin main
git push origin v1.0.0
```
![Hình 4.3 – Khởi tạo kho mã, commit baseline và gắn tag v1.0.0](images/hinh_4_3_git_init_v1_0_0.png)
*Hình 4.3. Khởi tạo kho mã, commit baseline và gắn tag `v1.0.0`.*

#### Bước 2: Nhánh `docs/add-sqa-plan` – Bổ sung/cập nhật SQA Plan & biểu mẫu
```bash
git checkout -b docs/add-sqa-plan
# Cập nhật docs/SQA_Plan_NhaSachNgoiSaoXanh.md hoặc README.md
git add docs/ README.md
git commit -m "docs(sqa): bo sung ke hoach SQA Plan va huong dan GitHub Flow"
git push -u origin docs/add-sqa-plan
```

#### Bước 3: Nhánh `feature/ui-login-placeholder` – Cải tiến từ `BUG-01`
Khắc phục lỗi mức Thấp **`BUG-01`** (*ô Email/SĐT và Mật khẩu ở màn hình Đăng nhập không có watermark gợi ý*) bằng cách bổ sung thuộc tính `placeholder` cho hai thẻ `<input>` đăng nhập trong `src/Nhà sách Ngôi Sao Xanh.html`:
```bash
git checkout main
git checkout -b feature/ui-login-placeholder
# Sửa thuộc tính placeholder trong file HTML
git add "src/Nhà sách Ngôi Sao Xanh.html"
git commit -m "feat(auth): them placeholder goi y cho form dang nhap (BUG-01)"
git push -u origin feature/ui-login-placeholder
```

#### Bước 4: Nhánh `fix/login-empty-validation` – Khắc phục `BUG-06`
Khắc phục lỗi mức Cao **`BUG-06`** (*cho phép đăng nhập khi bỏ trống tài khoản và nhập `123456`*) bằng cách bổ sung kiểm tra điều kiện `!username.trim()` trước khi đối chiếu mật khẩu:
```bash
git checkout main
git checkout -b fix/login-empty-validation
# Sửa hàm xử lý đăng nhập, bổ sung validate rỗng
git add "src/Nhà sách Ngôi Sao Xanh.html"
git commit -m "fix(auth): chan dang nhap khi bo trong tai khoan (BUG-06)"
git push -u origin fix/login-empty-validation
```
![Hình 4.4 – Danh sách các nhánh ngắn local và remote](images/hinh_4_4_cac_nhanh_git.png)
*Hình 4.4. Danh sách các nhánh ngắn local và remote (`git branch -a`).*

Trên GitHub, tạo Pull Request cho từng nhánh → mẫu `.github/PULL_REQUEST_TEMPLATE.md` tự động hiển thị → kiểm tra tab **Files changed**, tích checklist và nhấn **Merge pull request** → xóa nhánh ngắn đã merge.

![Hình 4.5 – Giao diện tạo và tự rà soát Pull Request trên GitHub kèm checklist](images/hinh_4_5_pull_request_checklist.png)
*Hình 4.5. Giao diện tạo và tự rà soát Pull Request trên GitHub (kèm checklist PR).*

#### Bước 5: Mô phỏng tình huống xung đột (Merge Conflict) và quy trình giải quyết
Để minh họa rõ cách Git phát hiện và xử lý xung đột trên GitHub Flow:
1. Tạo nhánh `feature/update-footer-a` từ `main`, chỉnh sửa dòng thông tin phiên bản/bản quyền cuối file (ví dụ `© 2026 Nhà sách Ngôi Sao Xanh – Phiên bản A`), commit và merge vào `main`.
2. Tạo nhánh `fix/update-footer-b` từ **commit cũ trước đó** (hoặc chỉnh sửa cùng dòng đó thành `© 2026 Nhà sách Ngôi Sao Xanh – Phiên bản 1.1.0 (B)`), commit.
3. Chạy `git checkout main && git merge fix/update-footer-b` → Git báo `CONFLICT (content): Merge conflict in ...` và chèn các dấu đánh dấu:
   ```text
   <<<<<<< HEAD
   © 2026 Nhà sách Ngôi Sao Xanh – Phiên bản A
   =======
   © 2026 Nhà sách Ngôi Sao Xanh – Phiên bản 1.1.0 (B)
   >>>>>>> fix/update-footer-b
   ```
4. Mở VS Code, chọn nội dung đúng cuối cùng, xóa sạch 3 dòng marker `<<<<<<<`, `=======`, `>>>>>>>`.
5. Xác nhận `git status`, `git add <file>`, `git commit -m "fix(ui): giai quyet conflict dong phien ban footer"` và `git push origin main`.

![Hình 4.6a – Terminal thông báo Merge Conflict trên CHANGELOG.md](images/hinh_4_6_merge_conflict_CONFLICT.png)
*Hình 4.6a. Terminal thông báo `CONFLICT (content): Merge conflict in CHANGELOG.md`.*

![Hình 4.6b – Dấu xung đột Merge Conflict trong file CHANGELOG.md mở bằng VS Code](images/hinh_4_6_merge_conflict_CHANGELOG.md.png)
*Hình 4.6b. Tình huống mô phỏng Merge Conflict trên file `CHANGELOG.md` trong VS Code.*

![Hình 4.7 – Giải quyết conflict thành công, kiểm tra git status và push lên main](images/hinh_4_7_resolve_conflict.png)
*Hình 4.7. Giải quyết conflict thành công, commit và đẩy thay đổi lên nhánh `main`.*

#### Bước 6: Kiểm tra đồ thị nhánh và gắn tag phát hành `v1.1.0`
```bash
git log --graph --oneline --all
git tag -a v1.1.0 -m "Release v1.1.0: Hoan thanh SQA Plan, templates va thuc hanh GitHub Flow"
git push origin v1.1.0
```
![Hình 4.8 – Đồ thị lịch sử nhánh Git](images/hinh_4_8_git_log_graph.png)
*Hình 4.8. Đồ thị lịch sử nhánh (`git log --graph --oneline --all`).*

![Hình 4.9 – Giao diện Tag v1.1.0 và v1.0.0 trên GitHub](images/hinh_4_9_release_v1_1_0.png)
*Hình 4.9. Giao diện Tag `v1.1.0` và `v1.0.0` trên kho GitHub public.*

### 4.5. Checklist review Pull Request và bộ câu hỏi phản biện

*Bảng 4.3. Checklist tự review Pull Request (tóm lược từ `checklists/pr_review_checklist.md`)*

| STT | Tiêu chí rà soát trước khi merge | Trạng thái |
| :---: | :--- | :---: |
| 1 | Tên nhánh đúng quy ước `feature/*`, `fix/*`, `docs/*` | `[ ]` |
| 2 | Commit message đúng Conventional Commits, liên kết mã `BUG-XX`/`FR-XX` | `[ ]` |
| 3 | Thay đổi đúng phạm vi, không sửa lan man | `[ ]` |
| 4 | Không còn dấu conflict marker (`<<<<<<<`, `=======`, `>>>>>>>`) | `[ ]` |
| 5 | Không chứa dữ liệu nhạy cảm hoặc file tạm (`~$*`, `.env`) | `[ ]` |
| 6 | Mã sạch, đã mở trình duyệt kiểm tra lại không phát sinh lỗi | `[ ]` |
| 7 | Đã cập nhật `CHANGELOG.md` / tài liệu liên quan (nếu có) | `[ ]` |

**Bộ câu hỏi phản biện dự kiến và gợi ý trả lời:**
1. *Vì sao chọn GitHub Flow thay vì Git Flow đầy đủ cho dự án này?*  
   → Vì dự án có quy mô nhỏ, 1 sinh viên thực hiện, không duy trì nhiều phiên bản song song ở production; GitHub Flow tinh gọn (nhánh `main` + nhánh ngắn + PR) giúp kiểm soát chất lượng nhanh, ít cồng kềnh và dễ minh họa.
2. *Làm một mình thì Pull Request và checklist có tác dụng gì?*  
   → Giúp tách pha *phát triển* và pha *kiểm tra*, buộc rà soát lại toàn bộ *diff* tại tab `Files changed`, tránh commit nhầm file tạm/conflict marker và lưu lại dấu vết kiểm toán (audit trail) rõ ràng.
3. *Vì sao kết quả kiểm thử đạt 92,94% nhưng vẫn còn 15 lỗi mức Cao?*  
   → Do bộ kiểm thử đánh giá trung thực toàn trạng thái bản Đồ án 2 gốc (ngày `18/12/2026`), đặc biệt các lỗi bảo mật API (`/staff`, `BUG-04` XSS) đòi hỏi sửa cả backend và cơ chế băm mật khẩu. Bản BTL SQA này đã phân loại, phân tích nguyên nhân gốc rễ (5 Whys) và minh họa quy trình sửa trên nhánh `fix/*`, `feature/*` thay vì giấu lỗi.
4. *Nếu lỡ commit nhầm mật khẩu hoặc merge sai vào `main` thì xử lý thế nào?*  
   → Nếu merge sai đã đẩy lên `main`, dùng `git revert -m 1 <commit_sha>` để tạo commit hoàn tác an toàn (không viết lại lịch sử chung). Nếu lộ bí mật, phải thu hồi/đổi khóa ngay lập tức rồi mới dọn lịch sử Git.

---

## CHƯƠNG 5: KẾT QUẢ ĐẠT ĐƯỢC VÀ KẾT LUẬN

### 5.1. Kết quả đạt được

*Bảng 5.1. Đối chiếu kết quả đạt được với các mục tiêu chất lượng `QG01`–`QG06`*

| Mã | Mục tiêu | Ngưỡng | Kết quả thực tế | Đánh giá |
| :---: | :--- | :---: | :--- | :---: |
| **QG01** | Yêu cầu rõ ràng, truy vết được | 100% | Đủ 6 phân hệ `UC01`–`UC06` truy vết sang `NSX_TestCase.xlsx` | **Đạt** |
| **QG02** | Tuân thủ GitHub Flow & PR checklist | 100% | Áp dụng nhánh `docs/*`, `feature/*`, `fix/*` + `.github/PULL_REQUEST_TEMPLATE.md` | **Đạt** *(hoàn tất khi chụp minh chứng)* |
| **QG03** | Độ phủ kiểm thử (*Test coverage*) | ≥ 95% | **98,35%** *(538/547 TC)* | **Đạt** |
| **QG04** | Tỷ lệ test đạt (*Successful coverage*) | ≥ 90% | **92,94%** *(500/538 TC)* | **Đạt** |
| **QG05** | Kiểm soát & phân loại lỗi | 100% phân loại; 0 lỗi Cao mở *(v2.0)* | Đã phân loại 38/38 lỗi; còn **15 lỗi Cao** ở trạng thái `Mới` | **Đạt một phần** *(đã lập lộ trình ưu tiên)* |
| **QG06** | Bảo toàn tài sản & tag baseline | 100% | Tổ chức đầy đủ tại `BTL_SQA_Output/`, sẵn sàng đồng bộ tag `v1.0.0`, `v1.1.0` | **Đạt** |

### 5.2. Đánh giá ưu điểm và hạn chế
- **Ưu điểm:** Liên kết chặt chẽ giữa lý thuyết 11 yếu tố kế hoạch phát triển, bản SQA Plan chuẩn IEEE 730/Galin và dữ liệu thực tế *Nhà sách Ngôi Sao Xanh*; chuẩn hóa trọn bộ template/checklist/GitHub Flow phù hợp quy mô 1 sinh viên; số liệu kiểm thử minh bạch, trung thực.
- **Hạn chế:** Do làm việc cá nhân nên khó đạt tính độc lập tuyệt đối như nhóm có QA tách biệt; còn 15 lỗi mức Cao (đặc biệt nhóm bảo mật API/XSS) chưa khắc phục triệt để trên mã backend gốc; chưa tích hợp CI/CD tự động.

### 5.3. Hướng phát triển và bài học kinh nghiệm
- Khắc phục dứt điểm 15 lỗi mức Cao theo thứ tự ưu tiên: `BUG-32`/`BUG-33` (xác thực & băm mật khẩu `/staff`), `BUG-04` (chống XSS), `BUG-06` (validate đăng nhập), `BUG-35`/`BUG-36` (kiểm tra đơn hàng & phiếu thu).
- Tích hợp **GitHub Actions** để tự động chạy HTMLHint/ESLint và Newman (Postman CLI) mỗi khi mở Pull Request.
- Bài học lớn nhất: lập kế hoạch rõ ràng, dùng biểu mẫu/checklist chuẩn và quản lý cấu hình bằng GitHub Flow giúp ngay cả dự án cá nhân cũng đạt tính kỷ luật, dễ kiểm soát và dễ bàn giao.

### 5.4. Danh mục sản phẩm bàn giao
1. Báo cáo chính: `docs/BaoCao_BTL_SQA.md` (kèm bản xuất Word/PDF sau khi chèn đủ ảnh minh chứng).
2. Kế hoạch SQA Plan hoàn chỉnh: `docs/SQA_Plan_NhaSachNgoiSaoXanh.md`.
3. Bộ tài liệu kho mã: `README.md`, `.gitignore`, `CHANGELOG.md`, `.github/`, `templates/`, `checklists/`.
4. Dữ liệu dự án & kiểm thử: `src/` (giao diện HTML & tài nguyên), `test/NSX_TestCase.xlsx`, `docs/images/`.
5. Đường dẫn GitHub repository public: [https://github.com/dthuy25/nsx-sqa-git-practice](https://github.com/dthuy25/nsx-sqa-git-practice).

---

## TÀI LIỆU THAM KHẢO

[1] Bộ môn Đảm bảo chất lượng phần mềm, *Đề cương bài giảng Đảm bảo chất lượng phần mềm*, Trường Đại học Sư phạm Kỹ thuật Hưng Yên.  
[2] Trường Đại học Sư phạm Kỹ thuật Hưng Yên, *Hướng dẫn sử dụng Git, GitHub*, Hưng Yên, 2023.  
[3] IEEE, *IEEE Std 730-2014: Software Quality Assurance Processes*, IEEE Computer Society, 2014.  
[4] D. Galin, *Software Quality Assurance: From Theory to Implementation*, Addison-Wesley, 2004.  
[5] Đỗ Thị Thuý, *Báo cáo Đồ án 2: Triển khai kiểm thử và đảm bảo chất lượng phần mềm cho trang web quản lý nhà sách Ngôi Sao Xanh*, cùng Phụ lục và bộ kịch bản `NSX_TestCase.xlsx`, 2026.

---

## PHỤ LỤC A: KẾ HOẠCH ĐẢM BẢO CHẤT LƯỢNG PHẦN MỀM (SQA PLAN) – DỰ ÁN `NSX`

Toàn văn bản **SQA Plan** gồm đầy đủ 14 mục chính và 4 phụ lục (A–D) theo đúng cấu trúc của `SQA_Plan_Mau.docx` được lưu thành tài liệu độc lập để tiện quản lý phiên bản và đính kèm khi nộp bài:

- Xem file: [`SQA_Plan_NhaSachNgoiSaoXanh.md`](SQA_Plan_NhaSachNgoiSaoXanh.md)
