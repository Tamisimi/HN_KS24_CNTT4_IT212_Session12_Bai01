# TÀI LIỆU PHÂN TÍCH YÊU CẦU NGHIỆP VỤ (BRD)
## HỆ THỐNG MỞ TÀI KHOẢN NGÂN HÀNG TRỰC TUYẾN (eKYC) – ABC BANK

---

## 1. GIỚI THIỆU DỰ ÁN (PROJECT OVERVIEW)

Dự án **ABC Bank eKYC Onboarding** nhằm mục đích số hóa toàn bộ quy trình đăng ký mở tài khoản thanh toán cho khách hàng cá nhân. Thay vì yêu cầu khách hàng đến trực tiếp quầy giao dịch vật lý để xác minh danh tính theo phương thức truyền thống, ABC Bank cung cấp giải pháp định danh điện tử **eKYC (Electronic Know Your Customer)** tích hợp ngay trên ứng dụng di động (Mobile App).

*   **Tên dự án:** Hệ thống mở tài khoản trực tuyến eKYC ABC Bank.
*   **Mục tiêu cốt lõi:** **"Zero manual operation"** – Tự động hóa 100% quy trình đăng ký, xác thực, phê duyệt và cấp số tài khoản đối với các hồ sơ hợp lệ. Giảm thiểu tối đa sự can thiệp thủ công của giao dịch viên và kiểm soát viên, tối ưu hóa thời gian xử lý xuống dưới 3 phút cho mỗi khách hàng.

---

## 2. CÁC TÁC NHÂN THAM GIA HỆ THỐNG (ACTORS)

| Tác nhân (Actor) | Loại tác nhân | Mô tả vai trò |
| :--- | :--- | :--- |
| **Khách hàng (Customer)** | Chủ thể (Primary) | Người trực tiếp sử dụng ứng dụng di động của ABC Bank để đăng ký thông tin và thực hiện các bước xác thực danh tính trực tuyến. |
| **Hệ thống Mobile App** | Hệ thống (System) | Giao diện tương tác trực tiếp với khách hàng, thu thập dữ liệu (thông tin nhập liệu, hình ảnh CCCD, video quét khuôn mặt) và gửi về backend. |
| **Hệ thống eKYC Engine** | Hệ thống (System) | Hệ thống xử lý thông minh tích hợp AI thực hiện: trích xuất dữ liệu từ giấy tờ (OCR), kiểm tra thực thể sống (Liveness Detection) và đối sánh khuôn mặt (Face Matching). |
| **Hệ thống Core Banking (CBS)** | Hệ thống (System) | Hệ thống lõi của ngân hàng, chịu trách nhiệm tạo thông tin khách hàng (mã CIF), khởi tạo số tài khoản và kích hoạt các dịch vụ đi kèm. |
| **Hệ thống Kiểm tra danh sách đen (AML/PEP/Cơ sở dữ liệu)** | Hệ thống (System) | Tra cứu thông tin khách hàng đối với danh sách phòng chống rửa tiền (AML), danh sách chính trị gia (PEP) và kiểm định giấy tờ thật/giả. |
| **Hậu kiểm viên (Compliance/Auditor)** | Con người (Secondary) | Nhân sự thuộc phòng Vận hành/Kiểm soát rủi ro thực hiện kiểm tra ngẫu nhiên hoặc xử lý các trường hợp nghi vấn do hệ thống cảnh báo (không thuộc luồng đi chuẩn). |

---

## 3. LUỒNG NGHIỆP VỤ CHI TIẾT (BUSINESS FLOW)

Quy trình nghiệp vụ eKYC chuẩn (Happy Path) được thực hiện hoàn toàn tự động qua các bước sau:

```mermaid
graph TD
    A[Khách hàng tải App & nhập thông tin cơ bản] --> B[Xác thực số điện thoại bằng OTP]
    B --> C[Chụp ảnh mặt trước & mặt sau CCCD]
    C --> D[Hệ thống chạy OCR trích xuất dữ liệu & kiểm tra tính hợp lệ giấy tờ]
    D --> E[Khách hàng thực hiện quét khuôn mặt Liveness Check]
    E --> F[eKYC Engine đối sánh ảnh khuôn mặt với ảnh trên CCCD]
    F --> G{Hệ thống đối chiếu CSDL Dân cư & AML/PEP}
    G -- Hợp lệ & Điểm tin cậy cao --> H[Core Banking tự động cấp mã CIF & Số tài khoản]
    G -- Nghi vấn/Lỗi kỹ thuật --> I[Chuyển luồng Hậu kiểm / Từ chối đăng ký]
    H --> J[Gửi SMS/Email thông báo thông tin tài khoản cho khách hàng]
```

