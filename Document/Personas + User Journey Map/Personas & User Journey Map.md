# Personas & User Journey Map

## Digital Wallet with Transparent Round-Up Investing

**Loại tài liệu:** Product-design brief cho portfolio prototype.  
**Trạng thái:** Proto-personas và hành trình giả định; cần kiểm chứng bằng nghiên cứu người dùng trước khi phát triển sản phẩm thật.

> **Nguyên tắc thiết kế:** Ứng dụng không được dùng một tổng số dư để che mờ khác biệt giữa chi tiêu, khoản round-up đang chờ và giá trị đầu tư. Người dùng phải luôn trả lời được: *Tiền này ở trạng thái nào? Có thể dùng/rút ngay không? Ai chịu trách nhiệm cho bước tiếp theo?*

## 1. Phạm vi và đầu vào thiết kế

Tài liệu này không tạo ra một ví điện tử hoạt động với tiền thật. Nó mô tả trải nghiệm cho một **portfolio prototype** dùng giao dịch, số dư, KYC và hiệu suất giả lập. Mục tiêu là đánh giá cách một sản phẩm có thể giúp người dùng bắt đầu một thói quen đầu tư từ tiền lẻ mà vẫn giữ được sự minh bạch, khả năng kiểm soát và hiểu biết về rủi ro.

Hai đầu vào xác định thiết kế là: **(i)** lớp thanh toán/ví và lớp đầu tư phải được trình bày tách bạch; **(ii)** lợi thế khác biệt của sản phẩm là một **money-state ledger** truy vết được từ giao dịch đến giá trị đầu tư. Những phát hiện này được chuyển thành giả thuyết về hành vi, pain point và decision moment; chúng không phải kết quả phỏng vấn hay dữ liệu định lượng.

| Nguồn đầu vào đã chốt | Diễn giải thành quyết định UX |
|---|---|
| Legal & Regulatory Considerations | Mô phỏng toàn bộ tiền và đầu tư; phân biệt rõ wallet provider với investment partner; hiển thị trạng thái, rủi ro, tính thanh khoản và bên chịu trách nhiệm. |
| Competitive Analysis | Không cạnh tranh bằng việc “có đầu tư” đơn thuần. Tập trung vào khả năng xem và kiểm tra dòng tiền: giao dịch → round-up → pending pot → giá trị đầu tư mô phỏng. |
| Giới hạn prototype | Không có nạp/rút tiền thật, KYC thật, liên kết ngân hàng, khuyến nghị đầu tư cá nhân hóa, chuyển lệnh hay cam kết lợi nhuận. |

## 2. Money-state ledger: đối tượng trung tâm của hành trình

Ledger không phải chỉ là lịch sử giao dịch. Đây là mô hình giao diện khiến mỗi khoản tiền có một trạng thái, hành động khả dụng và ý nghĩa rủi ro riêng. Nó giải quyết trực tiếp sự nhầm lẫn giữa “để dành tiền” và “đầu tư tiền”.

| Trạng thái | Ý nghĩa cho người dùng | Điều người dùng có thể làm | Cách phải thể hiện |
|---|---|---|---|
| **Wallet balance** | Tiền mô phỏng dùng cho chi tiêu. | Xem giao dịch và số dư giả lập. | Nhãn “Wallet — simulated spending balance”; không gộp với pot hoặc investment. |
| **Transaction posted** | Một khoản chi tiêu giả lập đã được ghi nhận. | Mở chi tiết giao dịch nguồn. | Số tiền giao dịch, thời điểm và rule round-up áp dụng. |
| **Round-up accrued** | Phần chênh lệch đã tính từ giao dịch. | Xem cách tính; tắt round-up cho tương lai. | Ví dụ rõ: `47.000đ → làm tròn 50.000đ → 3.000đ round-up`. |
| **Pending pot** | Khoản round-up đang chờ theo cơ chế mô phỏng; **chưa đầu tư**. | Review, hủy/điều chỉnh round-up đang chờ trong prototype. | Nhãn “Pending — not invested”; trạng thái và thời điểm cập nhật. |
| **Ready to invest** | Khoản mô phỏng đã đủ điều kiện để người dùng xem lại trước khi tiếp tục. | Xem partner giả lập, rủi ro, phí mô phỏng và xác nhận. | Cảnh báo ngắn: giá trị đầu tư có thể tăng hoặc giảm. |
| **Simulated invested value** | Giá trị mô phỏng của khoản đầu tư sau khi “đầu tư”. | Xem biến động, lịch sử, rủi ro và nguồn gốc từng khoản. | Nhãn “Simulated investment”; không mô tả như tiền mặt hoặc lợi suất bảo đảm. |
| **Paused** | Người dùng đã dừng các round-up mới. | Bật lại hoặc thay đổi rule. | Xác nhận rằng lịch sử giữ nguyên nhưng không phát sinh round-up mới. |

