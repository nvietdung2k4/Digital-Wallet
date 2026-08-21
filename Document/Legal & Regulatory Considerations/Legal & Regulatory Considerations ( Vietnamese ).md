# Legal & Regulatory Considerations

> **Mục đích và giới hạn.** Phần này đánh giá các ràng buộc pháp lý có liên quan ở cấp độ thiết kế sản phẩm cho case study **Digital Wallet with Transparent Round-Up Investing** tại Việt Nam. Đây không phải tư vấn pháp lý, không xác nhận giấy phép của bất kỳ doanh nghiệp nào và không phải phương án triển khai tiền thật. Mọi triển khai thương mại phải được rà soát bởi luật sư Việt Nam, các đối tác được cấp phép và cơ quan quản lý có thẩm quyền.

## 1. Kết luận thiết kế

Đề xuất sản phẩm nằm tại giao điểm của **thanh toán** và **đầu tư**. Vì vậy, một sản phẩm thương mại không nên được thiết kế như một ứng dụng tự đứng tên giữ tiền ví, gom tiền của người dùng rồi tự chọn hoặc quản lý khoản đầu tư. Trong case study này, cách tiếp cận an toàn và trung thực nhất là mô phỏng toàn bộ dòng tiền và hiệu suất đầu tư; không nhận tiền thật, không thực hiện KYC thật, không mở ví thật, không chuyển lệnh đầu tư và không lưu ký tài sản.

Nếu được phát triển thành sản phẩm thật, mô hình cần phân định rõ ít nhất hai vai trò: bên cung ứng phần thanh toán và bên cung ứng/thi hành phần đầu tư. Người dùng phải thấy được mình đang ký với ai, tiền đang ở trạng thái nào và bên nào chịu trách nhiệm tại từng bước. Đây là nền tảng cho định vị “transparent” của sản phẩm, thay vì chỉ là một tính năng giao diện.

| Hạng mục | Kết luận cho portfolio prototype | Hàm ý nếu triển khai thương mại |
|---|---|---|
| Số dư ví và giao dịch chi tiêu | Chỉ dùng dữ liệu mô phỏng; không có nạp/rút/chuyển tiền thật. | Chỉ vận hành thông qua ngân hàng, chi nhánh ngân hàng nước ngoài hoặc tổ chức cung ứng dịch vụ trung gian thanh toán có giấy phép phù hợp. |
| Khoản round-up | Là một bút toán mô phỏng, có thể bật/tắt và giải thích được. | Cần có cấu trúc luồng tiền, sự chấp thuận và hợp đồng được rà soát riêng; không coi đây là quyền tự động trích tiền không giới hạn. |
| “Investment pot” | Là số dư mô phỏng, tách biệt trực quan với số dư ví. | Cần xác định rõ công cụ đầu tư, đối tác được phép, chủ thể ký hợp đồng, cơ chế nhận lệnh và lưu ký. |
| Hiệu suất đầu tư | Dùng dữ liệu giả lập, được gắn nhãn rõ là simulation. | Không được thể hiện lợi suất như cam kết; cần công bố rủi ro, phí, điều kiện và chứng từ từ cấu trúc đầu tư thực tế. |

## 2. Phạm vi pháp lý của lớp ví điện tử và thanh toán

Nghị định 52/2024/NĐ-CP về thanh toán không dùng tiền mặt có hiệu lực từ ngày 01/7/2024. Nghị định định nghĩa dịch vụ ví điện tử là dịch vụ nạp tiền vào ví, rút tiền khỏi ví và thực hiện giao dịch thanh toán; đồng thời xác định tổ chức cung ứng dịch vụ trung gian thanh toán là tổ chức không phải ngân hàng hoặc chi nhánh ngân hàng nước ngoài được Ngân hàng Nhà nước Việt Nam cấp giấy phép hoạt động cung ứng dịch vụ trung gian thanh toán.[1]

