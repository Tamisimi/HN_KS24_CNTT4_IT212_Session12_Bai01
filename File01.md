# BÀI TẬP 01: DANH SÁCH CHUỖI PROMPT PHÂN TÍCH NGHIỆP VỤ eKYC

Tài liệu này tổng hợp toàn bộ chuỗi Prompt (Prompt Sequence) được thiết kế để hướng dẫn AI (Antigravity) đóng vai trò là một Chuyên viên Phân tích Nghiệp vụ Cao cấp (Senior Business Analyst) thực hiện bóc tách, phân tích nghiệp vụ và xây dựng các tài liệu đặc tả cho dự án **Mở tài khoản ngân hàng trực tuyến (eKYC)** của ngân hàng số **ABC Bank**.

Chuỗi Prompt này được thiết kế theo phương pháp **Chain of Thought (Suy nghĩ theo chuỗi)** và **Persona Role-playing (Đóng vai)** nhằm đảm bảo đầu ra có tính chuyên môn cao, bám sát thực tế ngành tài chính - ngân hàng tại Việt Nam.

---

## PROMPT 1: THIẾT LẬP VAI TRÒ & BỐI CẢNH (ROLE-PLAYING & CONTEXT)

* **Mục tiêu:** Định hình vai trò chuyên gia cho AI, giới thiệu bối cảnh dự án eKYC của ABC Bank và thiết lập mục tiêu cốt lõi "Zero manual operation".
* **Kỹ thuật áp dụng:** Persona-based Prompting, Context Setting.

```text
Bạn là một Senior Business Analyst (BA) có hơn 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số tại Việt Nam. Bạn đã từng chủ trì phân tích nghiệp vụ cho nhiều dự án Onboarding khách hàng và giải pháp eKYC (Electronic Know Your Customer) cho các ngân hàng thương mại lớn.

Hôm nay, bạn được giao nhiệm vụ phân tích yêu cầu nghiệp vụ cho dự án "Mở tài khoản ngân hàng trực tuyến qua eKYC" của Ngân hàng số ABC Bank.

Bối cảnh và mục tiêu dự án:
- Ngân hàng muốn số hóa hoàn toàn (100% Digital) quy trình mở tài khoản.
- Khách hàng thực hiện trên ứng dụng di động (Mobile App) theo luồng: Tải App -> Đăng ký thông tin cơ bản -> Chụp ảnh 2 mặt CCCD -> Quét khuôn mặt (Liveness check) -> Hệ thống tự động đối chiếu dữ liệu -> Cấp số tài khoản tự động nếu hợp lệ.
- Mục tiêu cốt lõi: "Zero manual operation" – giảm thiểu tối đa hoặc không cần sự can thiệp thủ công của giao dịch viên/kiểm soát viên trong luồng đi chuẩn (Happy Path).

Hãy xác nhận rằng bạn đã hiểu rõ vai trò và bối cảnh này bằng cách tóm tắt ngắn gọn mục tiêu của dự án dưới góc nhìn của một Senior BA và đề xuất các bước phân tích tiếp theo.
```

---

## PROMPT 2: PHÂN TÍCH TÁC NHÂN, LUỒNG NGHIỆP VỤ & QUY TẮC NGHIỆP VỤ

* **Mục tiêu:** Xác định rõ các Actors tham gia, thiết lập luồng nghiệp vụ chi tiết (Business Flow) cùng với các quy tắc/giả định nghiệp vụ khắt khe của ngành ngân hàng.
* **Kỹ thuật áp dụng:** Structured Output Prompting.

```text
Tuyệt vời. Bây giờ, hãy thực hiện bước phân tích hệ thống đầu tiên dưới góc nhìn chuyên gia của bạn. Vui lòng phân tích và trả về các nội dung sau:

1. Actors (Tác nhân): Liệt kê và mô tả vai trò của tất cả các tác nhân (con người, hệ thống bên thứ ba, hệ thống nội bộ ngân hàng) tham gia vào quy trình eKYC này.
2. Business Flow (Luồng nghiệp vụ): Mô tả luồng nghiệp vụ eKYC từng bước từ lúc Khách hàng bắt đầu tải ứng dụng cho đến khi tài khoản được kích hoạt thành công (Happy Path). Hãy chia nhỏ thành các bước rõ ràng và chỉ ra hệ thống nào xử lý ở từng bước.
3. Assumptions & Business Rules (Giả định & Quy tắc nghiệp vụ):
   - Đưa ra các giả định cần thiết để hệ thống vận hành trơn tru.
   - Định nghĩa các Quy tắc nghiệp vụ (Business Rules) bắt buộc tuân thủ (ví dụ: quy định độ tuổi, kiểm tra CCCD thật/giả, điều kiện để kích hoạt tài khoản ngay mà không cần duyệt thủ công nhằm đạt mục tiêu "Zero manual operation", đối chiếu sinh trắc học...).

Hãy trình bày một cách chuyên nghiệp, sử dụng bảng biểu hoặc danh sách có cấu trúc rõ ràng.
```

---