## 3. Persona 01 — Minh: người bắt đầu đầu tư nhưng sợ mất kiểm soát

> **“Tôi muốn bắt đầu với khoản nhỏ, nhưng không muốn tiền bị trừ tự động rồi không biết nó đang ở đâu.”**

**Minh, 26 tuổi**, là nhân viên mới đi làm, sử dụng thanh toán số hằng ngày nhưng chưa xây được thói quen đầu tư. Minh có động lực bắt đầu từ các khoản nhỏ vì cho rằng đầu tư cần quá nhiều vốn. Tuy nhiên, sự thiếu chắc chắn về rủi ro, thời điểm tiền được chuyển đi và khả năng dừng tính năng làm Minh trì hoãn. Đây là **persona chính** vì mục tiêu round-up trực tiếp giải quyết rào cản “khó bắt đầu”, trong khi ledger minh bạch giải quyết rào cản “không dám trao quyền tự động”.

| Khía cạnh | Mô tả giả định thiết kế |
|---|---|
| **Mục tiêu chức năng** | Tích lũy một khoản nhỏ đều đặn mà không cần chủ động ra quyết định đầu tư sau mỗi giao dịch. |
| **Mục tiêu cảm xúc** | Cảm thấy mình đang học và chủ động, không bị ứng dụng “đầu tư hộ” một cách mơ hồ. |
| **Hành vi hiện tại** | Thanh toán số thường xuyên; để lại tiền nhàn rỗi trong tài khoản; xem nội dung tài chính nhưng hiếm khi hành động. |
| **Rào cản chính** | Sợ mất tiền; nghĩ số vốn nhỏ là vô nghĩa; không biết đầu tư khác tích lũy ra sao; lo không thể dừng khi có chi tiêu đột xuất. |
| **Định nghĩa thành công** | Sau một tháng, có thể nói chính xác: tổng round-up bao nhiêu, bao nhiêu đang chờ, bao nhiêu đã đầu tư mô phỏng và giá trị thay đổi vì lý do gì. |
| **Thiết bị/bối cảnh** | Di động, thời gian ngắn giữa các giao dịch; cần nội dung rõ trong 5–15 giây, nhưng có thể mở sâu hơn khi muốn hiểu. |

### Jobs to be done của Minh

| Khi... | Tôi muốn... | Để... |
|---|---|---|
| Tôi trả tiền hằng ngày nhưng khó để dành đều, | tự động gom một khoản rất nhỏ theo rule tôi chọn, | tôi bắt đầu mà không phải hy sinh một khoản lớn ngay lập tức. |
| Ứng dụng nói tiền đã được round-up, | thấy công thức và giao dịch nguồn, | tôi tin rằng con số không tự nhiên xuất hiện hoặc bị tính sai. |
| Khoản tiền sắp “đầu tư”, | review trạng thái, đối tác giả lập và rủi ro trước, | tôi không nhầm nó với tiền mặt hoặc tích lũy an toàn. |
| Tôi có tháng chi tiêu bất thường, | tạm dừng hoặc đặt giới hạn ngay lập tức, | tôi vẫn kiểm soát được ngân sách của mình. |

### Pain points ưu tiên của Minh

| Mức ưu tiên | Pain point | Rủi ro nếu không giải quyết | Phản hồi thiết kế bắt buộc |
|---|---|---|---|
| **P0** | Không biết tiền đang ở “ví”, “đang chờ” hay “đã đầu tư”. | Mất niềm tin và coi tất cả là một số dư rút ngay. | Ledger 3 lớp trở lên, nhãn trạng thái và timeline từng round-up. |
| **P0** | Không biết ai thực hiện phần đầu tư và tiền có thể lỗ hay không. | Kỳ vọng sai về bảo toàn vốn/lợi nhuận. | Partner card giả lập, disclosure ngắn, nhãn simulated và thông tin rủi ro trước xác nhận. |
| **P1** | Không chắc có thể dừng quy tắc tự động. | Không bật tính năng hoặc bỏ giữa chừng. | Toggle, cap, pause, cancel-pending và xác nhận tác động lên round-up tương lai. |
| **P1** | Số tiền nhỏ có vẻ không tạo ra tiến bộ. | Thấp động lực sử dụng. | Hiển thị tiến độ theo thói quen và tổng round-up, không hứa hẹn lợi suất. |