Đối với dịch vụ ví điện tử do tổ chức trung gian thanh toán cung ứng, tổng số dư tại các tài khoản bảo đảm thanh toán phải không thấp hơn tổng số dư của toàn bộ ví đã phát hành. Việc sử dụng dịch vụ cũng bị ràng buộc với ví đã liên kết với tài khoản thanh toán hoặc thẻ ghi nợ của chính khách hàng.[1] Thông tư 40/2024/TT-NHNN tiếp tục yêu cầu tài khoản bảo đảm thanh toán cho ví điện tử phải được tách biệt với tài khoản bảo đảm cho dịch vụ thu hộ, chi hộ và với các tài khoản thanh toán khác.[2]

Nghị định 52/2024/NĐ-CP còn đặt ra ngưỡng vốn điều lệ thực góp hoặc vốn được cấp tối thiểu **50 tỷ đồng** đối với dịch vụ ví điện tử, hỗ trợ thu hộ/chi hộ và cổng thanh toán điện tử, bên cạnh điều kiện về đề án, nhân sự, kỹ thuật và an toàn hệ thống.[1] Chi tiết này cho thấy case study không nên mô tả một startup mới như thể có thể tự vận hành ví điện tử bằng dữ liệu người dùng thật mà không có đối tác và cơ sở pháp lý phù hợp.

> **Hàm ý UX:** Trong prototype, các thuật ngữ “wallet balance”, “round-up pot” và “invested amount” phải có trạng thái riêng. Người dùng không được hiểu nhầm rằng mọi số dư hiển thị đều là tiền gửi ngân hàng, cũng không được hiểu rằng phần “invested” luôn có tính thanh khoản hoặc được bảo toàn vốn.

## 3. Phạm vi pháp lý của lớp đầu tư

Luật Chứng khoán 2019 điều chỉnh hoạt động chứng khoán và thị trường chứng khoán. Luật định nghĩa kinh doanh chứng khoán bao gồm, trong phạm vi luật, các nghiệp vụ môi giới, tự doanh, bảo lãnh phát hành, tư vấn đầu tư, quản lý quỹ đầu tư chứng khoán và quản lý danh mục đầu tư chứng khoán; quản lý danh mục là hoạt động quản lý theo ủy thác của từng nhà đầu tư.[3]

Do đó, một luồng sản phẩm có các yếu tố như nhận tiền để đầu tư, đứng giữa nhà đầu tư và tài sản, chọn sản phẩm đầu tư, quản lý danh mục theo ủy thác hoặc hứa hẹn lợi nhuận có thể chạm tới các hoạt động chịu điều chỉnh. Việc một mô hình cụ thể có thuộc trường hợp nào hay không phụ thuộc vào hợp đồng, dòng tiền, loại tài sản, thông điệp quảng cáo và cách vận hành thực tế; phần này không đưa ra kết luận pháp lý cho bất kỳ mô hình nào.

Rủi ro này không chỉ mang tính lý thuyết. Ngày 05/10/2022, Ủy ban Chứng khoán Nhà nước đã công bố khuyến cáo về hoạt động cung cấp dịch vụ chứng khoán trên không gian mạng khi chưa được cấp phép.[4] Các bài tường thuật cùng thời điểm cho biết khuyến cáo đề cập đến dấu hiệu huy động vốn theo hợp đồng hợp tác kinh doanh và hoạt động quản lý quỹ hoặc danh mục chứng khoán không được cấp phép, quản lý, giám sát theo quy định; nhà đầu tư được khuyến nghị thận trọng.[5] Đây là **cảnh báo lịch sử về loại hình hoạt động**, không phải kết luận về tình trạng giấy phép hiện tại của bất kỳ nền tảng nào được nêu trong các bài báo.

Vì lý do đó, hướng thiết kế phù hợp cho phiên bản thương mại là: lớp ứng dụng chỉ có thể đóng vai trò giao diện/kết nối trong phạm vi được tư vấn là hợp pháp, còn việc cung ứng sản phẩm đầu tư, nhận và thực hiện lệnh, quản lý tài sản hay lưu ký phải được thực hiện bởi chủ thể có thẩm quyền và giấy phép phù hợp. Danh tính của các chủ thể này phải hiện rõ trước khi người dùng kích hoạt tính năng.