### Chi tiết các bước nghiệp vụ:
1.  **Đăng ký ban đầu:** Khách hàng mở ứng dụng, nhập thông tin liên hệ bao gồm Số điện thoại và Email. Hệ thống gửi mã OTP SMS để xác thực số điện thoại.
2.  **Xác thực giấy tờ tùy thân (OCR):** Khách hàng chụp ảnh mặt trước và mặt sau của CCCD bản gốc. Hệ thống tự động trích xuất các trường thông tin (Số CCCD, Họ tên, Ngày sinh, Quê quán, Ngày cấp...) và kiểm tra tính hợp lệ của giấy tờ (cắt góc, mờ, lóa sáng, photocopy).
3.  **Xác thực sinh trắc học (Liveness & Face Matching):** Khách hàng quét khuôn mặt theo hướng dẫn động (quay trái, quay phải, nhìn thẳng). Hệ thống kiểm tra xem đó có phải là người thật đang thao tác trực tiếp hay không (Liveness Check) và thực hiện đối sánh khuôn mặt thực tế với ảnh trên CCCD (Face Matching).
4.  **Kiểm tra điều kiện & phê duyệt tự động:** Hệ thống đối chiếu thông tin khách hàng với danh sách hạn chế (AML/PEP). Nếu tất cả các chỉ số (Liveness score, Face match score, AML check) đều vượt ngưỡng quy định, hệ thống tự động duyệt hồ sơ.
5.  **Cấp tài khoản & Hoàn tất:** Hệ thống Core Banking tự động sinh mã khách hàng (CIF), số tài khoản thanh toán và gửi thông báo kích hoạt thành công kèm thông tin tài khoản qua SMS/Email cho khách hàng.

---

## 4. QUY TẮC NGHIỆP VỤ & GIẢ ĐỊNH (BUSINESS RULES & ASSUMPTIONS)

### 4.1. Các giả định nghiệp vụ (Assumptions)
*   Khách hàng có thiết bị smartphone kết nối Internet ổn định, có camera hoạt động tốt với độ phân giải tối thiểu 5MP.
*   Hệ thống kiểm tra Cơ sở dữ liệu dân cư quốc gia hoặc hệ thống đối tác xác thực giấy tờ hoạt động liên tục (Uptime > 99%).
*   Khách hàng có giấy tờ tùy thân là CCCD (Căn cước công dân) gắn chip còn thời hạn sử dụng theo quy định pháp luật.

### 4.2. Quy tắc nghiệp vụ (Business Rules)

> [!IMPORTANT]
> **Quy tắc tuân thủ pháp lý của Ngân hàng Nhà nước (Circular Compliance):**
> *   Khách hàng đăng ký mở tài khoản phải là công dân Việt Nam hoặc người nước ngoài có cư trú hợp pháp, độ tuổi từ đủ 18 tuổi trở lên, có năng lực hành vi dân sự đầy đủ.
> *   Mỗi số CCCD chỉ được phép liên kết duy nhất với một mã khách hàng (CIF) tại ABC Bank.

> [!WARNING]
> **Quy tắc phê duyệt tự động (Auto-Approval Thresholds):**
> Để đảm bảo luồng **Zero manual operation**, hồ sơ đăng ký chỉ được tự động phê duyệt khi thỏa mãn tất cả các điều kiện kỹ thuật khắt khe sau:
> 1.  **Liveness Detection Score:** $\ge 95\%$ (Độ tin cậy thực thể sống).
> 2.  **Face Matching Score:** $\ge 90\%$ (Độ trùng khớp khuôn mặt giữa camera và ảnh CCCD).
> 3.  **OCR Verification:** Các thông tin trích xuất không bị lỗi ký tự, không phát hiện dấu hiệu chỉnh sửa ảnh (fake document), không bị lóa, mờ hoặc mất góc.
> 4.  **AML/PEP Check:** Kết quả trả về âm tính (Negative) - không nằm trong danh sách đen/danh sách cảnh báo.
> 
> *Nếu bất kỳ chỉ số nào nằm dưới ngưỡng quy định nhưng trên mức tối thiểu (ví dụ: Face Match từ 80% đến 89%), hệ thống sẽ tự động chuyển hồ sơ sang luồng **Hậu kiểm thủ công (Manual Review)** bởi phòng Kiểm soát rủi ro thay vì duyệt ngay. Nếu dưới mức tối thiểu (Face Match < 80% hoặc Liveness < 90%), hệ thống sẽ **Từ chối (Reject) tự động** và thông báo cho khách hàng.*

