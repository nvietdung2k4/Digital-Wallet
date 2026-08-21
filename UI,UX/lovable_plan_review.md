# Review kế hoạch Lovable — Digital Wallet Interactive Prototype

**Ngày review:** 2026-08-19  
**Artefact được review:** `Kếhoạch.txt`  
**Baseline:** `digital_wallet_wireframe_ui_handoff_v0.1_vi.md`, `digital_wallet_use_case_spec_v0.1_vi.md`  
**Phạm vi:** Portfolio prototype, simulation-only; không phải hệ thống tài chính thực tế.

## 1. Kết luận điều hành

Kế hoạch Lovable **bám rất sát UI Handoff Pack v0.1** và có thể dùng làm đầu vào để tạo một **interactive controlled prototype** bao phủ S-00 đến S-13. Kế hoạch đã giữ đúng các nguyên tắc quan trọng nhất: tách money-state khỏi rule-state, không hiển thị `total available cash`, review gate do User chủ động, tách `Cancel Entry` khỏi `Leave Funds in Pending Pot`, giữ simulation-only boundary và dùng synthetic fixture.

Tuy nhiên, kế hoạch hiện đang tự gọi sản phẩm là **Low-Fidelity Wireframe Web** nhưng phần kỹ thuật lại mô tả một ứng dụng có route thật, reducer, persistent localStorage, state switcher và các state transition có thể thao tác. Vì vậy, tên và mục tiêu nên được chuẩn hóa thành:

> **Digital Wallet — Interactive Low-to-Mid-Fidelity Portfolio Prototype**

Không nên hiểu kế hoạch này là production Front-end hoặc system implementation. Có thể triển khai prototype ngay, nhưng cần vá một số điểm trước khi đưa cho Lovable để tránh AI tự diễn giải sai state transition hoặc biến Open Decision thành requirement.

| Mức đánh giá | Kết quả |
|---|---|
| Phù hợp với simulation-only scope | **Đạt** |
| Bao phủ 14 screen S-00–S-13 | **Đạt** |
| Tách money-state/rule-state | **Đạt** |
| Route S-01 → S-02 → Dashboard/Rule Setup | **Đạt** |
| Review/confirm/leave/cancel semantics | **Đạt về nguyên tắc; cần viết lại transition cho rõ** |
| Fixture và local prototype state | **Đạt; cần đánh dấu Reset/State Switcher là demo controls** |
| Responsive/mobile | **Thiếu trong kế hoạch Lovable** |
| Sẵn sàng cho prototype | **Đạt sau khi áp dụng các chỉnh sửa P0/P1 dưới đây** |
| Sẵn sàng cho production FE | **Chưa đạt và không nằm trong scope hiện tại** |

## 2. Những phần kế hoạch đã làm đúng

Kế hoạch đã bao phủ đúng toàn bộ screen inventory S-00 đến S-13. Route `S-01 Demo Onboarding → S-02 Simulation Disclaimer → S-03 Dashboard hoặc S-04 Rule Setup` đã được mô tả rõ, khắc phục đúng điểm mơ hồ trước đây của UI Handoff.

Phần nguyên tắc nghiệp vụ cũng trung thành với baseline. Kế hoạch nêu riêng money-state `wallet → transaction posted → round-up accrued → pending pot → ready for review → simulated invested value` và rule-state `not configured → active → paused → resumed/amended`. Đây là cách biểu diễn đúng; không được gộp hai chuỗi này thành một progress bar duy nhất.

Kế hoạch cũng ghi đúng review gate: `Start Review` chỉ tạo `Ready for review`; chỉ `Confirm Simulation` mới gọi `Investment Simulation Partner`. Việc phân biệt `Cancel Entry` và `Leave Funds in Pending Pot` cũng được ghi rõ về label, confirmation, receipt và post-state.

Việc sử dụng fixture F-01 đến F-10 là phù hợp với mục đích portfolio. Các giá trị như `VND 2,450,000`, `VND 47,000` và sáu entry tổng `VND 18,000` phải tiếp tục được ghi là synthetic fixture, không được biến thành threshold, fee policy, return assumption hoặc production rule.

## 3. Các điểm cần sửa trước khi triển khai

### 3.1. P0 — Viết lại state transition thành các nhánh riêng

Dòng kế hoạch hiện tại mô tả:

> `tạo transaction → accrue round-up (nếu rule active) → pending entry → start review → confirm/leave/cancel → invested value`

Cách viết này vẫn có thể khiến AI hiểu rằng `confirm`, `leave` và `cancel` là các bước tuần tự trong một flow duy nhất. Chúng là các nhánh khác nhau và phải được viết lại như sau:

```text
Create simulated transaction
  ├─ rule-state = Active
  │    ├─ Transaction posted
  │    ├─ Round-up accrued
  │    └─ Pending pot
  │
  └─ rule-state = Paused
       ├─ Transaction posted
       └─ No new round-up component

Pending pot
  ├─ Start Review
  │    └─ Ready for review
  │         ├─ Confirm Simulation
  │         │    └─ Investment Simulation Partner
  │         │         ├─ Simulated invested value
  │         │         └─ Unavailable / keep recoverable state
  │         └─ Leave Funds in Pending Pot
  │              └─ Pending pot unchanged
  │
  └─ Cancel Entry
       └─ Cancelled + cancellation receipt + history retained
```

`Investment Simulation Partner` chỉ được gọi trên nhánh `Confirm Simulation`; không được gọi khi User tạo transaction, mở Pending Pot, Start Review, Leave Pending hoặc Cancel Entry.

### 3.2. P0 — Bổ sung post-state của Cancel Entry

Kế hoạch đã nêu `Cancel Entry`, nhưng phần state transition chưa ghi rõ kết quả cuối là `Cancelled`. Cần bảo đảm prototype tạo được một cancellation event/receipt, giữ source history và không cho cancel lại entry đã cancelled. Cách hiển thị subtotal sau cancel vẫn phải gắn nhãn `OD-09`, không tự quyết định bằng code.

### 3.3. P0 — Bổ sung NFR-DW-07 vào kế hoạch triển khai

UI Handoff đã đưa responsive/mobile vào mức `Hypothesis / Design Implication`, nhưng kế hoạch Lovable chưa nhắc đến nó. Cần thêm yêu cầu tối thiểu:

```text
Responsive reference:
- Dashboard, Ledger Entry Detail và Simulation Disclaimer phải đọc được ở desktop portfolio viewport và mobile-width reference.
- Không tự đặt breakpoint hoặc pixel requirement chưa được chốt.
- Nếu có responsive behavior trong prototype, ghi rõ đó là Hypothesis/Design Implication.
- Kiểm tra không làm mất Simulation Only badge, state label, disclosure text hoặc action CTA khi viewport hẹp.
```

Đây không có nghĩa là phải xây production-grade responsive system. Nó chỉ yêu cầu prototype không bị vỡ khi trình bày ở desktop và mobile-width reference.

### 3.4. P1 — Đánh dấu Reset Demo là quyết định tạm thời

Việc thêm `Reset Demo` là hợp lý để trình diễn prototype và đang khớp OD-07. Tuy nhiên, không nên viết như thể `Reset Demo` đã là product requirement. Cần dùng label hoặc annotation:

```text
Reset Demo — temporary portfolio control
Open Decision OD-07: persistence/reset behavior is not a production requirement.
This action clears synthetic local demo data only.
```

Nút reset nên có confirmation và không được mô phỏng hành động xóa dữ liệu tài chính thật.

### 3.5. P1 — Giới hạn State Switcher trong annotation panel

State switcher là một công cụ tốt để reviewer xem nhanh các state, nhưng nó không phải chức năng người dùng trong product flow. Lovable cần đặt nó trong `Annotation Panel`, có toggle bật/tắt, và ghi rõ:

> `Demo inspection control — not a user-facing product feature.`

State switcher không được xuất hiện như một primary navigation item và không được làm thay đổi semantics của flow chính mà không có annotation.

### 3.6. P1 — Bổ sung các route exit còn thiếu trong kế hoạch

Danh sách route chính đã đủ, nhưng để AI không tự đoán navigation cần ghi thêm các exit tối thiểu:

| Screen | Exit bắt buộc |
|---|---|
| S-02 | Acknowledge → Dashboard hoặc Rule Setup |
| S-04 | Save/Activate → Dashboard; Preview → S-05; Cancel → previous context |
| S-05 | Back to S-04; không ghi ledger |
| S-06 | Action receipt → Dashboard/Rule Control; không mất history |
| S-07 | Submit → S-08; Cancel → Dashboard/previous context |
| S-08 | View Ledger Detail → S-10; Back → Dashboard |
| S-09 | Start Review → S-11; Cancel Entry → cancellation receipt/history |
| S-11 | Confirm → S-12 hoặc unavailable; Leave Pending → S-09 |
| S-12 | View Source → S-10; Dashboard → S-03 |
| S-13 | Topic selected → topic content; Back → previous context |

Đây là navigation behavior cho prototype, không phải yêu cầu backend.

## 4. Review phần kỹ thuật

TanStack Start, file-based routes, một reducer store, fixture file, shared components và localStorage đều phù hợp với một client-side portfolio prototype. Tuy nhiên, đây là **implementation choice**, không phải system requirement đã được xác nhận trong Use Case Spec. Nếu Lovable chọn stack tương đương mà vẫn giữ đúng route, state và acceptance criteria thì không tạo scope change.

