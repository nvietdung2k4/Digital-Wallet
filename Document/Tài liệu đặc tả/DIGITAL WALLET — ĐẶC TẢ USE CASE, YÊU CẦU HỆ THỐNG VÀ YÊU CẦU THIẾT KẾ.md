# DIGITAL WALLET — ĐẶC TẢ USE CASE, YÊU CẦU HỆ THỐNG VÀ YÊU CẦU THIẾT KẾ

**Phiên bản:** v0.1.0 — Draft phục vụ BA / UX / UI / Prototype Development  
**Trạng thái:** Baseline sau Discovery, Use Case và BPMN draft  
**Tác giả:** Manus AI  
**Phạm vi:** Portfolio prototype — simulation only

> **Lưu ý phạm vi:** Tài liệu này đặc tả một prototype mô phỏng. Hệ thống không xử lý tiền thật, không thực hiện KYC thật, không kết nối thanh toán thật và không thực hiện đầu tư thật.

---

## Lịch sử phát hành

| Phiên bản | Ngày | Người thực hiện | Nội dung |
|---|---|---|---|
| v0.1.0 | 19/08/2026 | Manus AI | Tạo bản đặc tả Digital Wallet dựa trên cấu trúc tài liệu P1 và các artefact Discovery đã chốt. |

---

# 1. Kết luận cốt lõi và nguyên tắc phân bổ phạm vi

## 1.1. Mục tiêu sản phẩm

Digital Wallet là một prototype ví điện tử mô phỏng cơ chế tự động làm tròn giao dịch và đưa phần tiền lẻ vào một mục tiêu đầu tư mô phỏng. Điểm khác biệt cốt lõi không phải là “đầu tư tự động” theo nghĩa sản phẩm tài chính thật, mà là khả năng giải thích minh bạch mỗi khoản tiền đang ở trạng thái nào, xuất phát từ giao dịch nào và đã đi qua bước nào.

Money-state ledger là trục thiết kế chính của hệ thống. Chuỗi money-state được dùng làm design model là: **wallet balance → transaction posted → round-up accrued → pending pot → ready for review → simulated invested value**. `Paused` không nằm trong chuỗi money-state; đây là một **rule-state** độc lập với chuỗi: **not configured → active → paused → resumed/amended**. Hai trục phải được hiển thị và mô hình hóa riêng để tránh hiểu rằng việc đầu tư xong tự làm rule chuyển sang paused. Các state này chỉ là mô hình thiết kế cho prototype; không được diễn giải thành dòng tiền hoặc trạng thái tài sản thật.

## 1.2. Hai lớp hệ thống phải tách bạch

| Lớp | Phạm vi mô phỏng | Actor / boundary | Không được suy diễn thành |
|---|---|---|---|
| **Wallet Simulation Layer** | Demo profile, rule, simulated transaction, round-up, pending pot và wallet ledger | User + Wallet Simulation | Ví điện tử đang giữ hoặc chuyển tiền thật |
| **Investment Simulation Layer** | Mandatory disclosure, user review/confirm, simulated request, simulated invested value và performance | User + Investment Simulation Partner | Công ty chứng khoán, quỹ, broker hoặc dịch vụ đầu tư thật |

Việc tách hai lớp là một **Design Implication** từ Discovery và Legal research, không phải tuyên bố rằng prototype đã có giấy phép vận hành. Mọi trách nhiệm pháp lý, giấy phép, KYC, custody, payment settlement và investment execution thật đều nằm ngoài phạm vi tài liệu này.

## 1.3. Confidence tiering

| Tier | Ý nghĩa trong tài liệu | Cách sử dụng |
|---|---|---|
| **Fact** | Nội dung đã có trong tài liệu nguồn hoặc đã được chốt bằng quyết định dự án. | Có thể dùng làm baseline của Use Case và BPMN. |
| **Design Implication** | Quyết định thiết kế hợp lý rút ra từ Fact. | Có thể mô hình hóa trong prototype nhưng phải ghi rõ là quyết định thiết kế. |
| **Hypothesis** | Giả định chưa được kiểm chứng bằng người dùng hoặc chưa có quyết định nghiệp vụ cuối cùng. | Không được trình bày như tính năng bắt buộc hoặc fact pháp lý. |

---

# 2. Cấu trúc workspace Digital Wallet đề xuất

Tài liệu P1 mẫu sử dụng một workspace hợp nhất nhưng không biến mỗi menu thành một Use Case độc lập. Digital Wallet áp dụng nguyên tắc tương tự: một product workspace có nhiều vùng chức năng, trong đó các state và action liên quan được nhóm theo nghiệp vụ.

| Vùng / package | Nội dung chính | Actor chính | Nguyên tắc thiết kế |
|---|---|---|---|
| **Onboarding & Account** | Tạo demo identity/profile, disclaimer và simulation badge | User | Không KYC thật; synthetic data phải luôn nhận diện được. |
| **Round-Up Rule & Transaction** | Cấu hình rule, preview tùy chọn, activate/pause/resume/amend và transaction mô phỏng | User, Wallet Simulation | Pause chỉ ngăn round-up mới; không hủy pending entry. |
| **Pending Pot & Simulated Investment** | Pending pot, cancel entry, review gate, disclosure, confirm và simulated value | User, Investment Simulation Partner | Review là hành động chủ động; không có threshold gateway nếu chưa được chốt. |
| **Ledger, Dashboard & Education** | Dashboard money-state, ledger drill-down, formula/receipt trace và nội dung help tĩnh | User | Minh bạch trạng thái và nguồn gốc giao dịch là hành vi cốt lõi. |