---

## 5. YÊU CẦU HỆ THỐNG (SYSTEM REQUIREMENTS)

### 5.1. Yêu cầu chức năng (Functional Requirements)

Hệ thống được chia thành 5 phân hệ (Module) chức năng chính:

#### **Module 1: Đăng ký & Xác thực thông tin liên hệ (Onboarding Interface)**
*   **FR-1.1:** Cho phép người dùng nhập Số điện thoại, địa chỉ Email.
*   **FR-1.2:** Tự động tạo và gửi mã OTP (6 chữ số) qua SMS trong vòng 10 giây.
*   **FR-1.3:** Xác thực mã OTP đầu vào của người dùng, giới hạn tối đa 3 lần nhập sai liên tiếp và thời gian hiệu lực OTP là 2 phút.

#### **Module 2: Trích xuất thông tin giấy tờ tùy thân (OCR Module)**
*   **FR-2.1:** Hướng dẫn người dùng chụp ảnh mặt trước và mặt sau của CCCD qua camera tích hợp sẵn trên app.
*   **FR-2.2:** Tự động phát hiện chất lượng ảnh chụp (độ sáng, góc chụp, mất góc) và yêu cầu chụp lại nếu không đạt tiêu chuẩn.
*   **FR-2.3:** Sử dụng công nghệ OCR trích xuất các thông tin: *Số CCCD, Họ và tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày hết hạn, Ngày cấp*.
*   **FR-2.4:** Cho phép khách hàng kiểm tra và chỉnh sửa lại các thông tin dạng chữ bị OCR nhận diện sai (ngoại trừ Số CCCD, Ngày sinh và Họ tên để tránh gian lận).

#### **Module 3: Xác thực sinh trắc học khuôn mặt (Biometric Verification)**
*   **FR-3.1:** Hướng dẫn người dùng thực hiện các thao tác trước camera trước (nhìn thẳng, quay đầu nhẹ, mỉm cười hoặc chớp mắt) để kiểm tra thực thể sống (Liveness Detection).
*   **FR-3.2:** Thực hiện so khớp sinh trắc học giữa ảnh chân dung động thu được và ảnh chân dung trích xuất từ CCCD (Face Matching).
*   **FR-3.3:** Trả về điểm số tin cậy (biometric confidence scores) cho backend xử lý.

#### **Module 4: Tự động phê duyệt & Khởi tạo tài khoản (Core Provisioning Integration)**
*   **FR-4.1:** Tích hợp API kiểm tra danh sách AML/PEP theo thời gian thực.
*   **FR-4.2:** Thực thi bộ quy tắc ra quyết định (Decision Matrix Rule Engine) để phê duyệt tự động.
*   **FR-4.3:** Gọi API Core Banking để tạo mã CIF mới và tạo số tài khoản thanh toán tự động (lựa chọn tài khoản số ngẫu nhiên hoặc số đẹp nếu có cấu hình).
*   **FR-4.4:** Kích hoạt dịch vụ Ngân hàng số (E-Banking) mặc định cho khách hàng.
*   **FR-4.5:** Gửi SMS và Email xác nhận kèm thông tin số tài khoản và hướng dẫn đăng nhập lần đầu cho khách hàng.

#### **Module 5: Vận hành, Hậu kiểm & Báo cáo (Admin & Compliance Portal)**
*   **FR-5.1:** Cung cấp trang quản trị Web Portal dành cho nhân viên hậu kiểm của ngân hàng xem lại các hồ sơ bị chuyển sang luồng hậu kiểm.
*   **FR-5.2:** Hiển thị chi tiết thông tin hồ sơ: Ảnh chụp CCCD, ảnh chân dung thực tế, các thông tin OCR, điểm số đối sánh sinh trắc học và lý do bị nghi vấn.
*   **FR-5.3:** Cho phép Quản trị viên Phê duyệt (Approve) hoặc Từ chối (Reject) hồ sơ lỗi kèm ghi chú lý do.

