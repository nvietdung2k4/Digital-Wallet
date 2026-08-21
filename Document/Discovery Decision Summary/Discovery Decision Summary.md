# Discovery Decision Summary

## Digital Wallet with Transparent Round-Up Investing

**Trạng thái:** Discovery checkpoint trước khi thiết kế sơ đồ  
**Phạm vi:** Portfolio prototype tại Việt Nam — chỉ dữ liệu và số dư mô phỏng  
**Quy ước bằng chứng:** **Fact** = có nguồn hoặc evidence trail đã kiểm tra; **Design implication** = suy luận thiết kế có căn cứ từ fact; **Hypothesis** = giả định cần nghiên cứu người dùng kiểm chứng.

> **Mục đích của tài liệu này.** Đây là memo ra quyết định, không phải một báo cáo nghiên cứu mới. Nó nén Problem Statement/Market Research, Legal & Regulatory, Competitive Analysis và Personas/User Journey Map thành một checkpoint duy nhất: nhóm đã biết gì, đang suy luận gì, chưa biết gì, và có đủ cơ sở để chuyển sang thiết kế prototype hay chưa.

## 1. Quyết định tường minh

> **Decision:** Tiến sang thiết kế **Use Cases, User Flow và BPMN** cho portfolio prototype ngay bây giờ. Prototype sẽ mô phỏng một trải nghiệm round-up investing minh bạch, thay vì vận hành ví điện tử hoặc đầu tư bằng tiền thật. Nhóm chấp nhận rủi ro rằng personas, pain points và hành vi người dùng hiện chưa được nghiên cứu với người dùng thật; các giả định này sẽ được thể hiện là hypothesis, không phải sự thật đã xác minh.

Quyết định này phù hợp vì các ràng buộc pháp lý, phạm vi MVP và cơ hội khác biệt hóa đã đủ rõ để biến thành flow thiết kế. Nó **không** có nghĩa là sản phẩm đã được user-validated, được phép vận hành thương mại, hoặc đã đạt product–market fit.

| Kết quả | Quyết định |
|---|---|
| Bắt đầu vẽ sơ đồ | **Có.** Bắt đầu bằng Use Cases, sau đó User Flow/BPMN cho các luồng MVP. |
| Xây hoặc tích hợp tiền thật | **Không.** Ngoài phạm vi portfolio prototype. |
| Coi persona là kết luận về người dùng thật | **Không.** Đây là proto-persona và cần validation. |
| Tiếp tục research thị trường/pháp lý trước khi vẽ flow | **Không cần thiết ở vòng này.** Chỉ research bổ sung khi flow chạm tới claim hoặc constraint mới. |
| Thứ cần kiểm chứng nếu có thời gian | Hiểu biết về money-state ledger, cảm giác kiểm soát với review gate/cap/pause, và mức độ tin cậy khi partner/rủi ro được hiển thị. |

## 2. Người dùng mục tiêu và vấn đề ưu tiên

### Người dùng mục tiêu

Prototype ưu tiên **người đi làm trẻ đã dùng thanh toán số nhưng chưa có thói quen đầu tư**, đại diện bởi proto-persona **Minh**. Persona phụ là **Hương**, người đã có kỷ luật ngân sách và yêu cầu khả năng đối soát. Hai persona này cùng có một nhu cầu cốt lõi: không chỉ muốn thấy một con số tăng lên, mà phải hiểu được **tiền đang ở đâu, trạng thái gì, có thể dùng/rút ngay không, và ai chịu trách nhiệm ở bước tiếp theo**.[3]

### Vấn đề ưu tiên

> Người dùng muốn bắt đầu từ khoản nhỏ, nhưng sự thiếu rõ ràng về dòng tiền và rủi ro khiến họ không tin tưởng một cơ chế tự động chuyển tiền từ chi tiêu sang đầu tư.