## 2.1. Actor catalogue

| Mã | Actor | Vai trò trong prototype | Boundary |
|---|---|---|---|
| ACT-01 | **User** | Tạo profile mô phỏng, cấu hình rule, tạo transaction mẫu, review, cancel, confirm và xem ledger. | Người sử dụng prototype; không thực hiện KYC, nạp tiền hoặc đặt lệnh thật. |
| ACT-02 | **Wallet Simulation** | Thành phần mô phỏng lớp ví; tạo/trả về transaction mẫu, áp dụng rule, tính round-up và cập nhật pending pot/ledger; không phải payment gateway thật. | Không giữ hoặc chuyển tiền thật; không xử lý payment settlement. |
| ACT-03 | **Investment Simulation Partner** | Nhận yêu cầu mô phỏng sau confirm và trả về simulated invested value/performance; không thực hiện đầu tư thật. | Không nhận tiền, custody tài sản, đặt lệnh hoặc cung cấp advice thật. |

> **Naming decision:** `Wallet Simulation` là tên chuẩn duy nhất trong Use Case và BPMN. Tên cũ `Payment Simulation Service` không dùng trong baseline mới.

Không thêm `Support/Admin` actor trong baseline này. `FAQ & Help` được coi là nội dung tĩnh. Actor này chỉ được bổ sung nếu scope sau này có live ticket, escalation, content administration hoặc back-office workflow.

---

# 3. Phạm vi chức năng và mức ưu tiên MVP

| Nhóm | Chức năng | Use Case | Ưu tiên | Trạng thái |
|---|---|---|---|---|
| Onboarding | Tạo demo identity/profile và xem simulation disclaimer | UC-DW-01 | MVP | In scope |
| Rule | Cấu hình initial rule, rounding method, cap và preview hypothetical | UC-DW-02 | MVP | In scope |
| Rule control | Activate, pause, resume và amend active rule | UC-DW-03 | MVP | In scope |
| Transaction | Tạo transaction mô phỏng và accrue round-up | UC-DW-04 | MVP | In scope |
| Pending pot | Xem pending entry, cancel entry và giữ history | UC-DW-05 | MVP | In scope |
| Investment review | Bắt đầu review, xem disclosure bắt buộc và confirm/leave pending | UC-DW-06 | MVP | In scope |
| Partner simulation | Nhận request và trả simulated invested value/performance | UC-DW-06 | MVP | In scope |
| Transparency | Dashboard, ledger detail, source transaction, formula, receipt và timestamp | UC-DW-07 | MVP | In scope |
| Education | How it works, partner information, FAQ/help content tĩnh | UC-DW-08 | MVP | In scope |
| Real wallet/payment | Kết nối tài khoản, thanh toán hoặc transfer thật | — | — | Out of scope |
| Real KYC/investment | KYC, suitability, order routing, custody, settlement hoặc profit guarantee | — | — | Out of scope |
| Live support/admin | Ticket, agent support, moderation hoặc quản trị nội dung | — | — | Out of scope |

---

# 4. Danh mục Use Case Digital Wallet

| Mã | Use Case | Actor chính | Nguồn / căn cứ | Mức ưu tiên |
|---|---|---|---|---|
| UC-DW-00 | Digital Wallet Simulation Workspace | User | Use Case Level 1 | MVP |
| UC-DW-01 | Create Demo Identity & Account Profile | User | Package A | MVP |
| UC-DW-02 | Configure Initial Round-Up Rule | User | Package B | MVP |
| UC-DW-03 | Manage Active Round-Up Rule | User | Package B | MVP |
| UC-DW-04 | Create Simulated Transaction & Accrue Round-Up | User, Wallet Simulation | Package B; money-state ledger | MVP |
| UC-DW-05 | Review or Cancel Pending Round-Up Entry | User | Package C | MVP |
| UC-DW-06 | Review Disclosure & Confirm Simulated Investment | User, Investment Simulation Partner | Package C | MVP |
| UC-DW-07 | View Money-State Dashboard, Inspect Ledger & View Simulated Investment Performance | User | Package D; UC07 | MVP |
| UC-DW-08 | Browse How It Works & FAQ/Help Content | User | Package D | MVP |

---

# 5. Business Rules dùng chung