---

### 5.2. Yêu cầu phi chức năng (Non-Functional Requirements)

#### **NFR-1: Bảo mật và Bảo vệ dữ liệu (Security & Data Privacy)**
*   **NFR-1.1 (Mã hóa dữ liệu):** Toàn bộ dữ liệu truyền tải giữa thiết bị di động của khách hàng và máy chủ phải được mã hóa bằng giao thức HTTPS/TLS 1.3. Dữ liệu nhạy cảm của khách hàng (ảnh CCCD, dữ liệu sinh trắc học khuôn mặt) khi lưu trữ trong cơ sở dữ liệu phải được mã hóa bằng thuật toán AES-256.
*   **NFR-1.2 (Bảo vệ thông tin cá nhân):** Tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân. Hệ thống eKYC Engine không được lưu trữ hình ảnh khuôn mặt lâu hơn thời gian xử lý đối sánh, ngoại trừ việc lưu trữ hồ sơ phục vụ mục đích kiểm toán theo quy định của Ngân hàng Nhà nước.
*   **NFR-1.3 (Phòng chống tấn công):** Có cơ chế ngăn chặn các hình thức giả mạo sinh trắc học như sử dụng ảnh in sẵn, phát video trên màn hình khác, hoặc mặt nạ 3D (Anti-spoofing).

#### **NFR-2: Hiệu năng và Khả năng đáp ứng (Performance & Scalability)**
*   **NFR-2.1 (Thời gian phản hồi):**
    *   Thời gian xử lý OCR trích xuất thông tin giấy tờ: $\le 2.0$ giây.
    *   Thời gian xử lý đối sánh sinh trắc học khuôn mặt và kiểm tra Liveness: $\le 2.5$ giây.
    *   Tổng thời gian từ khi khách hàng hoàn thành quét khuôn mặt đến khi nhận được thông báo mở tài khoản thành công (luồng Happy Path): $\le 10$ giây.
*   **NFR-2.2 (Khả năng chịu tải):** Hệ thống có khả năng phục vụ tối thiểu 500 giao dịch đăng ký eKYC đồng thời (Concurrent Transactions) và có khả năng tự động mở rộng (Auto-scaling) khi lưu lượng tăng đột biến trong các chiến dịch marketing.

#### **NFR-3: Độ tin cậy và Tính sẵn sàng (Reliability & Availability)**
*   **NFR-3.1 (Tính sẵn sàng):** Tỷ lệ hoạt động liên tục của toàn hệ thống (Uptime SLA) đạt tối thiểu $99.9\%$, hỗ trợ vận hành 24/7/365.
*   **NFR-3.2 (Khả năng khôi phục):** Hệ thống phải có giải pháp dự phòng nóng (Hot Standby) tại 2 Data Center độc lập. Thời gian khôi phục thảm họa (RTO) $\le 30$ phút và dữ liệu mất mát tối đa cho phép (RPO) $\le 1$ phút.

#### **NFR-4: Tính tuân thủ (Compliance)**
*   **NFR-4.1:** Đáp ứng hoàn toàn Thông tư 16/2020/TT-NHNN của Ngân hàng Nhà nước Việt Nam về việc hướng dẫn mở và sử dụng tài khoản thanh toán bằng phương thức điện tử.
*   **NFR-4.2:** Giới hạn hạn mức giao dịch đối với tài khoản mở bằng eKYC không quá 100 triệu đồng/tháng/khách hàng cho đến khi thực hiện xác minh danh tính trực tiếp tại quầy hoặc ứng dụng công nghệ xác thực thẻ căn cước công dân gắn chip qua NFC.

---

## 6. DANH SÁCH USER STORIES (AGILE ARTIFACTS)

