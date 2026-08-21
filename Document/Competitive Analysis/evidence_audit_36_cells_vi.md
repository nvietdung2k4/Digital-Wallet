# Audit bằng chứng — Competitive Analysis 6 ứng dụng

**Ngày audit:** 13/08/2026 (GMT+7)  
**Phạm vi:** 36 ô, gồm 6 ứng dụng × 6 tiêu chí trong `competitive_analysis_6_apps_vi.md`.  
**Mục tiêu:** Kiểm tra tính phù hợp giữa câu chữ, nguồn dẫn và confidence tier; đây không phải là thẩm định pháp lý hay kết luận về việc tuân thủ hiện tại của bất kỳ pháp nhân nào.

## 1. Kết luận điều hành

Claim về MoMo mà người dùng nêu đã được xác nhận lại **trực tiếp** từ danh sách chính thức của Ngân hàng Nhà nước Việt Nam. Dòng số 3 của danh sách, công bố ngày 22/05/2026 và có hiệu lực thông tin tính đến 30/04/2026, ghi: **Công ty Cổ phần Dịch vụ Di động trực tuyến (M_SERVICE)** — `16/GP-NHNN ngày 16/10/2015 (cấp lần 1); 42/GP-NHNN ngày 13/07/2017 (cấp lần 2); 80/GP-NHNN ngày 16/10/2025 (cấp lại)`.[1]

> Vì nguồn cơ quan quản lý nêu đúng pháp nhân, số giấy phép và ngày cấp lại, nhãn **“Đã xác minh”** cho claim `80/GP-NHNN, ngày 16/10/2025` là phù hợp và không cần hạ xuống “cần xác nhận thêm”. Việc không tìm thấy ban đầu là vấn đề truy cập/khả năng tìm kiếm nguồn, không phải sai sót của claim.

Audit không phát hiện một lỗi số liệu trọng yếu thứ hai trong 36 ô ở mức độ của claim MoMo. Tuy nhiên, audit phát hiện một lỗi trong **research trail nội bộ**: một dòng cũ ghi sai năm cấp giấy phép gốc của Chứng khoán Finhay/Vina là **2008**. Năm đúng là **2006**, đã được nguồn SSC xác nhận trực tiếp.[2] Bảng tiếng Việt và tiếng Anh đã ghi **2006**, nên cần sửa research trail để nhất quán, không phải sửa nội dung bảng.

Bảng có thể tiếp tục sử dụng như một **benchmark dựa trên nguồn công khai**, với ba nguyên tắc bắt buộc giữ nguyên: (i) các claim thiếu chi tiết được diễn đạt dưới dạng “chưa xác định công khai trong nguồn đã rà soát”, không phải “không có”; (ii) giấy phép của đối tác không được suy thành giấy phép của nền tảng; và (iii) cảnh báo UBCKNN năm 2022 chỉ là bối cảnh lịch sử.[3]

## 2. Thang đánh giá của audit

| Mức | Ý nghĩa audit | Cách dùng trong bảng |
|---|---|---|
| **A — Xác minh trực tiếp** | Nguồn cơ quan quản lý hoặc nguồn first-party hiện hành nêu thẳng số liệu/tính năng/pháp nhân. | Có thể giữ nhãn **Đã xác minh** nếu câu chữ không vượt nguồn. |
| **B — Công bố first-party đủ điều kiện** | Trang sản phẩm, điều khoản hoặc hướng dẫn first-party nêu trực tiếp claim, nhưng không phải registry/decision của cơ quan quản lý hoặc không áp dụng cho toàn bộ sản phẩm. | Giữ với nhãn **Đã xác minh** cho mô tả tính năng, hoặc **Do doanh nghiệp công bố** khi liên quan đối tác/giấy phép/chất lượng bên thứ ba. |
| **C — Bằng chứng giới hạn hoặc claim về phạm vi rà soát** | Bằng chứng là sự vắng mặt trong nguồn đã rà soát, tài liệu cũ, bài viết kiến thức, hoặc không có quy trình chi tiết. | Chỉ dùng các cụm: **Chưa xác định công khai**, **Có bằng chứng một phần**, hoặc **không tìm thấy trong nguồn đã rà soát**. |
| **H — Bối cảnh lịch sử** | Thông báo/sự kiện có ngày trong quá khứ. | Không dùng để kết luận tình trạng giấy phép hoặc tuân thủ hiện tại. |