| ID | Mô tả | Loại | Tier |
|---|---|---|---|
| BR-DW-01 | Tất cả profile, transaction, round-up, pending pot và investment value trong prototype đều là synthetic/simulated data. | Scope constraint | Fact |
| BR-DW-02 | Wallet Simulation Layer và Investment Simulation Layer phải có boundary, actor và state transition riêng. | Architecture constraint | Design Implication |
| BR-DW-03 | Prototype simplification: chỉ một active round-up rule được áp dụng tại một thời điểm trong demo profile; quyết định này vẫn là Open Decision nếu scope thay đổi. | Prototype simplification | Design Implication |
| BR-DW-04 | `Pause Round-Up` chỉ ngăn việc tạo round-up mới; không tự động hủy pending entries, không xóa history và không rút simulated investment. | State rule | Design Implication |
| BR-DW-05 | Review pending pot là hành động chủ động của User; hệ thống không được tự chuyển pending entry sang investment chỉ vì entry tồn tại. State hiển thị thống nhất là `Ready for review`; state này chưa phải invested. | Consent/state rule | Design Implication |
| BR-DW-06 | Không mô hình hóa minimum investment threshold trong baseline vì threshold chưa được chốt trong Discovery. | Scope constraint | Fact |
| BR-DW-07 | Trước khi confirm simulated investment, User phải được xem mandatory disclosure về simulation scope, partner information, fees/cost assumptions, risk và value variability. | Disclosure rule | Design Implication |
| BR-DW-08 | Mỗi ledger entry phải có liên kết về source transaction khi áp dụng, round-up formula/amount nếu có, trạng thái, thời điểm và event history phù hợp. | Transparency rule | Design Implication |
| BR-DW-09 | Cancel pending entry không xóa dấu vết lịch sử; hệ thống phải ghi cancellation event/receipt trong ledger. | Auditability rule | Design Implication |
| BR-DW-10 | `Preview Hypothetical Round-Up` là tùy chọn; nếu User không yêu cầu preview, User có thể tiếp tục cấu hình và review disclaimer. | Optional behavior | Design Implication |
| BR-DW-11 | `View Applied Round-Up Calculation` chỉ áp dụng cho ledger entry có round-up component; không phải entry nào cũng có calculation. | Conditional behavior | Design Implication |
| BR-DW-12 | FAQ/Help trong baseline là nội dung tĩnh; không ngầm tạo live support hoặc Support/Admin workflow. | Scope constraint | Design Implication |
| BR-DW-13 | Các quyết định về ngưỡng, persistence, notification, currency/rounding edge cases, cancel outcome và partner behavior chưa được coi là fact nếu chưa có quyết định mới. | Assumption control | Hypothesis |

---

# 6. Các điểm cần xác nhận trước khi chốt UI và FE

| ID | Quyết định cần xác nhận | Vì sao cần xác nhận | Tier hiện tại |
|---|---|---|---|
| OD-01 | Có hay không có minimum round-up/investment threshold? | Threshold từng xuất hiện trong tài liệu sớm nhưng chưa được đưa vào Personas/Decision Summary. | Hypothesis |
| OD-02 | Quy tắc rounding với số nguyên, decimal và currency khác nhau. | Ảnh hưởng formula và ledger display. | Hypothesis |
| OD-03 | Pending entry có thể cancel ở mọi thời điểm hay chỉ trước khi bắt đầu review? | Ảnh hưởng state transition và UI action availability. | Hypothesis |
| OD-04 | Sau confirm, simulated partner trả value ngay hay có trạng thái processing? | Ảnh hưởng BPMN, loading state và error state. | Hypothesis |
| OD-05 | Rule resume/amend có cần review disclosure lại không? | Ảnh hưởng consent và version history. | Hypothesis |
| OD-06 | Có notification khi pending pot có entry mới không? | Chưa có quyết định trong baseline. | Hypothesis |
| OD-07 | Demo data được reset thế nào giữa các phiên? | Ảnh hưởng onboarding và prototype demo script. | Hypothesis |
| OD-08 | Fees/cost assumptions hiển thị bằng số giả lập nào? | Không được tự đặt một mức phí như fact. | Hypothesis |
| OD-09 | Sau khi User cancel pending entry, số tiền mô phỏng được biểu diễn ở state nào và pending pot total thay đổi ra sao? | Ảnh hưởng trực tiếp đến post-cancel UI, ledger và calculation. | Hypothesis |
| OD-10 | Simulated invested value/performance được hiển thị ngay hay có processing state? | Ảnh hưởng đến loading, retry, partner-unavailable và performance history. | Hypothesis |

---

# 7. Đặc tả Use Case chi tiết

## UC-DW-00 — Digital Wallet Simulation Workspace

**Actor:** User.  
**Trigger:** User mở prototype workspace hoặc tiếp tục một demo session.  
**Mục tiêu:** Cung cấp một workspace duy nhất để User xem money-state, quản lý round-up rule, tạo transaction mẫu, review pending pot và truy xuất ledger.

### Preconditions

`PRE-00-01` User đã vào prototype session.  
`PRE-00-02` Hệ thống xác định được demo identity hoặc hiển thị trạng thái chưa có profile.  
`PRE-00-03` Hệ thống xác định simulation badge và phạm vi demo.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Mở workspace. |
| 2 | System | Hiển thị demo profile, simulation badge, rule state và money-state summary. |
| 3 | System | Hiển thị các vùng Dashboard, Round-Up Rule, Pending Pot, Ledger và Education/Help. |
| 4 | User | Chọn một mục tiêu; hệ thống mở detail trong cùng context thay vì tạo nhiều workspace rời. |
| 5 | System | Ghi nhận các event mô phỏng và giữ liên kết về object/state tương ứng. |

### Alternative flows và exceptions

`A-00-01 [Chưa có profile]` Hệ thống chuyển User tới Create Demo Identity thay vì hiển thị số liệu giả như dữ liệu đã tồn tại.  
`E-00-01 [Dữ liệu simulation unavailable]` Hệ thống hiển thị trạng thái unavailable/unknown, không trình bày dữ liệu cũ như giá trị hiện tại.

### Postconditions

Workspace hiển thị đúng phạm vi simulation, actor boundary và money-state hiện tại của demo session. Không có dữ liệu tài chính thật được tạo hoặc xử lý.