| ID | Vai trò (As a...) | Mong muốn (I want to...) | Lợi ích (So that...) | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **US-01** | Khách hàng mới | Đăng ký tài khoản bằng Số điện thoại và Email, thực hiện xác thực OTP nhanh chóng. | Bảo mật thông tin liên lạc và đi tiếp vào luồng đăng ký mở tài khoản. | **Given** Tôi đang ở màn hình đăng ký ban đầu.<br>**When** Tôi nhập SĐT "0901234567" hợp lệ và bấm gửi mã.<br>**Then** Hệ thống gửi mã OTP gồm 6 chữ số về SĐT của tôi trong vòng 10 giây và hiển thị màn hình nhập OTP. |
| **US-02** | Khách hàng mới | Chụp ảnh CCCD 2 mặt bằng camera điện thoại để hệ thống tự động điền thông tin. | Không cần phải nhập tay các thông tin cá nhân dài dòng, tránh sai sót. | **Given** Tôi đã xác thực OTP thành công và đang ở màn hình Chụp giấy tờ tùy thân.<br>**When** Tôi chụp ảnh mặt trước và mặt sau CCCD rõ nét, không lóa sáng.<br>**Then** Hệ thống nhận dạng và hiển thị đúng thông tin của tôi (Họ tên, Số CCCD, Ngày sinh...) lên màn hình xác nhận trong vòng 2 giây. |
| **US-03** | Khách hàng mới | Thực hiện quét khuôn mặt theo hướng dẫn trực quan trên ứng dụng di động. | Xác minh danh tính của tôi một cách an toàn và nhanh chóng mà không cần ra quầy giao dịch. | **Given** Tôi đã xác nhận thông tin OCR từ CCCD.<br>**When** Tôi đặt khuôn mặt vào khung hình và thực hiện quay trái/quay phải theo yêu cầu.<br>**Then** Ứng dụng thông báo xác thực khuôn mặt thành công và xử lý bước tiếp theo. |
| **US-04** | Ban Giám đốc Ngân hàng | Hệ thống tự động xét duyệt và cấp số tài khoản thanh toán ngay khi các bước eKYC đạt điểm tin cậy tối đa. | Tối ưu hóa quy trình vận hành với tiêu chuẩn "Zero manual operation", giảm chi phí nhân sự giao dịch viên. | **Given** Khách hàng hoàn thành eKYC với điểm trùng khớp khuôn mặt là 95% và điểm liveness là 98%.<br>**When** Hệ thống kiểm tra đối sánh CSDL danh sách đen trả về kết quả hợp lệ.<br>**Then** Hệ thống tự động tạo mã CIF, số tài khoản thanh toán trên Core Banking mà không cần bất kỳ sự duyệt thủ công nào từ nhân sự ngân hàng. |
| **US-05** | Nhân viên Hậu kiểm | Xem danh sách các hồ sơ eKYC bị nghi ngờ hoặc có điểm số xác thực tiệm cận ngưỡng phê duyệt tự động. | Thực hiện kiểm duyệt thủ công nhằm đảm bảo an toàn phòng chống gian lận cho ngân hàng. | **Given** Hồ sơ của khách hàng Nguyễn Văn A có điểm trùng khớp khuôn mặt là 85% (dưới ngưỡng tự động duyệt 90% nhưng trên ngưỡng từ chối 80%).<br>**When** Tôi đăng nhập vào Web Portal Hậu kiểm.<br>**Then** Tôi nhìn thấy hồ sơ của Nguyễn Văn A trong danh sách chờ duyệt kèm hình ảnh CCCD và ảnh chụp khuôn mặt thực tế để đưa ra quyết định. |

---

## 7. DANH SÁCH USE CASES (USE CASE SPECIFICATIONS)

### 7.1. Danh sách Use Cases tổng quát
1.  **UC-01:** Xác thực OTP qua điện thoại (Verify OTP).
2.  **UC-02:** Trích xuất thông tin giấy tờ tùy thân (Extract Document Info via OCR).
3.  **UC-03:** Xác thực thực thể sống và Đối sánh khuôn mặt (Verify Liveness & Face Match).
4.  **UC-04:** Tự động phê duyệt hồ sơ và Cấp số tài khoản (Auto-Approve & Open Account).
5.  **UC-05:** Hậu kiểm hồ sơ eKYC (Manual Compliance Audit).

---

### 7.2. Đặc tả chi tiết 2 Use Case cốt lõi

#### **USE CASE 03 (UC-03): Xác thực thực thể sống và Đối sánh khuôn mặt**

*   **Tác nhân chính (Primary Actor):** Khách hàng.
*   **Tác nhân hỗ trợ (Supporting Actor):** Hệ thống eKYC Engine.
*   **Tiền điều kiện (Preconditions):** Khách hàng đã hoàn thành chụp ảnh CCCD 2 mặt thành công và hệ thống đã hoàn thành trích xuất dữ liệu OCR.
*   **Tác nhân kích hoạt (Trigger):** Khách hàng bấm nút "Bắt đầu xác thực khuôn mặt" trên màn hình ứng dụng di động.