## 4. Persona 02 — Hương: người quản lý ngân sách cần bằng chứng thay vì lời trấn an

> **“Tôi không phản đối tự động hóa; tôi phản đối việc không thể đối soát khi một con số thay đổi.”**

**Hương, 32 tuổi**, đã có thói quen phân bổ ngân sách và sử dụng thanh toán số. Hương không cần được thuyết phục rằng việc để dành tiền là có ích; Hương cần biết dòng tiền đi đâu, khi nào có thể thay đổi rule và liệu khoản đầu tư có đang bị trình bày như tiền có thể dùng ngay hay không. Đây là **persona phụ nhưng quan trọng** vì những yêu cầu của Hương buộc product phải trung thực, truy vết được và hữu ích cả khi người dùng có mức hiểu biết tài chính cao hơn.

| Khía cạnh | Mô tả giả định thiết kế |
|---|---|
| **Mục tiêu chức năng** | Duy trì một rule round-up mà không làm sai lệch ngân sách tháng hoặc che khuất số tiền sẵn có. |
| **Mục tiêu cảm xúc** | Có thể kiểm tra và giải thích số liệu cho chính mình mà không phải tin vào một dashboard tổng hợp. |
| **Hành vi hiện tại** | Theo dõi chi tiêu; so sánh thông tin trước khi đồng ý; dừng/điều chỉnh dịch vụ khi không rõ phí hoặc điều kiện. |
| **Rào cản chính** | Tổng số dư chung chung; thông tin đối tác ở vị trí khó thấy; mô tả “lợi nhuận” không gắn với rủi ro; không rõ pending có thể hủy không. |
| **Định nghĩa thành công** | Có thể đối soát một khoản cụ thể từ giao dịch gốc đến pot hoặc giá trị mô phỏng trong tối đa ba thao tác. |
| **Thiết bị/bối cảnh** | Di động để kiểm tra nhanh, nhưng sẵn sàng xem màn hình chi tiết trước khi bật tính năng hoặc khi thấy chênh lệch. |

### Jobs to be done của Hương

| Khi... | Tôi muốn... | Để... |
|---|---|---|
| Tôi cân nhắc bật round-up, | thấy ví dụ theo giao dịch, giới hạn và cách tạm dừng, | tôi biết chính xác tác động lên ngân sách. |
| Một con số trong pot thay đổi, | truy về giao dịch nguồn, rule và thời điểm cập nhật, | tôi có thể tự đối soát thay vì phải liên hệ hỗ trợ. |
| Khoản pending sắp chuyển sang đầu tư mô phỏng, | biết đó không phải tiền mặt, biết partner giả lập và xem rủi ro, | tôi chủ động phê duyệt đúng điều mình hiểu. |
| Tôi muốn dừng, | dừng nhanh và nhận bằng chứng rule mới đã áp dụng, | không phát sinh surprise round-up sau đó. |

### Pain points ưu tiên của Hương

| Mức ưu tiên | Pain point | Rủi ro nếu không giải quyết | Phản hồi thiết kế bắt buộc |
|---|---|---|---|
| **P0** | Không truy được nguồn gốc của một khoản trong pot. | Ledger không đáng tin; tăng nhu cầu hỗ trợ. | Drill-down từ mỗi pot entry đến giao dịch nguồn và rule. |
| **P0** | Không biết pending, đầu tư mô phỏng và cash khác nhau thế nào. | Đưa ra quyết định ngân sách trên số liệu sai. | Trạng thái có màu/nhãn/từ ngữ khác nhau; tuyệt đối không có “total available cash”. |
| **P1** | Không biết thay đổi rule có tác động từ lúc nào. | Cảm giác bị trừ thêm sau khi đã tắt. | Timestamp và receipt cho toggle, cap, pause/cancel. |
| **P1** | Thông tin partner/rủi ro bị giấu trong điều khoản. | Không tin trải nghiệm và không kích hoạt. | Disclosure ở setup, review và màn hình chi tiết—not only legal page. |

## 5. Persona loại trừ để bảo vệ phạm vi MVP