### Requirements liên quan

`FR-DW-00-01` Workspace phải hiển thị simulation badge và trạng thái hiện tại.  
`FR-DW-00-02` Các action chính phải truy cập được mà không buộc User đi qua menu không liên quan.

---

## UC-DW-01 — Create Demo Identity & Account Profile

**Actor:** User.  
**Trigger:** User chưa có demo profile hoặc chọn tạo lại profile.  
**Mục tiêu:** Tạo một profile synthetic để sử dụng prototype mà không thực hiện KYC thật.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Chọn Create Demo Profile. |
| 2 | System | Hiển thị form identity tối thiểu và thông báo simulation-only. |
| 3 | User | Nhập/chọn dữ liệu synthetic theo form. |
| 4 | System | Tạo demo identity, gắn simulation badge và khởi tạo trạng thái wallet trống. |
| 5 | System | Hiển thị workspace với empty states rõ ràng. |

### Rules và exceptions

`BR-DW-01`, `BR-DW-13` áp dụng. Nếu User nhập dữ liệu thiếu hoặc không hợp lệ, hệ thống hiển thị lỗi tại field và không gọi KYC/payment service thật.

### Acceptance signals

Profile được tạo mà không có ngôn ngữ khiến User hiểu đây là account đã KYC hoặc ví đang giữ tiền thật. Dashboard ban đầu phải phân biệt `No transactions`, `No pending entries` và `Rule inactive`.

---

## UC-DW-02 — Configure Initial Round-Up Rule

**Actor:** User.  
**Trigger:** User chọn thiết lập round-up rule lần đầu.  
**Mục tiêu:** Thiết lập rule mô phỏng và, nếu muốn, xem trước cách tính.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Mở Round-Up Rule setup. |
| 2 | System | Hiển thị rule inputs, simulation disclaimer và cách tính minh họa. |
| 3 | User | Chọn rounding method và thiết lập cap trong phạm vi MVP; giá trị cụ thể của cap vẫn là decision cần xác nhận. |
| 4 | User | Tại gateway `Preview requested?`, chọn preview hoặc tiếp tục không preview. |
| 5a | System | Nếu Yes, hiển thị `Preview Hypothetical Round-Up`, sau đó quay lại cấu hình. |
| 5b | System | Nếu No, chuyển sang review rule và disclosure cần thiết. |
| 6 | User | Lưu cấu hình initial rule. |
| 7 | System | Tạo rule draft/ready state và hiển thị timestamp/version mô phỏng. |

### Alternative flows

`A-02-01 [Preview requested]` Preview chỉ dùng ví dụ giả định, không tạo transaction hoặc pending pot.  
`A-02-02 [Cap value chưa được quyết định]` UI vẫn phải có cap control trong MVP, nhưng không được tự đặt một con số như fact; dùng placeholder hoặc demo value được đánh dấu là giả lập cho đến khi có decision.

### Acceptance signals

Preview không làm thay đổi ledger. User phân biệt được hypothetical calculation với applied calculation của transaction đã phát sinh.

---

## UC-DW-03 — Manage Active Round-Up Rule

**Actor:** User.  
**Trigger:** User quản lý rule đã tạo.  
**Mục tiêu:** Activate, pause, resume hoặc amend rule trong phạm vi demo.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Mở rule control từ Dashboard hoặc Rule screen. |
| 2 | System | Hiển thị rule version, state và history. |
| 3 | User | Chọn Activate, Pause, Resume hoặc Amend. |
| 4 | System | Kiểm tra điều kiện demo và tạo rule event/receipt. |
| 5 | System | Cập nhật rule state và hiển thị timestamp. |

### Business rules

Pause chỉ ảnh hưởng đến transaction mô phỏng mới. Pending entries hiện có vẫn giữ nguyên; history không bị xóa; simulated invested value không bị rút. Resume/amend không được tự động tạo transaction hoặc pending pot.

### Exceptions

Nếu rule không thể cập nhật, hệ thống giữ state cũ, hiển thị reason và không tạo event thành công giả.

---

## UC-DW-04 — Create Simulated Transaction & Accrue Round-Up

**Actors:** User, Wallet Simulation.  
**Trigger:** User tạo một transaction mẫu.  
**Mục tiêu:** Mô phỏng chuỗi transaction → round-up accrued → pending pot và ghi đủ traceability. Nếu rule-state là `active`, hệ thống mới accrue round-up mới; rule-state `paused` không ngăn việc tạo transaction mô phỏng nếu transaction simulator vẫn được phép chạy.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Chọn Create Simulated Transaction. |
| 2 | Wallet Simulation | Trả về transaction mẫu theo input demo. |
| 3 | Wallet Simulation | Ghi receipt, amount và timestamp của simulated transaction. |
| 4 | Wallet Simulation | Tính applied round-up theo rule đang active. |
| 5 | Wallet Simulation | Ghi formula, round-up amount và timestamp; tạo round-up accrued event. |
| 6 | Wallet Simulation | Cộng amount vào pending pot mô phỏng và ghi source link về transaction. |
| 7 | System | Hiển thị ledger trail: transaction → applied round-up → pending pot. |

### Alternative flows