Problem Statement/Market Research ban đầu xác định hai rào cản: cảm giác phải có vốn lớn mới bắt đầu đầu tư, và sự nhầm lẫn giữa **tích lũy** với **đầu tư chịu rủi ro**.[4] Nghiên cứu pháp lý và cạnh tranh làm rõ rằng đối với mô hình kết hợp thanh toán–đầu tư, sự nhầm lẫn này không chỉ là vấn đề truyền thông; nó còn liên quan đến cách phân tách trách nhiệm, trạng thái tiền và thông tin rủi ro.[1] [2]

## 3. Job-to-be-done và Product Hypothesis

### Job-to-be-done chính

> **Khi** tôi chi tiêu hằng ngày nhưng khó tự dành một khoản lớn để bắt đầu đầu tư, **tôi muốn** tự động tích lũy các khoản tiền nhỏ theo rule mà tôi kiểm soát được, **để** tôi có thể bắt đầu một thói quen mà vẫn biết tiền ở đâu, chưa đầu tư hay đã đầu tư, và có thể dừng khi ngân sách thay đổi.

### Product Hypothesis

> Nếu một ứng dụng hiển thị được đường đi của từng khoản tiền từ **giao dịch → round-up → pending pot → giá trị đầu tư mô phỏng**, đồng thời cho người dùng xem công thức, trạng thái, rủi ro, partner giả lập và control như cap/pause/cancel, thì người mới có khả năng hiểu và tin tưởng cơ chế round-up hơn một trải nghiệm chỉ hiển thị tổng số dư hoặc lợi nhuận.

Đây là **hypothesis**, không phải fact. Nó phải được kiểm chứng bằng usability test hoặc phỏng vấn, không thể được xác nhận chỉ bằng desk research.

## 4. Fact, Design Implication và Hypothesis

| Nhóm | Nội dung đã chốt | Hệ quả cho thiết kế / nghiên cứu | Mức độ |
|---|---|---|---|
| Ranh giới pháp lý | Sản phẩm thương mại kết hợp ví/thanh toán và đầu tư không nên được mô tả như một chủ thể tự giữ tiền, tự nhận tiền đầu tư và tự quản lý tài sản. Các vai trò payment và investment cần được phân định. [1] | Prototype phải hiển thị riêng wallet provider và investment partner giả lập; không mô phỏng như một app tự vận hành toàn bộ financial stack. | **Fact → Design implication** |
| Trạng thái tiền | Tiền trong ví, round-up đang chờ và giá trị đầu tư có bản chất, thanh khoản và rủi ro khác nhau. [1] | Không có một số “total available cash” duy nhất. Mỗi trạng thái cần nhãn, giải thích và hành động riêng. | **Fact → Design implication** |
| Phạm vi prototype | Prototype không nhận/chuyển/đầu tư tiền thật, không KYC thật, không liên kết ngân hàng thật, không tư vấn đầu tư cá nhân hóa. [1] | Tất cả flow dùng mock data và phải có nhãn “simulation only”. | **Fact / Scope decision** |
| Bối cảnh cạnh tranh | Trong sáu ứng dụng khảo sát, payment, đầu tư và pháp nhân/giấy phép thường nằm ở các lớp hoặc đơn vị khác nhau; không được suy luận từ thương hiệu app sang phạm vi giấy phép. [2] | Flow cần nói rõ **role** chứ không chỉ nêu logo/brand; thông tin partner phải hiện tại decision moment. | **Fact → Design implication** |
| Cơ hội khác biệt hóa | Các sản phẩm có thể cung cấp payment hoặc investment, nhưng khả năng giải thích, truy vết và đối soát toàn bộ money state là cơ hội định vị của prototype. [2] | Money-state ledger là core experience, không phải màn hình lịch sử phụ. | **Design implication** |
| Người dùng mới | Người mới có thể bị cản trở bởi vốn khởi điểm cảm nhận cao, rủi ro không rõ và cảm giác mất kiểm soát khi tự động hóa. [3] [4] | Set-up phải có ví dụ cụ thể, cap, pause, review gate và disclosure ngắn theo ngữ cảnh. | **Hypothesis có cơ sở** |
| Người dùng cần đối soát | Một số người dùng sẽ đánh giá độ tin cậy bằng khả năng trace một khoản tiền tới giao dịch nguồn, rule và thời điểm chuyển trạng thái. [3] | Ledger cần drill-down, timeline và receipt cho thay đổi rule. | **Hypothesis có cơ sở** |
| Tính hiệu quả của UX | Hiển thị state, partner và rủi ro tại các điểm quyết định sẽ cải thiện hiểu biết/trust và không gây friction quá mức. | Cần test comprehension và perceived control trước khi khẳng định đây là lợi thế UX. | **Hypothesis cần kiểm chứng** |