Prototype này **không** được thiết kế cho người tìm tín hiệu giao dịch, giao dịch thường xuyên, margin, tối ưu hóa danh mục, tư vấn cá nhân hóa hoặc lợi suất được cam kết. Đưa các nhu cầu này vào MVP sẽ làm mờ mục tiêu cốt lõi là bắt đầu thói quen từ tiền lẻ một cách dễ hiểu, đồng thời khiến ranh giới giữa giao diện hỗ trợ và dịch vụ đầu tư có rủi ro cao hơn.

## 6. Tổng hợp pain points và design response

| Pain point chung | Persona chịu tác động mạnh | Quyết định sản phẩm | Acceptance signal cho prototype |
|---|---|---|---|
| “Tôi không biết tiền đang ở đâu.” | Minh, Hương | Ledger trạng thái có nguồn gốc giao dịch. | Người thử nghiệm mô tả đúng trạng thái của một khoản bất kỳ. |
| “Tôi không biết tiền này có còn là tiền mặt không.” | Minh, Hương | Tách wallet/pending/invested; nhãn thanh khoản và simulation. | Không ai gọi invested value là “số dư có thể chi tiêu”. |
| “Tôi không biết tôi đã đồng ý điều gì.” | Minh | Rule preview, consent receipt, toggle/cap/pause. | Người thử nghiệm thay đổi rule mà dự đoán đúng tác động. |
| “Tôi không biết ai chịu trách nhiệm.” | Minh, Hương | Partner card và role labels tại moment quyết định. | Người thử nghiệm nêu được wallet provider và investment partner giả lập. |
| “Tôi sợ không thể kiểm soát chi tiêu tháng này.” | Minh, Hương | Cap, pause, cancel-pending, balance impact preview. | Người thử nghiệm tìm được cách dừng trong dưới 15 giây. |

## 7. User Journey Map — hành trình chính của Minh

Journey ưu tiên hành trình end-to-end: từ hiểu cơ chế, đồng ý kích hoạt, giao dịch giả lập, kiểm tra round-up, review khoản đang chờ, đến theo dõi giá trị đầu tư mô phỏng. Nó không mô tả việc mở tài khoản thật, chuyển tiền thật hay đặt lệnh đầu tư thật.

| Giai đoạn | Mục tiêu & hành động của người dùng | Suy nghĩ / cảm xúc | Money-state ledger | Thông tin và control bắt buộc | Pain point / rủi ro | Cơ hội thiết kế & chỉ số kiểm tra |
|---|---|---|---|---|---|---|
| **1. Khám phá** | Xem giải thích “round-up hoạt động thế nào?” và ví dụ giao dịch. | Tò mò nhưng hoài nghi: “3.000đ có thực sự đi đâu không?” | Chưa có trạng thái. | Ví dụ `47.000đ → 3.000đ`; phân biệt **round-up ≠ lợi nhuận**; badge prototype/simulation. | Lời hứa mơ hồ khiến người dùng nghĩ đây là tiết kiệm có lãi chắc chắn. | Explain in one screen; test: người dùng nêu đúng 3 trạng thái trước khi tiếp tục. |
| **2. Thiết lập & đồng ý** | Chọn rule làm tròn, cap tuần/tháng; xem wallet provider và investment partner giả lập; bật toggle. | Cẩn trọng: “Có trừ quá nhiều không? Tôi dừng được chứ?” | Chưa phát sinh; rule ở trạng thái **active**. | Preview số tiền; cap; pause; consent receipt có timestamp; liên kết “How it works”. | Người dùng đồng ý mà không hiểu tác động hoặc nghĩ đã mở ví/đầu tư thật. | Đặt consent ngay trước activation; test: dự đoán đúng kết quả ví dụ chi tiêu. |
| **3. Giao dịch giả lập** | Hoàn tất một khoản chi tiêu mẫu 47.000đ. | Trung tính, muốn chắc giao dịch và tiền lẻ được ghi đúng. | `Wallet balance → Transaction posted`. | Receipt giao dịch; dòng mô tả đây là dữ liệu mẫu. | Gộp chi tiêu và đầu tư vào cùng một total. | Tách spending feed với investment feed; test: xác định đúng số tiền đã chi. |
| **4. Round-up phát sinh** | Mở notification hoặc receipt để xem 3.000đ được làm tròn. | Muốn kiểm chứng: “Đúng là 3.000đ chứ?” | `Transaction posted → Round-up accrued`. | Công thức, rule áp dụng, time stamp, link về giao dịch nguồn. | Không thấy nguồn gốc; nghĩ round-up đã được đầu tư ngay. | One-tap drill-down; test: tính lại round-up không cần trợ giúp. |
| **5. Gom vào pending pot** | Kiểm tra tổng các round-up đã tích lũy; cân nhắc tiếp tục hoặc hủy một khoản đang chờ. | Bắt đầu quan tâm nhưng e ngại: “Tiền này hiện ở đâu?” | `Round-up accrued → Pending pot`. | Nhãn **Pending — not invested**; danh sách item nguồn; cancel/adjust trong prototype; timestamp cập nhật. | Pending bị hiểu là cash sẵn dùng hoặc invested value. | State card tách biệt; test: gọi đúng trạng thái và hành động khả dụng. |
| **6. Review trước đầu tư mô phỏng** | Xem số tiền pending, investment partner giả lập, phí/rủi ro mô phỏng; xác nhận tiếp tục. | Do dự tích cực: “Tôi cần hiểu trước khi bấm.” | `Pending pot → Ready to invest`. | Risk disclosure ngắn; no-guarantee return; partner role; “Back” và “Confirm simulation”. | Dark pattern hoặc mặc định đầu tư tự động khiến user không nhận ra thay đổi. | Require explicit confirmation; test: user nhận biết giá trị có thể giảm. |
| **7. Đầu tư & theo dõi** | Xem simulated invested value, biến động và ledger chi tiết. | Muốn thấy tiến độ nhưng không bị đánh lừa bởi biểu đồ tăng. | `Ready to invest → Simulated invested value`. | Nhãn **Simulated investment**; values may rise/fall; source entries; không hiển thị như available cash. | Hiểu lãi/lỗ là lỗi hệ thống hoặc lợi nhuận bảo đảm. | Explain change with neutral language; test: user phân biệt value và cash. |
| **8. Tạm dừng / đối soát** | Dừng round-up khi cần giảm chi tiêu; xem receipt đã dừng và lịch sử. | Muốn được trấn an: “Từ giờ không có khoản mới.” | `Active rule → Paused`; lịch sử không bị xóa. | Pause ngay từ dashboard; effective time; cap usage; toàn bộ history giữ truy vết. | Pause khó tìm hoặc không rõ hiệu lực. | Visible control and receipt; test: hoàn tất pause dưới 15 giây. |