## 4. Nguyên tắc kiến trúc và minh bạch dòng tiền

Dù chọn sản phẩm đầu tư nào trong tương lai, người dùng cần có thể phân biệt ba loại giá trị: **tiền trong ví**, **tiền round-up đang chờ xử lý** và **giá trị khoản đầu tư**. Ba giá trị này không được gộp thành một con số “total balance”, vì chúng có bản chất, mức độ thanh khoản và rủi ro khác nhau.

| Điểm kiểm soát | Cách thể hiện trong prototype | Yêu cầu cần xác minh trước khi vận hành thật |
|---|---|---|
| Sự chấp thuận của người dùng | Màn hình bật/tắt round-up, mô phỏng mức làm tròn và giới hạn chi tiêu. | Cơ chế đồng ý, sửa đổi và rút lại đồng ý; quy định về ủy quyền thanh toán và điều khoản dịch vụ. |
| Trạng thái dòng tiền | Các bước “round-up accrued”, “ready to invest”, “simulated investment” hiển thị theo thời gian. | Chủ thể giữ tiền ở mỗi bước, thời điểm chuyển tiền, khả năng hoàn/hủy và bằng chứng đối soát. |
| Chủ thể chịu trách nhiệm | Nhãn giả lập cho wallet provider và investment partner. | Tên pháp nhân, giấy phép/đăng ký liên quan, hợp đồng và kênh hỗ trợ/khiếu nại. |
| Rủi ro và phí | Cảnh báo rằng giá trị mô phỏng có thể tăng hoặc giảm; không cam kết lợi suất. | Công bố trước giao dịch về phí, rủi ro, thanh khoản, xung đột lợi ích, thuế và điều kiện rút vốn. |
| Tài sản khách hàng | Không có tài sản thật trong prototype. | Cơ chế tách bạch, lưu ký, đối soát và sao kê phải được xác định trong cấu trúc pháp lý–vận hành. |

Một user flow minh bạch nên để người dùng nhìn thấy: **(1)** giao dịch chi tiêu đã phát sinh, **(2)** phần round-up được tính như thế nào, **(3)** tiền chỉ đang được dành riêng hay đã được chuyển đi, **(4)** khoản đầu tư được thực hiện với pháp nhân nào, và **(5)** kết quả đầu tư khác với tiền mặt vì có thể tăng hoặc giảm. Trạng thái “pending” không được trình bày như “invested”, và “invested value” không được trình bày như tiền có thể rút ngay.

## 5. Các rủi ro cần đưa vào design brief

| Rủi ro | Tác động sản phẩm | Biện pháp trong prototype | Điều kiện trước khi go-live |
|---|---|---|---|
| Vượt phạm vi giấy phép thanh toán | Mô tả sai hoặc vận hành như một ví điện tử thật. | Không nhận, giữ hay chuyển tiền thật; dùng nhãn “demo data”. | Xác nhận mô hình, giấy phép và vai trò từng đối tác với tư vấn pháp lý. |
| Nhầm lẫn giữa tích lũy và đầu tư | Người dùng tưởng khoản đầu tư được bảo toàn hoặc rút ngay. | Tách ba số dư; thêm cảnh báo rủi ro trước màn hình đầu tư. | Công bố đầy đủ đặc tính sản phẩm, rủi ro, thanh khoản và phí. |
| Mơ hồ về bên ký hợp đồng | Người dùng không biết ai nhận tiền hoặc chịu trách nhiệm. | Hiển thị pháp nhân giả lập, kèm chú thích đây là prototype. | Công bố pháp nhân, hợp đồng, đầu mối hỗ trợ, quy trình khiếu nại và cơ chế bảo vệ tài sản. |
| Hoạt động đầu tư ngoài phạm vi được phép | Ứng dụng bị hiểu là huy động vốn hoặc quản lý danh mục. | Không cho đầu tư thật, không đưa khuyến nghị cá nhân hóa, không quảng cáo lợi suất. | Đánh giá pháp lý đối với toàn bộ hợp đồng, thông điệp, dòng tiền và đối tác đầu tư. |
| KYC/AML và dữ liệu cá nhân | Thu thập thông tin nhạy cảm hoặc cho phép giao dịch mà không có kiểm soát cần thiết. | Dùng hồ sơ mẫu, không lưu thông tin định danh thật. | Rà soát riêng về KYC/AML, bảo vệ dữ liệu cá nhân, an ninh thông tin và xử lý sự cố. |