## 3. Ma trận audit 36 ô

| Ứng dụng | KYC / onboarding | Chuyển tiền / QR Payment | Tính năng đầu tư | Số vốn tối thiểu | Minh bạch rủi ro / pháp lý | Giấy phép / vai trò quản lý |
|---|---|---|---|---|---|---|
| **MoMo** | **B:** Hướng dẫn first-party mô tả chụp giấy tờ, đối chiếu thông tin và khuôn mặt. Giữ mô tả luồng, không dựa vào viện dẫn pháp lý cũ trên trang.[4] | **B:** Trang QR và MoMo Business mô tả QR nhận tiền/thanh toán. Đúng với phạm vi tính năng công khai.[5] | **B:** Trang chứng chỉ quỹ nêu đối tác và vai trò trung gian công nghệ/thanh toán của M_Service. Không suy thành giấy phép chứng khoán của M_Service.[6] | **B:** 100.000 đồng là mức bắt đầu hiển thị của dịch vụ chứng chỉ quỹ, không phải mức chung cho mọi quỹ.[6] | **B:** Trang nêu đối tác, quyền sở hữu trực tiếp, rủi ro và lợi nhuận không bảo đảm. Không cần gán điểm an toàn chủ quan.[6] | **A:** Danh sách SBV ghi trực tiếp M_SERVICE và giấy phép cấp lại `80/GP-NHNN ngày 16/10/2025`.[1] |
| **VNPAY** | **C:** Không tìm thấy KYC chi tiết theo từng bước trong các trang đã rà soát. Câu “chưa xác minh công khai chi tiết” là đúng.[7] | **B:** Trang first-party mô tả ví, chuyển tiền, thanh toán, QR và các dịch vụ thanh toán.[8] | **C:** Không xác định được sản phẩm đầu tư trong phạm vi nguồn ví/QR/doanh nghiệp đã rà soát; không được diễn giải là “không có đầu tư”.[7] [8] | **N/A:** Phù hợp vì không xác định được sản phẩm đầu tư tiêu dùng trong phạm vi so sánh. | **B:** Công bố pháp nhân, số giấy phép và phạm vi thanh toán; không áp dụng đánh giá rủi ro đầu tư khi chưa xác định được tính năng đầu tư.[8] | **A:** Danh sách SBV ghi trực tiếp VNPAY và giấy phép cấp lại `70/GP-NHNN ngày 11/09/2025`.[1] |
| **Finhay** | **B:** Hướng dẫn first-party năm 2026 mô tả rõ phone/OTP, eKYC, ký điện tử và review tài khoản.[9] | **B:** Finhay nêu CIMB Việt Nam cung cấp/vận hành/quản lý tài khoản thanh toán và thẻ đồng thương hiệu. Không xác định QR merchant do Finhay vận hành.[10] | **B:** Website nêu cổ phiếu, chứng chỉ quỹ, Haybond và phân biệt FHSC với nền tảng Finhay.[11] | **B:** 1.000.000 đồng chỉ là mức hiển thị cho Haybond/tích lũy; không phải minimum chung cho chứng khoán, quỹ hoặc margin.[10] | **B + H:** Vai trò đơn vị cung cấp, tham chiếu giấy phép và câu miễn trừ không phải tư vấn đầu tư được công bố; cảnh báo UBCKNN năm 2022 chỉ dùng là H.[3] [10] [11] | **A/B:** SSC xác nhận giấy phép gốc `50/UBCK-GPHĐKD` ngày 29/12/2006 cho Chứng khoán Vina; công bố/đổi tên hiện hành của FHSC là first-party. Luôn quy giấy phép cho **FHSC**, không quy mặc định cho nền tảng Finhay.[2] [11] |
| **Infina** | **C:** Chính sách mô tả yêu cầu nhận diện và khả năng hạn chế tài khoản, nhưng không công bố luồng eKYC hiện hành chi tiết.[12] | **C:** Có nạp/rút và chuyển tiền theo nghĩa luồng nạp/rút; không xác định tính năng P2P/QR do Infina vận hành. Cần dùng đúng câu có giới hạn phạm vi.[12] | **B:** Trang đã rà soát nêu tài khoản sinh lời và Finavi, do JBSV phát triển/cung cấp; không suy ra tất cả sản phẩm cũ còn được mở bán.[13] | **C:** Chưa có mức tối thiểu số cụ thể trên trang hiện hành đã rà soát. `500.000 đồng` ở landing page cũ chỉ là tham chiếu lịch sử.[14] | **C:** Có tài liệu chính sách/rà soát và thông tin JBSV/Real Stake, nhưng chưa có công bố rủi ro theo từng sản phẩm tương tự prospectus trong nguồn đã rà soát.[12] [13] | **B:** JBSV có công bố điều chỉnh giấy phép công ty chứng khoán năm 2025 cho sản phẩm Finavi; không có cơ sở quy giấy phép đó cho Real Stake Fintech/Infina.[15] |
| **Anfin** | **C:** Bài eKYC có tính giáo dục mô tả OCR/xác thực khuôn mặt, không chứng minh đầy đủ luồng onboarding production hiện hành.[16] | **C:** Chưa xác định ví/P2P/QR do Anfin vận hành trong nguồn official đã rà soát.[17] | **A/B:** Trang Anfin quảng bá cổ phiếu/AnfinX; MXV xác nhận trực tiếp **Công ty TNHH Anfin** là Thành viên Kinh doanh 068. Vai trò MXV chỉ áp dụng giao dịch hàng hóa.[17] [18] | **C:** 500.000 đồng là câu quảng bá trong bài eKYC, không nêu rõ scope sản phẩm. Không dùng 50.000 đồng ở báo ngoài như minimum toàn nền tảng.[16] | **C:** Có hợp đồng hợp tác và nội dung kiến thức; chưa đủ để kết luận mạnh về minh bạch phí/rủi ro theo từng sản phẩm.[17] | **A/C:** Tư cách MXV 068 được xác minh trực tiếp; không tìm thấy giấy phép SBV/SSC cho AF Services trong nguồn đã rà soát. Điều sau không phải kết luận “không có giấy phép”.[17] [18] |
| **Tikop** | **B:** Hướng dẫn first-party yêu cầu chụp hai mặt CCCD gắn chip, ảnh chân dung, kiểm tra và xác nhận thông tin.[19] | **B/C:** Nạp/rút qua ngân hàng được mô tả; chưa xác định QR merchant/P2P do Tikop vận hành. Không phân loại Tikop là ví từ các luồng nạp/rút này.[20] | **B:** Tikop công bố gói tích lũy và cơ chế Techlab/đối tác quản lý quỹ/tổ chức tài chính; tên đối tác theo từng sản phẩm chưa được công khai đầy đủ trong nguồn đã rà soát.[20] [21] | **B:** 50.000 đồng là mức bắt đầu được marketing công khai; điều khoản trong app có thể thay đổi theo sản phẩm.[20] | **B/C + H:** Có điều khoản, hướng dẫn KYC, giải thích dòng tài sản và rule chương trình; việc cấp phép/đơn vị đối tác theo sản phẩm chưa được xác minh độc lập. Cảnh báo 2022 là H.[3] [21] [22] | **C:** Techlab/Tikop không xuất hiện dưới các tên đó trong danh sách TGTT SBV tính đến 30/04/2026; điều này không quyết định giấy phép của các đối tác chưa nêu tên.[1] [19] |