## 8. Critical variation — hành trình của Hương khi phát hiện một khoản bất ngờ

Hương không cần một journey hoàn toàn khác. Sản phẩm phải chịu được một tình huống kiểm tra niềm tin: Hương thấy **pending pot** cao hơn dự kiến và cần đối soát trước khi cho phép tiếp tục đầu tư mô phỏng.

| Bước | Câu hỏi của Hương | Phản hồi bắt buộc của hệ thống | Điều không được làm |
|---|---|---|---|
| Mở dashboard | “Con số này gồm những gì?” | Hiển thị subtotal theo pending/invested, không chỉ total. | Không buộc người dùng đi qua chatbot hoặc FAQ trước. |
| Drill-down pending pot | “Khoản 18.000đ đến từ đâu?” | Hiển thị 6 round-up nguồn, giao dịch gốc, rule và timestamp. | Không chỉ đưa một dòng “round-up aggregate”. |
| Kiểm tra rule | “Có thay đổi nào xảy ra không?” | Hiển thị rule, cap, trạng thái, lịch sử chỉnh sửa và effective time. | Không mơ hồ về thời điểm rule mới có hiệu lực. |
| Quyết định | “Tôi muốn tạm dừng.” | Pause round-up mới, receipt và link mở lại. | Không xóa lịch sử hoặc mô tả pause như rút tiền đầu tư. |
| Kiểm tra invested value | “Khoản này có phải tiền mặt không?” | Hiển thị khác biệt giữa pending/invested, risk label và simulation note. | Không dùng CTA “Withdraw” trong prototype nếu không có mô phỏng riêng, rõ nghĩa. |

## 9. MVP requirements rút ra từ Personas + Journey