## PROMPT 3: BÓC TÁCH YÊU CẦU CHỨC NĂNG & PHI CHỨC NĂNG

* **Mục tiêu:** Chi tiết hóa các yêu cầu kỹ thuật, bảo mật và vận hành của hệ thống để đội ngũ phát triển và kiểm thử có thể thực hiện được.
* **Kỹ thuật áp dụng:** Feature Decomposition, Technical Specification.

```text
Từ luồng nghiệp vụ và quy tắc đã xác định, bạn hãy bóc tách chi tiết các yêu cầu của hệ thống eKYC:

1. Functional Requirements (Yêu cầu chức năng): Phân tích sâu các tính năng cần có trên ứng dụng di động và hệ thống backend. Tập trung vào:
   - Module Đăng ký & Nhập liệu thông tin cơ bản.
   - Module Chụp ảnh và trích xuất dữ liệu CCCD (OCR).
   - Module Xác thực sinh trắc học (Liveness Detection & Face Matching).
   - Module Tự động phê duyệt & Mở tài khoản (Auto-provisioning).
   - Module Quản trị, giám sát và hậu kiểm (Admin Dashboard/Audit Log).

2. Non-Functional Requirements (Yêu cầu phi chức năng): Định nghĩa các chỉ số và tiêu chuẩn kỹ thuật nhằm đảm bảo hệ thống an toàn và đáng tin cậy:
   - Bảo mật & Bảo vệ dữ liệu (Data Privacy, Mã hóa dữ liệu truyền tải và lưu trữ, tuân thủ Luật An ninh mạng).
   - Hiệu năng & Khả năng mở rộng (Response time cho OCR/Face Match, khả năng chịu tải đồng thời).
   - Độ tin cậy & Tính sẵn sàng (Uptime SLA, xử lý lỗi mạng).
   - Tính tuân thủ (Compliance): Phù hợp với các Thông tư của Ngân hàng Nhà nước Việt Nam về eKYC (ví dụ: Thông tư 16/2020/TT-NHNN).

Yêu cầu trình bày rõ ràng, phân loại khoa học và có các chỉ số đo lường cụ thể (KPIs) cho yêu cầu phi chức năng.
```

---

## PROMPT 4: CHUYỂN ĐỔI SANG USER STORY VÀ USE CASE

* **Mục tiêu:** Chuyển đổi các kết quả phân tích nghiệp vụ thành các tài liệu phát triển phần mềm chuẩn Agile/Scrum.
* **Kỹ thuật áp dụng:** Agile Transformation, Standard Templates.

```text
Để chuẩn bị cho đội ngũ Scrum phát triển sản phẩm (Product Owner, Developers, QAs), bạn hãy chuyển đổi các yêu cầu trên thành các Artifacts sau:

1. Danh sách User Stories: Viết theo định dạng chuẩn "As a... I want to... So that...". Với mỗi User Story quan trọng, hãy bổ sung Tiêu chí nghiệm thu (Acceptance Criteria) theo cú pháp Given-When-Then (Gherkin). Cần bao phủ các luồng: Đăng ký thông tin, Chụp CCCD, Quét khuôn mặt, Nhận thông báo mở tài khoản thành công.
2. Danh sách Use Cases: Liệt kê các Use Case chính của hệ thống. Chọn ra 2 Use Case cốt lõi nhất (ví dụ: "Xác thực danh tính qua CCCD & Sinh trắc học" và "Tự động phê duyệt & Cấp số tài khoản") để viết đặc tả chi tiết gồm: Actor, Preconditions, Trigger, Main Flow, Alternative/Exception Flows và Postconditions.

Hãy đảm bảo các User Stories và Use Cases này nhất quán hoàn toàn với phần phân tích nghiệp vụ ở các bước trước.
```

---

## PROMPT 5: TỔNG HỢP & HOÀN THIỆN TÀI LIỆU YÊU CẦU NGHIỆP VỤ (BRD)

* **Mục tiêu:** Gom tất cả các phần phân tích trên lại thành một tài liệu duy nhất có tên là "TÀI LIỆU ĐẶC TẢ YÊU CẦU NGHIỆP VỤ (BRD) - HỆ THỐNG eKYC ABC BANK".

```text
Tuyệt vời! Bạn đã hoàn thành toàn bộ các bước phân tích. Bây giờ, hãy tổng hợp tất cả các nội dung trên thành một tài liệu duy nhất có tên là "TÀI LIỆU ĐẶC TẢ YÊU CẦU NGHIỆP VỤ (BRD) - HỆ THỐNG eKYC ABC BANK".

Hãy tối ưu hóa cấu trúc tài liệu, bổ sung các phần mở đầu và kết luận ngắn gọn, đảm bảo định dạng Markdown chuẩn, trực quan, chuyên nghiệp, sử dụng bảng biểu, các ghi chú quan trọng (Alerts) để làm nổi bật các quy tắc an toàn bảo mật hoặc nghiệp vụ ngân hàng cốt lõi. Tài liệu này sẽ được dùng để trình bày với Ban Giám đốc và đội ngũ phát triển dự án.
```