`A-04-01 [Rule inactive/paused]` Hệ thống có thể tạo transaction mô phỏng nếu transaction simulator được phép, nhưng không accrue round-up mới; ledger phải giải thích rõ không có round-up component. Pause chỉ chặn round-up mới, không tự động hủy pending entry hiện có.  
`A-04-02 [Không áp dụng round-up]` Transaction vẫn có receipt; `View Applied Round-Up Calculation` không xuất hiện nếu entry không có component phù hợp.

### Exceptions

`E-04-01 [Wallet Simulation unavailable]` Không tạo transaction giả thành công; hiển thị trạng thái simulation unavailable.  
`E-04-02 [Input không hợp lệ]` Không ghi ledger event thành công.

---

## UC-DW-05 — Review or Cancel Pending Round-Up Entry

**Actor:** User.  
**Trigger:** User mở pending pot và chọn một entry.  
**Mục tiêu:** Xem nguồn gốc pending entry, bắt đầu review hoặc cancel entry mà không mất lịch sử.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Mở Pending Pot. |
| 2 | System | Hiển thị entry, source transaction, accrued amount, timestamp và state. |
| 3 | User | Chọn `Start Review` hoặc `Cancel Entry`. |
| 4a | User/System | Nếu Cancel, hệ thống ghi cancellation event/receipt và giữ history; post-cancel balance representation phải tuân theo OD-09. |
| 4b | User/System | Nếu Start Review, hệ thống ghi nhận User-initiated review và đánh dấu entry `Ready for review`. |
| 5 | System | Hiển thị kết quả và action tiếp theo phù hợp. |

### Distinction bắt buộc

`Cancel Pending Round-Up Entry` là hủy một entry đang pending. `Leave Funds in Pending Pot` là quyết định tại review gate sau khi User đã xem disclosure nhưng không confirm simulated investment. Hai hành động không được gộp thành một nhánh.

### Exceptions

Entry đã cancelled không được cancel lần nữa; lịch sử vẫn có thể drill down. Pause rule không tự động thực hiện UC-DW-05. UI không được tự quyết định pending total sau cancel nếu OD-09 chưa được chốt; phải dùng trạng thái pending/unknown hoặc demo behavior được đánh dấu rõ.

---

## UC-DW-06 — Review Disclosure & Confirm Simulated Investment

**Actors:** User, Investment Simulation Partner.  
**Trigger:** User bắt đầu review một pending entry.  
**Mục tiêu:** Cho User xem mandatory disclosure và quyết định có thực hiện investment simulation hay giữ funds pending.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Mở pre-investment review từ pending entry đã sẵn sàng để review. |
| 2 | Wallet Simulation | Hiển thị source transaction, round-up amount, pending state và review context. |
| 3 | Wallet Simulation | Hiển thị mandatory disclosure: simulation scope, partner information, fees/cost assumptions, risk và value variability. |
| 4 | User | Chọn `Confirm Simulation?`. |
| 5a | User/System | Nếu No, ghi nhận `Leave Funds in Pending Pot`; không gửi request sang partner. |
| 5b | Investment Simulation Partner | Nếu Yes, nhận simulated investment request. |
| 6 | Investment Simulation Partner | Trả về simulated invested value/performance theo dữ liệu mô phỏng. |
| 7 | Wallet Simulation | Cập nhật ledger state, value/performance history và liên kết về review event. |

### Exceptions

Nếu partner simulation unavailable, hệ thống không tạo invested value giả; entry giữ trạng thái phù hợp và hiển thị retry/leave pending. Không được hiển thị kết quả như lợi nhuận thực tế hoặc cam kết giá trị.

### Acceptance signals

User phải có thể trả lời được: tiền mô phỏng xuất phát từ đâu, đang ở state nào, điều gì xảy ra khi confirm và điều gì xảy ra khi không confirm.

---

## UC-DW-07 — View Money-State Dashboard, Inspect Ledger & View Simulated Investment Performance

**Actor:** User.  
**Trigger:** User mở Dashboard hoặc chọn một ledger entry.  
**Mục tiêu:** Xem tổng quan trạng thái, drill down đến nguồn gốc, công thức, timestamp và history, đồng thời xem simulated invested value/performance mà không nhầm với wallet balance hoặc available cash.

### Normal flow

| Bước | Actor | Hành động |
|---|---|---|
| 1 | User | Mở Money-State Dashboard. |
| 2 | System | Hiển thị theo thứ tự: Wallet — simulated spending balance; Round-up pending pot — not invested; Simulated invested value — may rise or fall; ba ledger updates gần nhất; và controls gồm rule state, remaining cap nếu có, cùng Review Pending Pot. |
| 3 | User | Chọn ledger entry hoặc state card. |
| 4 | System | Hiển thị detail, source transaction và history. |
| 5 | System | Nếu entry có round-up component, hiển thị applied formula; nếu không, hiển thị lý do không áp dụng. |
| 6 | User | Chọn simulated invested value nếu muốn xem value history/performance, source entries và risk label; sau đó quay lại dashboard mà không mất context. |

### Rules

Dashboard không được gom pending pot và simulated invested value thành một số dư duy nhất nếu làm mất state distinction. Mọi số liệu phải mang nhãn `simulated` hoặc `demo` phù hợp.

---

## UC-DW-08 — Browse How It Works & FAQ/Help Content

**Actor:** User.  
**Trigger:** User mở Education/Help.  
**Mục tiêu:** Hiểu cách round-up, pending pot, disclosure, partner simulation và ledger hoạt động.