## 4. Chỉnh sửa bắt buộc và chỉnh sửa khuyến nghị

| Mức ưu tiên | Vị trí | Điều chỉnh | Lý do |
|---|---|---|---|
| **Bắt buộc** | `evidence_log.md` — dòng Finhay về giấy phép | Sửa `29 December 2008` thành `29 December 2006`. | Nguồn SSC xác nhận năm 2006.[2] |
| **Bắt buộc** | Research trail | Bổ sung record xác minh trực tiếp của SBV cho MoMo, gồm tên pháp nhân, `80/GP-NHNN`, `16/10/2025`, phạm vi thời điểm của danh sách. | Để phản ánh chính xác nguồn đã audit.[1] |
| **Khuyến nghị** | Hàng Infina trong bảng chính | Thay các cụm khẳng định “hiện hành” về chính sách bằng “có thể truy cập/đã rà soát tại ngày nghiên cứu”, trừ khi trang hiển thị phiên bản hoặc ngày cập nhật hiện hành. | Một số tài liệu policy/blog không đủ metadata để xác lập phiên bản còn hiệu lực. |
| **Khuyến nghị** | Tất cả hàng có câu “không tìm thấy” | Giữ hậu tố “trong các nguồn đã rà soát” hoặc “dưới tên pháp nhân đã tìm kiếm”. | Bảo toàn logic confidence tiering; không biến sự vắng mặt của bằng chứng thành bằng chứng phủ định. |
| **Không cần sửa** | Hàng MoMo — giấy phép | Giữ nhãn **Đã xác minh** và số/ngày giấy phép. | Nguồn SBV xác nhận trực tiếp.[1] |