## 5. Phạm vi MVP được đóng băng để vẽ sơ đồ

### In scope

MVP chỉ tập trung vào chuỗi **Payment → Round-up → Investment → Transparency**. Nó mô phỏng một số dư chi tiêu, tạo round-up từ giao dịch giả lập, đưa khoản round-up vào pending pot, yêu cầu người dùng review trước khi chuyển thành simulated invested value, và cung cấp khả năng xem/đối soát/điều chỉnh rule.[1] [3]  

| Thành phần MVP | Quy tắc cần đóng băng trước khi vẽ flow |
|---|---|
| Transaction simulator | Giao dịch chi tiêu là dữ liệu giả lập có số tiền, thời điểm và rule áp dụng. |
| Round-up rule | Người dùng chọn phương thức làm tròn; flow phải preview bằng ví dụ cụ thể. |
| Cap và pause | Người dùng có thể đặt giới hạn và dừng round-up mới; trạng thái thay đổi có timestamp/receipt. |
| Money-state ledger | Ít nhất phải có `wallet balance`, `transaction posted`, `round-up accrued`, `pending pot`, `ready to invest`, `simulated invested value` và `paused`. |
| Review gate | Pending pot không được trình bày là đã đầu tư. Trước simulated investment, người dùng xem partner giả lập, rủi ro và phí mô phỏng rồi xác nhận. |
| Transparency layer | Mỗi state có mô tả thanh khoản/rủi ro; mỗi entry truy về giao dịch nguồn và round-up formula. |
| Portfolio safeguards | Nhãn simulation only và disclosure ngắn xuất hiện ở các điểm có thể gây hiểu nhầm là tiền thật/đầu tư thật. |

### Out of scope

Không đưa vào flow MVP: nạp/rút tiền thật, liên kết ngân hàng, xác thực danh tính thật, giao dịch hay đặt lệnh thật, lưu ký, tư vấn cá nhân hóa, tối ưu hóa danh mục, margin, thuế, cam kết lợi nhuận, hoặc payment QR thật.[1] [3]

## 6. Những hypothesis phải được bảo vệ khi thiết kế

Các hypothesis sau đây **không được biến thành quy tắc sản phẩm cố định mà không gắn nhãn**. Trong portfolio, chúng nên xuất hiện trong phần “Validation plan” hoặc test script.

| Ưu tiên | Hypothesis cần kiểm chứng | Cách kiểm chứng sau khi có prototype | Dấu hiệu đạt ban đầu |
|---|---|---|---|
| P0 | Người dùng phân biệt đúng pending pot với invested value. | Usability test: yêu cầu mô tả trạng thái của một khoản cụ thể. | Người dùng không gọi invested value là tiền có thể chi tiêu/rút ngay. |
| P0 | Người dùng hiểu công thức round-up và tin rằng hệ thống không tự tính sai. | Yêu cầu tính lại một giao dịch và tìm entry tương ứng trên ledger. | Người dùng truy được giao dịch nguồn và giải thích được khoản round-up. |
| P0 | Review gate và disclosure rủi ro giúp tăng perceived control mà không làm người dùng bỏ flow. | Quan sát completion, câu hỏi hiểu biết và lý do dừng. | Người dùng giải thích được rủi ro/partner mà vẫn hoàn thành review một cách có chủ đích. |
| P1 | Cap, pause và cancel-pending là control đủ quan trọng để người dùng bật round-up. | So sánh mức sẵn sàng kích hoạt có/không có các control. | Người dùng tìm được cách pause trong dưới 15 giây và dự đoán đúng tác động. |
| P1 | Partner card theo ngữ cảnh đáng tin hơn một trang legal riêng. | So sánh task comprehension với disclosure ở review screen và chỉ ở legal page. | Người dùng nêu được ai là wallet provider và investment partner giả lập. |