### Normal flow

User chọn topic; hệ thống hiển thị nội dung tĩnh phù hợp. Nội dung không tạo transaction, không thay đổi state và không mở live support workflow.

### Design constraint

Các topic `How It Works`, `Partner Information`, `Risk & Legal Context`, `FAQ` và `Help` là content views. Chỉ thêm Support/Admin actor khi scope được mở rộng bằng quyết định mới.

---

# 8. Yêu cầu hệ thống

Các yêu cầu dưới đây được viết theo cấu trúc FR của tài liệu P1. “Design Implication” nghĩa là yêu cầu dùng cho prototype theo quyết định thiết kế hiện tại; không phải tuyên bố về hệ thống production.

| FR ID | Statement | Source / tier |
|---|---|---|
| FR-DW-00-01 | Workspace phải hiển thị simulation badge, demo profile và rule state rõ ràng. | UC-DW-00; Design Implication |
| FR-DW-00-02 | Workspace phải tách các vùng Dashboard, Rule, Pending Pot, Ledger và Education/Help nhưng giữ được context. | Use Case Pack; Design Implication |
| FR-DW-01-01 | Hệ thống phải tạo demo identity bằng synthetic data và không gọi KYC thật. | UC-DW-01; Fact / Scope constraint |
| FR-DW-02-01 | User phải cấu hình initial round-up rule và xem simulation disclaimer trước khi activate. | UC-DW-02; Design Implication |
| FR-DW-02-02 | Preview hypothetical phải là tùy chọn và không tạo ledger event. | UC-DW-02; Design Implication |
| FR-DW-03-01 | Hệ thống phải hỗ trợ activate, pause, resume và amend rule trong demo. | UC-DW-03; Use Case Pack |
| FR-DW-03-02 | Pause phải hiển thị rule state là paused và không hủy pending entries. | BR-DW-04; Design Implication |
| FR-DW-04-01 | Hệ thống phải ghi receipt, amount và timestamp của simulated transaction. | UC-DW-04; Design Implication |
| FR-DW-04-02 | Hệ thống phải ghi applied formula, round-up amount, timestamp và source link nếu có. | BR-DW-08; Design Implication |
| FR-DW-05-01 | User phải có thể review hoặc cancel pending entry; cancellation không xóa history. | UC-DW-05; Design Implication |
| FR-DW-06-01 | Mandatory disclosure phải được hiển thị trước confirm simulated investment. | BR-DW-07; Design Implication |
| FR-DW-06-02 | Nếu User không confirm, funds phải remain in pending pot và không gửi request sang partner. | UC-DW-06; Fact / Design Implication |
| FR-DW-06-03 | Chỉ sau confirm hệ thống mới gửi simulated request đến Investment Simulation Partner. | UC-DW-06; Design Implication |
| FR-DW-07-01 | User phải drill down từ ledger entry về source transaction, formula và event history khi applicable. | UC-DW-07; Design Implication |
| FR-DW-07-02 | Applied calculation chỉ hiển thị khi entry có round-up component. | BR-DW-11; Design Implication |
| FR-DW-07-03 | User phải có thể mở simulated invested value/performance, xem source entries, history và risk/value-variability label; nội dung không được hiển thị như available cash hoặc guaranteed return. | UC-DW-07; Design Implication |
| FR-DW-08-01 | FAQ/Help phải là static content trong baseline và không tạo live support workflow. | UC-DW-08; Design Implication |
| FR-DW-09-01 | Hệ thống không được trình bày simulated value như giá trị đầu tư hoặc lợi nhuận thật. | Legal scope; Fact / Scope constraint |
| FR-DW-09-02 | Khi dữ liệu simulation unavailable, UI phải hiển thị trạng thái unavailable/unknown thay vì dữ liệu cũ như hiện tại. | Transparency principle; Design Implication |

---

# 9. Yêu cầu thiết kế UI

Tài liệu P1 đặt UI element sau Use Case và Functional Requirements. Digital Wallet áp dụng cùng thứ tự để bảo đảm UI là kết quả của state model, không phải danh sách màn hình độc lập.

| ID | UI element / context | Yêu cầu thiết kế |
|---|---|---|
| ELMT-DW-0001 | Simulation context header | Hiển thị demo profile, `Simulation Only`, rule state và thời điểm cập nhật. |
| ELMT-DW-0002 | Money-state dashboard | Theo đúng hierarchy: wallet simulated spending balance, pending pot not invested, simulated invested value, recent ledger activity và controls gồm rule state, remaining cap và review pending pot. Tách money-state khỏi rule-state. |
| ELMT-DW-0003 | Round-up rule panel | Hiển thị current rule, version, cap nếu có, active/paused state và actions hợp lệ. |
| ELMT-DW-0004 | Hypothetical preview panel | Đánh dấu `Example only`; không làm người dùng hiểu preview là transaction đã áp dụng. |
| ELMT-DW-0005 | Simulated transaction receipt | Hiển thị amount, source, timestamp và simulation label. |
| ELMT-DW-0006 | Ledger detail drawer | Hiển thị state history, source transaction, formula/amount/timestamp và cancellation event nếu có. |
| ELMT-DW-0007 | Pending pot review surface | Hiển thị pending entry, Start Review, Cancel Entry và trạng thái history. |
| ELMT-DW-0008 | Mandatory disclosure gate | Hiển thị simulation scope, partner, fees/cost assumptions, risk và value variability trước Confirm. |
| ELMT-DW-0009 | Confirm / Leave Pending actions | Hai action phải có wording khác nhau; Leave Pending không được đổi thành Cancel Entry. |
| ELMT-DW-0010 | Simulated value/performance card | Hiển thị rõ `Simulated`, value history/performance, source entries, risk/value-variability label và không dùng copy hứa hẹn lợi nhuận, bảo đảm value hoặc coi đây là available cash. |
| ELMT-DW-0011 | Education/help content | Static content view cho How It Works, Partner Information, FAQ và Help. |