| Thành phần kỹ thuật | Đánh giá | Điều kiện |
|---|---|---|
| File-based routes | Phù hợp | Route phải map rõ với S-00–S-13 |
| `demo-store.ts` reducer | Phù hợp | State transition phải giữ đúng nhánh và post-state |
| `localStorage` | Phù hợp cho prototype | Chỉ lưu synthetic data; không được mô tả là persistence tài chính |
| `Reset Demo` | Phù hợp cho demo | Phải gắn OD-07 và có confirmation |
| State switcher | Phù hợp cho review | Chỉ nằm trong annotation/debug panel |
| Shared components | Phù hợp | Không được làm mất screen-specific state/error/disclosure |
| Không backend/Cloud | Phù hợp và nên giữ | Không gọi external payment/investment service |
| `head()`/OG metadata | Không gây rủi ro | Không phải tiêu chí nghiệm thu chính của prototype |

## 5. Những điều kế hoạch không được tự thêm

Lovable không được tự thêm đăng nhập thật, KYC, bank linking, QR payment, payment credential, số dư có thể rút, withdrawal, real investment account, live partner API, real fee calculation, guaranteed return, minimum investment threshold hoặc live support/admin workflow.

Lovable cũng không được tự quyết định giá trị cap, fee, post-cancel total, disclosure khi resume/amend, Dashboard notification badge hoặc persistence/reset policy. Những phần này phải được hiển thị như `Open Decision`, `Example` hoặc `Hypothesis`.

## 6. Phiên bản kế hoạch nên gửi cho Lovable

Có thể giữ phần lớn kế hoạch hiện tại nhưng nên đổi tiêu đề và thay đoạn state/data bằng nội dung sau:

```text
Digital Wallet — Interactive Low-to-Mid-Fidelity Portfolio Prototype (S-00 → S-13)

Build a clickable, client-side portfolio prototype, not a production financial system.
All data is synthetic. Do not add real KYC, bank linking, payment processing,
withdrawal, live partner APIs or real investment execution.

Implement the following independent state branches:
1. Transaction branch: posted → round-up accrued only when rule-state is Active;
   when Paused, transaction may post but no new round-up component is created.
2. Review branch: Pending pot → User Start Review → Ready for review.
3. Confirm branch: Ready for review → Confirm Simulation → Investment Simulation Partner
   → simulated invested value or clearly unavailable/recoverable state.
4. Leave branch: Ready for review → Leave Funds in Pending Pot → pending unchanged.
5. Cancel branch: Pending pot → Cancel Entry → Cancelled + cancellation receipt;
   history remains and post-cancel total follows OD-09.
6. Rule branch: Active → Pause/Amend or Paused → Resume/Amend;
   every rule change records effective time and receipt.

Reset Demo and State Switcher are temporary portfolio inspection controls,
not user-facing product requirements. Mark them with Open Decision OD-07.
Use desktop and mobile-width reference checks without inventing breakpoints.
```

## 7. Quyết định triển khai

Kế hoạch Lovable **không cần quay lại chỉ vẽ wireframe tĩnh**. Nó đã đủ tốt để tạo controlled interactive prototype cho portfolio, miễn là áp dụng các chỉnh sửa P0/P1 ở trên. Thứ tự phù hợp là tạo toàn bộ 14 screen ở low-to-mid fidelity, kiểm tra route và state transition, sau đó mới polish visual style.

Không nên yêu cầu Lovable tạo high-fidelity production-like UI ngay trong lượt đầu. Nếu làm vậy, các Open Decision có thể bị AI đóng băng thành visual/product rule trước khi được xác nhận.

### Readiness verdict

> **Approved with required edits.** Kế hoạch có thể triển khai sau khi bổ sung state branches, Cancelled post-state, responsive/mobile reference và annotation boundary cho Reset Demo/State Switcher.

## 8. Artefacts được dùng để review

- `/home/ubuntu/upload/Kếhoạch.txt`
- `/home/ubuntu/digital_wallet_wireframe_ui_handoff_v0.1_vi.md`
- `/home/ubuntu/digital_wallet_use_case_spec_v0.1_vi.md`
- `/home/ubuntu/digital_wallet_bpmn_workspace_v2_audit.md`
- `/home/ubuntu/personas_user_journey_map_en.md`

Các artefact trên là nguồn nội bộ của case study; không có claim bên ngoài cần xác minh trong review này.

---

**Review conclusion:** **Approved with required edits — proceed to controlled interactive prototype, not production FE.**

*Author: Manus AI*