## 6. Phạm vi đã loại trừ khỏi prototype

Để tránh mô phỏng sai một dịch vụ tài chính đang hoạt động, phiên bản portfolio này loại trừ hoàn toàn việc nạp/rút tiền thật, liên kết ngân hàng, quét giấy tờ tùy thân, lưu trữ dữ liệu KYC, tư vấn đầu tư cá nhân hóa, giao dịch chứng khoán hoặc chứng chỉ quỹ, nhận lệnh, quản lý tài sản, lưu ký, tính thuế và cam kết lợi nhuận. Dữ liệu giao dịch, số dư, phí và hiệu suất đầu tư chỉ là dữ liệu mẫu phục vụ trình bày UX.

Mọi màn hình liên quan đến đầu tư cần có thông báo ngắn và dễ thấy: **“Portfolio prototype — simulated balances and performance only. No real money is stored, transferred, or invested.”** Bản tiếng Việt tương ứng là: **“Đây là prototype portfolio. Số dư và hiệu suất chỉ là mô phỏng; ứng dụng không lưu giữ, chuyển hoặc đầu tư tiền thật.”**

## 7. Hệ quả cho Competitive Analysis ở bước kế tiếp

Phần legal này không được dùng để suy diễn rằng đối thủ nào “hợp pháp” hoặc “không hợp pháp”. Khi thực hiện Competitive Analysis, mỗi đối thủ cần được đánh giá theo cùng một bộ câu hỏi có nguồn dẫn: đơn vị cung ứng dịch vụ là pháp nhân nào; họ cung cấp payment, investment hay chỉ đóng vai trò kết nối; giấy phép/đăng ký nào được công bố từ nguồn trực tiếp; tiền được giữ ở đâu; tài sản được lưu ký bởi ai; người dùng ký hợp đồng với ai; và phí, rủi ro, giới hạn được công bố thế nào. Tình trạng giấy phép phải được kiểm tra theo thời điểm nghiên cứu từ cơ quan quản lý hoặc hồ sơ pháp nhân, không suy đoán từ thiết kế giao diện hay bài báo cũ.

## References

[1]: https://vanban.chinhphu.vn/?pageid=27160&docid=210262 "Nghị định 52/2024/NĐ-CP ngày 15/05/2024 của Chính phủ: Quy định về thanh toán không dùng tiền mặt"
[2]: https://congbao.chinhphu.vn/van-ban/thong-tu-so-40-2024-tt-nhnn-42371.htm "Thông tư 40/2024/TT-NHNN ngày 17/07/2024: Quy định về hoạt động cung ứng dịch vụ trung gian thanh toán"
[3]: https://thuvienphapluat.vn/van-ban/Chung-khoan/Luat-Chung-khoan-nam-2019-399763.aspx "Luật Chứng khoán số 54/2019/QH14"
[4]: https://www.ssc.gov.vn/webcenter/portal/ubck/pages_r/l/chitit?dDocName=APPSSCGOVVN162150163 "UBCKNN khuyến cáo nhà đầu tư về hoạt động cung cấp dịch vụ về chứng khoán trên không gian mạng khi chưa được UBCKNN cấp phép"
[5]: https://www.tinnhanhchungkhoan.vn/ubck-canh-bao-cac-ung-dung-dau-tu-nha-dau-tu-can-lam-gi-post307245.html "UBCK cảnh báo các ứng dụng đầu tư: Nhà đầu tư cần làm gì?" — Báo Đầu tư Chứng khoán, 06/10/2022