## 7. Handoff cho Use Cases, User Flow và BPMN

Bước kế tiếp là mô tả **use cases trước**, sau đó vẽ User Flow/BPMN. Đây là thứ tự để tránh biến một journey ở cấp trải nghiệm thành một sơ đồ nghiệp vụ chứa các action mơ hồ.

| Thứ tự | Artifact kế tiếp | Mục đích | Đầu vào đã sẵn sàng |
|---|---|---|---|
| 1 | Use Case Catalogue | Khóa actor, trigger, precondition, happy path, exception và outcome của từng năng lực MVP. | Scope MVP, persona, ledger state và controls trong tài liệu này. |
| 2 | User Flow | Thể hiện màn hình/quyết định người dùng trong từng journey. | Journey của Minh, design responses và validation signals. |
| 3 | BPMN / Process Flow | Thể hiện event, state transition, responsibility lane và exception logic. | Use cases đã chốt; kiến trúc prototype tách payment layer và investment layer giả lập. |
| 4 | BRD / User Stories | Chuyển flow thành business rule và requirement có acceptance criteria. | Quyết định state, control, disclosure và exception trong BPMN. |

### Use cases cần vẽ đầu tiên

1. **Configure round-up rule:** Người dùng chọn phương thức làm tròn, đặt cap và chấp thuận rule mô phỏng.
2. **Generate a round-up from a simulated transaction:** Giao dịch giả lập được ghi nhận, công thức round-up hiển thị, ledger tạo entry `round-up accrued`.
3. **Review pending pot and simulate investment:** Người dùng kiểm tra pending pot, xem partner/rủi ro/phí mô phỏng, rồi xác nhận hoặc hủy.
4. **Trace an invested entry:** Người dùng mở một simulated invested value và truy ngược tới pending pot, round-up và giao dịch nguồn.
5. **Pause or amend the rule:** Người dùng pause, đổi cap hoặc tắt rule; hệ thống xác nhận phạm vi tác động và không tạo round-up mới sau thời điểm áp dụng.

## 8. Tiêu chí hoàn thành Discovery và giới hạn kết luận

Discovery được xem là **đủ để thiết kế portfolio prototype có kiểm soát** vì team đã có ranh giới pháp lý, khung cạnh tranh, phạm vi sản phẩm, money-state model, proto-personas, journey và giả định validation được ghi nhận. Discovery **chưa đủ** để kết luận nhu cầu thị trường, mức sẵn sàng trả tiền, hành vi thật, hoặc tính khả thi của sản phẩm thương mại.

> **Thông điệp portfolio nên dùng:** “The prototype explores whether transparent money-state tracking and explicit controls can help a first-time investor understand a round-up investment journey. It does not claim to validate demand, operate real money, or provide regulated investment services.”

## References

[1]: ./digital_wallet_legal_regulatory_considerations.md "Legal & Regulatory Considerations"
[2]: ./competitive_analysis_6_apps_vi.md "Phân tích Cạnh tranh — Ứng dụng FinTech tại Việt Nam"
[3]: ./personas_user_journey_map_vi.md "Personas & User Journey Map"
[4]: ./upload/pasted_content_2.txt "Hội thoại tổng hợp Problem Statement/Market Research gốc"