| Nhóm | Requirement MVP | Lý do | Ưu tiên |
|---|---|---|---|
| **Ledger** | Từng round-up phải liên kết với giao dịch nguồn, rule, timestamp và trạng thái hiện tại. | Đây là cơ chế tạo khác biệt và xử lý pain point P0 của cả hai persona. | **P0** |
| **State separation** | Dashboard hiển thị riêng Wallet, Pending Pot và Simulated Invested Value. | Ngăn người dùng nhầm lẫn cash, khoản chờ và đầu tư. | **P0** |
| **Rule controls** | On/off, round-up rule, cap, pause và receipt hiệu lực. | Giữ cảm giác kiểm soát trước tự động hóa. | **P0** |
| **Review gate** | Review trước khi chuyển pending → simulated invested, có rủi ro và partner giả lập. | Không để tính năng đầu tư diễn ra như một hệ quả vô hình của payment. | **P0** |
| **Partner clarity** | Card nêu wallet provider và investment partner giả lập, vai trò và trạng thái simulation. | Hỗ trợ hiểu trách nhiệm và ranh giới hai lớp dịch vụ. | **P0** |
| **Education** | “How it works”, ví dụ số học, microcopy về rủi ro/thanh khoản. | Giảm hiểu nhầm nhưng không tạo dài dòng. | **P1** |
| **Insights** | Tổng round-up theo thời gian, progress toward a self-defined goal. | Duy trì động lực mà không hứa hẹn lợi suất. | **P1** |
| **Support path** | FAQ/prototype disclosure và simulated complaint/support entry. | Hỗ trợ persona thận trọng tìm được thông tin mà không giấu trong điều khoản. | **P2** |

## 10. Luồng thông tin tối thiểu trên dashboard

Dashboard của MVP cần tuân theo thứ tự đọc sau để cả Minh và Hương không rơi vào “total balance trap”:

1. **Wallet — simulated spending balance**: chỉ đại diện cho chi tiêu mẫu.
2. **Round-up pending pot**: tổng đang chờ; có trạng thái “not invested”.
3. **Simulated invested value**: giá trị đầu tư mô phỏng; có cảnh báo tăng/giảm và không phải tiền rút ngay.
4. **Ledger activity**: ba cập nhật mới nhất, mỗi cập nhật mở được về giao dịch/rule nguồn.
5. **Controls**: round-up active/paused, cap còn lại và “review pending pot”.

> Microcopy bắt buộc trên các màn hình đầu tư: **“Đây là prototype portfolio. Số dư và hiệu suất chỉ là mô phỏng; ứng dụng không lưu giữ, chuyển hoặc đầu tư tiền thật.”**

## 11. Giả thuyết cần kiểm chứng ở bước nghiên cứu người dùng

| Giả thuyết | Cách kiểm chứng đề xuất | Tín hiệu thành công |
|---|---|---|
| Người dùng mới hiểu được ba trạng thái tiền khi được minh họa bằng ledger. | Usability test có bài tập phân loại 5 khoản tiền mẫu. | Phần lớn người tham gia phân loại đúng wallet/pending/invested mà không cần gợi ý. |
| Review gate làm tăng cảm giác kiểm soát mà không làm rơi quá nhiều người dùng. | So sánh prototype có/không review gate trong test task-based. | Người dùng nêu rõ họ đang xác nhận điều gì, trong khi vẫn hoàn thành task. |
| Cap và pause là điều kiện để người dùng mới bật round-up. | Phỏng vấn theo kịch bản chi tiêu đột xuất. | Người tham gia chủ động nhắc đến cap/pause như một lý do yên tâm kích hoạt. |
| Partner labels giúp người dùng hiểu hai lớp dịch vụ. | Bài kiểm tra recall sau onboarding. | Người dùng nêu đúng vai trò khác nhau của wallet provider và investment partner giả lập. |
| Drill-down theo giao dịch giảm nghi ngờ về pot. | Task: truy nguồn một khoản pending bất ngờ. | Hoàn thành dưới ba thao tác; người dùng tin tưởng số liệu hơn sau thao tác. |

## 12. Handoff sang bước User Flow / BPMN

Tài liệu User Flow/BPMN tiếp theo phải mô hình hóa tối thiểu các hành động và điều kiện sau: bật/tắt round-up, tạo transaction mẫu, tính round-up, cộng pending pot, review/confirm simulation, cập nhật simulated invested value, pause rule và drill-down ledger. Tất cả transition phải có chủ thể, trạng thái trước/sau và thông điệp cho người dùng; không có transition nào được mô tả như chuyển tiền hay đầu tư thật.

## 13. Kết luận thiết kế

Hai persona đều không yêu cầu sản phẩm “đầu tư nhiều tính năng hơn”. Họ yêu cầu sản phẩm **dễ kiểm tra hơn**. Vì vậy, điểm khác biệt của MVP không phải chỉ là tự động làm tròn giao dịch, mà là khả năng cho người dùng thấy và kiểm soát toàn bộ đường đi của từng khoản tiền lẻ — trước, trong và sau khi nó được mô phỏng là đầu tư.