##### **Luồng xử lý chính (Main Flow - Happy Path):**
1.  Hệ thống hiển thị hướng dẫn quét khuôn mặt (yêu cầu giữ điện thoại ngang tầm mắt, đủ ánh sáng, không đeo kính râm hay khẩu trang).
2.  Khách hàng đưa khuôn mặt vào vòng tròn định dạng trên màn hình camera trước.
3.  Hệ thống tự động kích hoạt camera và yêu cầu khách hàng thực hiện các chuyển động ngẫu nhiên (ví dụ: nhìn thẳng $\rightarrow$ chớp mắt $\rightarrow$ quay sang phải $\rightarrow$ nhìn thẳng).
4.  Hệ thống ghi nhận luồng hình ảnh/video, phân tích và xác nhận khách hàng là thực thể sống (Liveness Score $\ge 95\%$).
5.  Hệ thống eKYC Engine so sánh hình ảnh chân dung vừa chụp được với ảnh chân dung trích xuất từ CCCD của khách hàng.
6.  Hệ thống xác nhận điểm trùng khớp khuôn mặt (Face Matching Score $\ge 90\%$).
7.  Hệ thống lưu trữ tạm thời kết quả xác thực và chuyển tiếp khách hàng sang bước kiểm tra điều kiện phê duyệt.

##### **Luồng ngoại lệ và lựa chọn thay thế (Alternative & Exception Flows):**
*   **Luồng rẽ nhánh 3a: Phát hiện lỗi ánh sáng hoặc sai tư thế**
    *   *3a.1:* Hệ thống phát hiện camera bị rung hoặc thiếu sáng.
    *   *3a.2:* Hệ thống hiển thị cảnh báo hướng dẫn trên màn hình bằng văn bản (ví dụ: "Vui lòng di chuyển ra nơi sáng hơn" hoặc "Giữ máy điện thoại cố định").
    *   *3a.3:* Khách hàng điều chỉnh thiết bị và quay lại bước 3.
*   **Luồng ngoại lệ 4a: Thất bại kiểm tra Liveness (Nghi ngờ giả mạo)**
    *   *4a.1:* Hệ thống phát hiện hình ảnh chuyển động có dấu hiệu giả mạo (sử dụng ảnh in sẵn, video phát lại hoặc mặt nạ).
    *   *4a.2:* Điểm Liveness Score đạt dưới 90%.
    *   *4a.3:* Hệ thống hiển thị thông báo từ chối trực tiếp: "Xác thực khuôn mặt thất bại. Phát hiện dấu hiệu không hợp lệ. Vui lòng thử lại bằng khuôn mặt thật."
    *   *4a.4:* Kết thúc Use Case.
*   **Luồng rẽ nhánh 6a: Điểm so khớp khuôn mặt nằm trong vùng xám (Grey Zone)**
    *   *6a.1:* Hệ thống đối sánh ảnh chân dung và ảnh CCCD có điểm số trùng khớp nằm từ 80% đến dưới 90% (do khách hàng thay đổi kiểu tóc, kính mắt hoặc ảnh CCCD cũ).
    *   *6a.2:* Hệ thống ghi nhận kết quả xác thực kèm cờ đánh dấu "Cần hậu kiểm" (Manual Review required).
    *   *6a.3:* Hệ thống cho phép khách hàng đi tiếp luồng đăng ký nhưng tài khoản sẽ chưa được kích hoạt ngay.

##### **Hậu điều kiện (Postconditions):**
*   Nếu thành công ở luồng chính: Kết quả định danh được xác nhận hợp lệ, sẵn sàng cho luồng cấp tài khoản tự động.
*   Nếu rơi vào vùng xám: Hồ sơ được đánh dấu để chuyển luồng hậu kiểm.

---

#### **USE CASE 04 (UC-04): Tự động phê duyệt hồ sơ và Cấp số tài khoản**

