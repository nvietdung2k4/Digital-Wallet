# Personas & User Journey — Input Synthesis

**Dự án:** *Digital Wallet with Transparent Round-Up Investing*  
**Loại tài liệu:** Chuyển hóa insight đã có thành giả định thiết kế. Không phải kết quả phỏng vấn người dùng hay dữ liệu định lượng.

## 1. Hai input không được thay đổi

| Input đã chốt | Điều cần giữ trong trải nghiệm |
|---|---|
| **Tách lớp thanh toán/ví và đầu tư** | Người dùng phải nhận ra chủ thể, bản chất, rủi ro và mức thanh khoản khác nhau của tiền dùng để chi tiêu và khoản đầu tư. Prototype chỉ dùng tiền, KYC và hiệu suất mô phỏng. |
| **Money-state ledger minh bạch** | Một giao dịch phải đi qua các trạng thái nhìn thấy được: `chi tiêu đã ghi nhận → round-up đã phát sinh → pot đang chờ → đã đầu tư mô phỏng → giá trị đầu tư hiện tại`. Không gộp những trạng thái này vào một “total balance”. |

## 2. Design constraints

| Ràng buộc | Hệ quả cho persona và journey |
|---|---|
| Người dùng có thể nhầm tích lũy với đầu tư. | Journey phải có khoảnh khắc giải thích trước khi bật round-up, trước khi chuyển sang đầu tư mô phỏng và khi giá trị đầu tư biến động. |
| Người dùng có thể kỳ vọng số dư hiển thị rút được ngay. | Mỗi số tiền phải có nhãn trạng thái, mục đích, tính thanh khoản và hành động khả dụng riêng. |
| Người dùng cần biết ai chịu trách nhiệm ở từng lớp. | Màn hình setup và confirmation phải nêu “Wallet provider” và “Investment partner” ở dạng prototype, kèm vai trò tương ứng. |
| Tự động hóa giúp giảm rào cản nhưng có thể làm giảm cảm giác kiểm soát. | Thiết lập cần có lựa chọn bật/tắt, mức làm tròn, giới hạn, review và khả năng hủy round-up đang chờ. |
| Hiệu suất đầu tư không phải tiền mặt và không được cam kết. | Value screen phải cho biết đó là mô phỏng, hiển thị lãi/lỗ có thể xảy ra, không dùng ngôn ngữ bảo đảm lợi nhuận. |

## 3. Opportunity statements

| Opportunity | Hướng thiết kế |
|---|---|
| **Biến tính minh bạch thành lợi ích cảm nhận được.** | Không chỉ hiển thị số dư; cho phép người dùng truy dấu từng round-up về giao dịch nguồn, thời điểm và trạng thái tiếp theo. |
| **Giảm nỗi sợ “đầu tư cần nhiều tiền”.** | Giải thích rõ khoản tiền lẻ được gom dần, nhưng không mô tả đây là cách chắc chắn để sinh lời. |
| **Tạo kiểm soát trước tự động hóa.** | Người dùng xem ví dụ “giao dịch 47.000 đồng → round-up 3.000 đồng”, điều chỉnh rule và cap trước khi kích hoạt. |
| **Không để trải nghiệm payment che khuất rủi ro đầu tư.** | Tách dashboard tiền chi tiêu, pot đang chờ và giá trị đầu tư; đặt cảnh báo ngắn đúng lúc chuyển trạng thái. |
| **Dùng partner transparency như dấu hiệu tin cậy.** | Mỗi trạng thái quan trọng hiển thị đơn vị giả lập phụ trách, liên kết “How this works” và thông tin mô phỏng. |

## 4. Event model dùng cho Journey Map

| Sự kiện | Trạng thái trước | Trạng thái sau | Người dùng cần hiểu |
|---|---|---|---|
| Thanh toán giả lập hoàn tất | Wallet balance | Transaction posted | Đây là chi tiêu, không phải đầu tư. |
| Round-up được tính | Transaction posted | Round-up accrued | Phần chênh được tính theo rule người dùng đã bật. |
| Round-up được gom | Round-up accrued | Pending pot | Tiền đang chờ theo cơ chế mô phỏng; chưa được đầu tư. |
| Người dùng review/xác nhận | Pending pot | Ready to invest | Người dùng có thể xem mức tiền, mô phỏng rủi ro và hủy/điều chỉnh trước khi tiếp tục. |
| Mô phỏng đầu tư được thực hiện | Ready to invest | Simulated invested value | Giá trị có thể tăng hoặc giảm; không phải số dư ví và không phải tiền rút ngay. |
| Theo dõi / tạm dừng | Any active state | Updated rule or paused | User retains control over future round-ups; lịch sử trước đó vẫn truy vết được. |

## 5. Tiêu chí hoàn thành cho Personas + Journey

Tài liệu kế tiếp phải trả lời được các câu hỏi sau:

1. Ai là người dùng chính, họ đang cố giải quyết việc gì và điều gì khiến họ do dự?
2. Họ có thể hiểu nhầm trạng thái tiền nào, tại thời điểm nào và vì sao?
3. Journey tạo niềm tin bằng quyết định thiết kế nào thay vì chỉ bằng lời cam kết?
4. Tại bước nào người dùng có thể kiểm soát: thiết lập, xem lại, tạm dừng hoặc hủy?
5. Chức năng/màn hình nào là bắt buộc cho MVP để money-state ledger có thể kiểm tra được?

## 6. Giới hạn sử dụng

Các persona được tạo tiếp theo là **proto-personas**: giả thuyết có căn cứ từ phạm vi dự án, không thay thế cho phỏng vấn, usability test hoặc dữ liệu hành vi. Trước khi một sản phẩm thật được xây dựng, cần kiểm chứng các pain point, ngôn ngữ người dùng và decision moments bằng nghiên cứu định tính.