## 9.1. Trạng thái màn hình tối thiểu

| Context | Empty / normal / error states cần thiết |
|---|---|
| Dashboard | No profile, no transaction, no pending entry, simulated value available/unavailable. |
| Rule | Not configured, draft, active, paused, amended version. |
| Transaction | Receipt created, round-up applied, no round-up component, simulation unavailable. |
| Pending pot | Pending entry available, `Ready for review`, cancelled entry in history, no pending entries và post-cancel representation theo OD-09. |
| Review | Disclosure unread, `Ready for review`, ready to confirm, leave pending, partner unavailable và processing nếu OD-10 được chốt. |
| Ledger | Full trace, partial trace, unknown source or unavailable simulation data. |

---

# 10. Mã lỗi, empty state và recovery

Các mã dưới đây là mã đề xuất cho prototype, tương tự nguyên tắc mã lỗi trong tài liệu P1. Chúng chưa phải error catalogue của production.

| Mã | Tình huống | UI response | Recovery |
|---|---|---|---|
| ERR-DW-001 | Chưa có demo profile | Hiển thị Create Demo Profile và Simulation Only. | Tạo profile hoặc quay lại intro. |
| ERR-DW-002 | Rule inactive/paused khi User cố accrue round-up | Giải thích không có round-up mới được tạo. | Activate/resume rule hoặc tiếp tục transaction không có round-up. |
| ERR-DW-003 | Transaction input không hợp lệ | Inline validation tại field. | Sửa input; không ghi success event. |
| ERR-DW-004 | Wallet Simulation unavailable | Hiển thị unavailable, không tạo receipt giả. | Retry hoặc dùng dữ liệu demo đã được đánh dấu rõ nếu scope cho phép. |
| ERR-DW-005 | Không có pending entry | Empty state, không hiển thị threshold giả. | Tạo transaction mô phỏng khi rule active. |
| ERR-DW-006 | Investment Simulation Partner unavailable | Giữ review/pending state; không tạo invested value giả. | Retry hoặc Leave Funds in Pending Pot. |
| ERR-DW-007 | Ledger source/formula unavailable | Hiển thị unknown/partial trace. | Không suy đoán giá trị; cho phép xem event history còn lại. |
| ERR-DW-008 | Preview không hợp lệ | Không tạo ledger event; hiển thị lý do. | Sửa rule input hoặc bỏ preview. |

---

# 11. Yêu cầu phi chức năng cho prototype

| NFR ID | Yêu cầu | Tier |
|---|---|---|
| NFR-DW-01 Transparency | Mỗi state và value phải có nhãn đủ rõ để User hiểu đây là mô phỏng và biết nguồn gốc của entry. | Design Implication |
| NFR-DW-02 State consistency | Cùng một state phải dùng cùng tên giữa Dashboard, Ledger, BPMN và Wireframe. | Design Implication |
| NFR-DW-03 Synthetic data isolation | Không dùng dữ liệu cá nhân, tài khoản, thanh toán hoặc investment credential thật trong prototype. | Fact / Scope constraint |
| NFR-DW-04 Auditability | Các event quan trọng phải có timestamp và source link khi applicable. | Design Implication |
| NFR-DW-05 Error honesty | Không hiển thị dữ liệu cũ như realtime/hiện tại khi simulation service unavailable. | Design Implication |
| NFR-DW-06 Accessibility | State, risk, fee và simulation badge không chỉ được phân biệt bằng màu; text label phải luôn có mặt. | Design Implication |
| NFR-DW-07 Responsive prototype | Dashboard, ledger detail và disclosure gate phải đọc được ở desktop portfolio viewport và mobile-width reference. | Hypothesis / Design Implication |
| NFR-DW-08 Scope safety | Copy và UI không được dùng ngôn ngữ khiến User hiểu đây là lời khuyên đầu tư, lợi nhuận bảo đảm hoặc giao dịch đã settlement. | Fact / Scope constraint |
| NFR-DW-09 Interaction clarity | Confirm, Leave Pending và Cancel Entry phải là ba action khác nhau về label, confirmation và post-state. | Design Implication |

---

# 12. Traceability và handoff

| Giai đoạn | Artefact | Handoff chính |
|---|---|---|
| Discovery | Legal, Competitive, Personas, User Journey, Decision Summary | Scope, actors, pain points, hypotheses, two-layer boundary và money-state ledger. |
| Use Case | Level 1 + Package A–D | User goals, actor boundary, include/extend/generalization và coverage. |
| BPMN | Main flow, pending review/exception và rule control | Trình tự, gateway, state transition, cancel/confirm/pause semantics. |
| Wireframe/UI | Screen inventory, low/mid-fidelity wireframes và state matrix | Dashboard, rule setup, receipt, pending review, disclosure, ledger và education. |
| Specification | Tài liệu này, screen/state requirements và acceptance criteria | Cơ sở để triển khai prototype FE mà không tự suy diễn. |
| Front-end prototype | UI code, synthetic data và interaction demo | Chỉ triển khai simulation-only; không mở rộng thành production financial system. |