## 5. Kết luận sử dụng

Bản Competitive Analysis hiện phù hợp để sử dụng trong case study ở mức **public-source product benchmark**. Bảng không nên được mô tả là danh sách giấy phép đầy đủ hoặc kết luận tuân thủ pháp lý. Trước khi bất kỳ claim nào trở thành yêu cầu cho sản phẩm thật, cần kiểm tra lại điều khoản trong app cho đúng sản phẩm, pháp nhân đối tác, biểu phí, điều kiện rút tiền và nguồn registry/quyết định còn hiệu lực.

## References

[1] [Ngân hàng Nhà nước Việt Nam — Danh sách các tổ chức không phải là ngân hàng được NHNN cấp giấy phép hoạt động cung ứng dịch vụ TGTT (tính đến 30/04/2026), công bố 22/05/2026](https://sbv.gov.vn/vi/w/danh-s%C3%A1ch-c%C3%A1c-t%E1%BB%95-ch%E1%BB%A9c-kh%C3%B4ng-ph%E1%BA%A3i-l%C3%A0-ng%C3%A2n-h%C3%A0ng-%C4%91%C6%B0%E1%BB%A3c-nhnn-c%E1%BA%A5p-gi%C3%A2%CC%81y-ph%C3%A9p-hoa%CC%A3t-%C4%91%C3%B4%CC%A3ng-cung-%E1%BB%A9ng-d%E1%BB%8Bch-v%E1%BB%A5-trung-gian-thanh)

[2] [UBCKNN — Cấp Giấy phép hoạt động kinh doanh cho CTCP Chứng khoán Vina](https://ssc.gov.vn/webcenter/portal/ubck/pages_r/l/chitit?dDocName=APPSSCGOVVN162067939); [Finhay — Lĩnh vực hoạt động](https://www.finhay.com.vn/linh-vuc-hoat-dong)

[3] [UBCKNN — Khuyến cáo nhà đầu tư về hoạt động cung cấp dịch vụ chứng khoán trên không gian mạng khi chưa được cấp phép, 05/10/2022](https://www.ssc.gov.vn/webcenter/portal/ubck/pages_r/l/chitit?dDocName=APPSSCGOVVN162150163)

[4] [MoMo — Xác thực tài khoản](https://www.momo.vn/xac-thuc-tai-khoan)

[5] [MoMo — QR đa năng](https://www.momo.vn/qr-da-nang); [MoMo Business](https://business.momo.vn/)

[6] [MoMo — Chứng chỉ quỹ](https://www.momo.vn/chung-chi-quy)

[7] [VNPAY — Ví VNPAY là gì?](https://vnpay.vn/Vi-VNPAY-la-gi-Vi-VNPAY-mang-den-nhung-loi-ich-gi-cho-ban-0ch79om3bmab)

[8] [VNPAY — Công bố thông tin theo quy định về hoạt động cung ứng dịch vụ trung gian thanh toán](https://vnpay.vn/vnpay-cong-bo-thong-tin-theo-quy-dinh-ve-hoat-dong-cung-ung-dich-vu-trung-gian-thanh-toan-0q6bssvjstgd)

[9] [Finhay — Mở tài khoản chứng khoán online 2026](https://www.finhay.com.vn/mo-tai-khoan-chung-khoan-online-2026-so-sanh)

[10] [Finhay — Trang chủ](https://www.finhay.com.vn/); [Finhay — Bảo vệ tài sản Finhay](https://www.finhay.com.vn/bao-ve-tai-san-finhay)

[11] [Finhay — Lĩnh vực hoạt động](https://www.finhay.com.vn/linh-vuc-hoat-dong)

[12] [Infina — Chính sách tra soát và bồi hoàn](https://infina.vn/blog/chinh-sach-tra-soat-va-boi-hoan/)

[13] [Infina — Trang chủ](https://infina.vn/); [Finavi — Về Finavi](https://finavi.com.vn/about-us)

[14] [Infina — Trang đích cũ](https://admin.infina.vn/)

[15] [JBSV — Công bố giấy phép điều chỉnh giấy phép thành lập và hoạt động kinh doanh chứng khoán](https://www.jbsv.com.vn/vi/cbtt-giay-phep-dieu-chinh-giay-phep-thanh-lap-va-hoat-dong-kinh-doanh-chung-khoan-980)

[16] [Anfin — eKYC là gì?](https://anfin.vn/blog/ekyc-la-gi/)

[17] [Anfin](https://anfin.vn/); [AnfinX](https://hanghoa.anfin.vn/)

[18] [MXV — Công ty TNHH Anfin, Thành viên 068](https://mxv.com.vn/thanh-vien/cong-ty-tnhh-anfin-m68.html)

[19] [Tikop — Hướng dẫn xác thực tài khoản Tikop](https://tikop.vn/ho-tro/huong-dan-su-dung-tikop/huong-dan-xac-thuc-tai-khoan-tikop)

[20] [Tikop — Tích lũy](https://tikop.vn/tich-luy); [Tikop — Ứng dụng tích lũy là gì?](https://tikop.vn/blog/ung-dung-tich-luy-la-gi-ung-dung-tich-luy-nao-uy-tin-hien-nay-7346)

[21] [Tikop — Tài sản của khách hàng tại Tikop sẽ đi đâu?](https://tikop.vn/ho-tro/gioi-thieu-ve-tikop/tai-san-cua-khach-hang-tai-tikop-se-di-dau); [Tikop — Điều khoản sử dụng](https://tikop.vn/dieu-khoan-su-dung)

[22] [Tikop — Độ an toàn, tin cậy và minh bạch](https://tikop.vn/ho-tro/gioi-thieu-ve-tikop/tikop-co-an-toan-khong); [Tikop Challenge](https://tikop.vn/tin-tuc/kham-pha-tinh-nang-tikop-challenge-11464)