*   **Tác nhân chính (Primary Actor):** Hệ thống Core Banking (CBS).
*   **Tác nhân hỗ trợ (Supporting Actor):** eKYC Engine, Hệ thống AML/PEP.
*   **Tiền điều kiện (Preconditions):** Khách hàng đã hoàn thành tất cả các bước OCR CCCD và xác thực khuôn mặt thành công với điểm số vượt ngưỡng tự động duyệt.
*   **Tác nhân kích hoạt (Trigger):** Khách hàng xác nhận thông tin đăng ký cuối cùng trên giao diện ứng dụng.

##### **Luồng xử lý chính (Main Flow - Happy Path):**
1.  Hệ thống eKYC Engine gửi gói dữ liệu định danh khách hàng hoàn chỉnh (Thông tin cá nhân, ảnh CCCD, ảnh chân dung, Liveness score, Face Match score) sang Rule Engine.
2.  Rule Engine gọi API của hệ thống AML/PEP để kiểm tra xem khách hàng có nằm trong danh sách đen phòng chống rửa tiền hoặc danh sách chính trị gia chịu giám sát đặc biệt hay không.
3.  Hệ thống AML/PEP trả về kết quả: Không nằm trong danh sách đen (Clean status).
4.  Rule Engine xác thực tất cả điểm số đạt yêu cầu tự động duyệt (Liveness $\ge 95\%$, Face Match $\ge 90\%$, OCR hợp lệ).
5.  Rule Engine gửi yêu cầu khởi tạo thông tin sang Hệ thống Core Banking (CBS).
6.  Core Banking tự động thực hiện:
    *   Tạo mã định danh khách hàng duy nhất (CIF - Customer Information File).
    *   Khởi tạo số tài khoản thanh toán mới.
    *   Liên kết số điện thoại khách hàng với tài khoản vừa tạo.
7.  Hệ thống Core Banking gửi thông tin tài khoản thành công về backend của Mobile App.
8.  Hệ thống tự động kích hoạt dịch vụ Ngân hàng điện tử (E-Banking) đi kèm và tạo mật khẩu tạm thời.
9.  Hệ thống gửi SMS và Email chứa thông báo mở tài khoản thành công, số tài khoản và thông tin đăng nhập tạm thời cho khách hàng.
10. Giao diện Mobile App hiển thị màn hình chúc mừng mở tài khoản thành công kèm số tài khoản của khách hàng.

##### **Luồng ngoại lệ và lựa chọn thay thế (Alternative & Exception Flows):**
*   **Luồng rẽ nhánh 3a: Phát hiện nằm trong danh sách đen hoặc danh sách PEP**
    *   *3a.1:* Hệ thống AML/PEP trả về kết quả khách hàng nằm trong danh sách đen (AML match).
    *   *3a.2:* Rule Engine tự động từ chối mở tài khoản trực tuyến ngay lập tức.
    *   *3a.3:* Hệ thống gửi thông báo chung chung lên ứng dụng: "Yêu cầu đăng ký mở tài khoản của bạn chưa thể thực hiện trực tuyến tại thời điểm này. Vui lòng mang CCCD bản gốc đến chi nhánh ABC Bank gần nhất để được hỗ trợ."
    *   *3a.4:* Kết thúc Use Case.
*   **Luồng rẽ nhánh 4a: Hồ sơ thuộc diện cần hậu kiểm (Manual Review)**
    *   *4a.1:* Kết quả phân tích có một hoặc nhiều chỉ số nằm trong vùng xám (ví dụ: Face Match Score = 85%).
    *   *4a.2:* Rule Engine chuyển trạng thái hồ sơ thành "Chờ duyệt thủ công" (Pending Compliance Approval).
    *   *4a.3:* Hệ thống Core Banking chưa được gọi khởi tạo tài khoản.
    *   *4a.4:* Ứng dụng di động thông báo cho khách hàng: "Thông tin đăng ký của bạn đang được hệ thống kiểm duyệt. Chúng tôi sẽ phản hồi kết quả trong vòng 15-30 phút qua SMS/Email."
    *   *4a.5:* Hệ thống đẩy thông tin hồ sơ lên trang quản trị Web Portal dành cho Hậu kiểm viên.

##### **Hậu điều kiện (Postconditions):**
*   Nếu thành công ở luồng chính: Khách hàng nhận được số tài khoản ngân hàng hoạt động và có thể đăng nhập vào ứng dụng ngân hàng số ngay lập tức để giao dịch trong hạn mức.
*   Nếu chuyển hậu kiểm: Hồ sơ được xếp vào hàng đợi xử lý của Hậu kiểm viên.