## 12.1. Điều kiện trước khi bắt đầu FE

Front-end chưa nên bắt đầu chỉ vì BPMN đã render được. Tối thiểu cần chốt screen inventory, state matrix, wording của Simulation Only/disclosure, action availability theo state, error/empty states và acceptance criteria cho các luồng confirm, leave pending, cancel entry và pause. Nếu code trước các quyết định này, FE sẽ tự biến Hypothesis thành tính năng.

---

# 13. Acceptance criteria ở cấp prototype

| ID | Acceptance criterion |
|---|---|
| AC-DW-01 | Người dùng nhận biết được đây là simulation-only ngay từ onboarding và trong workspace. |
| AC-DW-02 | Người dùng phân biệt được hypothetical preview với applied round-up calculation của transaction đã phát sinh. |
| AC-DW-02a | Người dùng phân biệt được money-state `Ready for review` với rule-state `Paused`; simulated investment hoàn tất không tự làm rule chuyển sang paused. |
| AC-DW-03 | Người dùng drill down được từ pending entry về source transaction, amount, formula và timestamp khi applicable. |
| AC-DW-04 | Cancel Entry tạo history event và không bị gộp với Leave Funds in Pending Pot. |
| AC-DW-05 | Leave Funds in Pending Pot không gửi request sang Investment Simulation Partner. |
| AC-DW-05a | Cancel Pending Entry và Leave Funds in Pending Pot có label, confirmation và post-state khác nhau; pending total sau cancel chỉ hiển thị theo decision OD-09. |
| AC-DW-06 | Confirm chỉ xảy ra sau mandatory disclosure; kết quả sau đó được ghi là simulated value/performance. |
| AC-DW-07 | Pause không hủy pending entry, không xóa history và không làm mất simulated invested value. Pause chỉ chặn round-up mới sau effective time. |
| AC-DW-08 | Khi partner/payment simulation unavailable, hệ thống không tạo hoặc hiển thị kết quả giả như success. |
| AC-DW-09 | Cap là một control của MVP, nhưng không được tự đặt giá trị cap như fact khi decision chưa được chốt; minimum threshold không được hiển thị như rule bắt buộc nếu chưa có decision mới. |
| AC-DW-10 | Static FAQ/Help không tạo impression rằng có live support/admin workflow. |

---

## 13.1. Quyết định cấu trúc Use Case cần truy vết

`UC-DW-07` chủ đích gộp ba capability trong Use Case Pack: `View Money-State Dashboard`, `Inspect Ledger Entry Details` và `View Simulated Investment Performance`. Lý do gộp là cả ba đều là các read/inspect surface xoay quanh cùng một transparency model và cùng một actor User; chúng không tạo ra một state transition nghiệp vụ mới. Trong tài liệu UI, ba capability vẫn phải được thể hiện thành các screen/card/detail surface riêng và có acceptance criteria riêng, không được hiểu là một màn hình duy nhất.

Đây là **Design Implication**, không phải claim rằng ba capability vốn là một Use Case duy nhất trong source diagram. Nếu cần đặc tả riêng cho implementation hoặc test, có thể tách thành các sub-flow dưới UC-DW-07 mà không thay đổi scope MVP.

# 14. Tài liệu tham chiếu

| Ref | Tài liệu | Vai trò |
|---|---|---|
| [1] | `P1_Portal_Dieu_phoi_vien_Dac_ta_UseCase_v0.1.docx` | Mẫu cấu trúc đặc tả: core decisions, workspace, scope, catalogue, business rules, detailed use case, FR, UI, errors, NFR và handoff. |
| [2] | `discovery_decision_summary_en.md` | Scope, decision summary, Fact/Design Implication/Hypothesis và handoff. |
| [3] | `personas_user_journey_map_en.md` | Proto-personas, user journey, pending/review/confirm/cancel/pause logic và acceptance signals. |
| [4] | `digital_wallet_legal_regulatory_considerations.md` | Hai lớp wallet/investment, partner-based model và simulation boundary. |
| [5] | `digital_wallet_use_case_pack.puml` | Use Case source-of-truth: Overview và Package A–D. |
| [6] | `digital_wallet_bpmn_workspace_v2.drawio.xml` | BPMN-style workspace draft: Flow Map, Main Flow, Pending Review và Rule Control. |

---

## Kết luận

Tài liệu này tái sử dụng **cấu trúc và mức độ đặc tả** của tài liệu P1, nhưng không sao chép mô hình nghiệp vụ của P1. Với Digital Wallet, trọng tâm được chuyển sang synthetic profile, round-up rule, pending pot, mandatory disclosure, simulated investment, money-state ledger và state transparency.

Bản v0.1 này đủ làm cầu nối từ Discovery/Use Case/BPMN sang Wireframe/UI. Tuy nhiên, các mục được đánh dấu **Hypothesis** vẫn cần được kiểm chứng hoặc quyết định trước khi xem là yêu cầu bắt buộc. Đặc biệt, tài liệu không được dùng để suy ra rằng prototype đã có khả năng vận hành ví điện tử, thanh toán hoặc đầu tư thật.
