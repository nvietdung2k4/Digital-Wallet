# Digital Wallet Prototype — Visual Acceptance Review v0.1

## 1. Phạm vi đánh giá

Báo cáo này đánh giá bộ screenshot prototype được cung cấp, đối chiếu với `digital_wallet_use_case_spec_v0.1_vi.md`, `digital_wallet_wireframe_ui_handoff_v0.1_vi.md` và các nguyên tắc đã chốt của case study. Phạm vi đánh giá gồm ba lớp: chất lượng visual/layout, độ trung thành với money-state/rule-state và chất lượng controlled interactive prototype.

Đây là đánh giá portfolio prototype, không phải đánh giá production readiness, security, backend, accessibility certification hay khả năng xử lý tiền thật.

## 2. Kết luận tổng quát

Prototype đã đạt mức **usable controlled prototype** và thể hiện rõ ý tưởng khác biệt của sản phẩm: minh bạch dòng tiền thông qua ledger và tách money-state khỏi rule-state. Bộ màn hình có tính nhất quán tốt, trạng thái được trình bày có chủ đích, các disclosure và annotation giúp người xem hiểu đây là simulation-only.

Tuy nhiên, chưa nên gọi đây là bản visual acceptance cuối cùng. Có một số lỗi **traceability và money-state consistency** quan trọng hơn vấn đề thẩm mỹ. Đặc biệt, các nhãn Open Decision trên S-11 và S-12 không khớp với mã decision trong source-of-truth; S-12 hiển thị simulated invested value nhưng lại không có source entry đã confirm. Hai điểm này cần sửa trước khi dùng screenshot làm bằng chứng chính thức trong portfolio.

| Hạng mục | Đánh giá |
|---|---|
| Visual consistency | Tốt |
| Information hierarchy | Tốt ở cấp prototype, cần polish cho portfolio final |
| Money-state clarity | Tốt ở phần lớn màn hình; còn một mâu thuẫn ở S-03/S-09 và S-12 |
| Rule-state clarity | Tốt |
| Ledger traceability | Tốt ở S-09/S-10; chưa đạt ở S-12 source of value |
| Route coverage | Có vẻ đủ cho các màn hình chính; cần xác nhận S-05 và S-08 là flow-only route |
| Simulation boundary | Rất tốt và được lặp lại nhất quán |
| Language consistency | Chưa đồng nhất Việt–Anh |
| Portfolio readiness | Có thể trình diễn sau khi sửa P0/P1 |

## 3. Điểm mạnh đã xác nhận qua screenshot

### 3.1. Visual language nhất quán

Prototype dùng một visual language tiết chế, thiên về product/BA case study: nền sáng, typography rõ, card border mảnh, badge dạng capsule, eyebrow label monospace và CTA màu đậm. Cách trình bày này phù hợp với chủ đề minh bạch và auditability hơn một giao diện fintech nhiều gradient hoặc nhiều decorative chart.

Các màn hình S-00, S-01, S-02, S-03, S-04, S-06, S-07, S-09, S-10, S-11, S-12 và S-13 có cấu trúc header, title, subtitle, badge, content card, CTA và annotation tương đối nhất quán.

### 3.2. Simulation boundary được thể hiện tốt

Nhãn `SIMULATION ONLY`, disclaimer tiếng Việt–Anh, footer cảnh báo không xử lý tiền thật, không KYC, không bank linking và không investment execution xuất hiện xuyên suốt. S-02 cũng phân biệt rõ acknowledgement trong prototype với legal consent của dịch vụ thật. Đây là điểm mạnh quan trọng về risk communication.

### 3.3. Tách money-state và rule-state được thể hiện trực quan

Dashboard và Rule Control đều nhắc rõ rule-state là trục riêng, không nằm trong money-state. S-06 thể hiện `Paused`, version và effective time; S-07 vẫn cho phép post simulated transaction nhưng không accrue round-up; history ghi rõ pending entries và history không bị xóa. Đây là sự chuyển hóa tốt từ Use Case/BPMN sang UI.

### 3.4. Ledger traceability khá mạnh

S-09 có pending entries, công thức làm tròn, source transaction, rule version và cancel action. S-10 có các event `TRANSACTION_POSTED`, `ROUND_UP_ACCRUED`, `READY_FOR_REVIEW`, rule change và cancellation receipt. Việc hiển thị `PARTIAL TRACE` cũng phù hợp với nguyên tắc không tự suy đoán khi dữ liệu trace không đầy đủ.

### 3.5. Review gate được mô hình hóa đúng

S-11 hiển thị số tiền, công thức, disclosure, checkbox acknowledgement và disable `Confirm Simulation` trước khi đọc/xác nhận disclosure. `Leave Funds in Pending Pot` được tách khỏi `Confirm Simulation`, không bị biến thành một nhánh tự động gửi sang Investment Simulation Partner.

## 4. Các lỗi cần sửa trước khi bàn giao

### P0 — Cần sửa trước khi dùng prototype làm bằng chứng chính thức

#### P0-1. Sai mã Open Decision trên S-11

S-11 đang hiển thị `OPEN DECISION OD-06` cho nội dung “chưa chốt mức chi tiết của disclosure ở bước review”. Trong source-of-truth, OD-06 là quyết định về **notification khi pending pot có entry mới**, không phải mức độ chi tiết của review disclosure.

Không nên giữ nhãn OD-06 như hiện tại. Có hai cách hợp lệ:

1. Bổ sung một decision ID mới trong spec master cho review disclosure detail, sau đó đồng bộ UI Handoff và prototype; hoặc
2. Bỏ mã OD khỏi screenshot và ghi `Wireframe assumption — disclosure copy depth remains open` cho đến khi decision được lập chính thức.

Không được đổi nội dung của OD-06 để khớp screenshot vì sẽ làm hỏng traceability với Dashboard notification.

#### P0-2. Sai mã Open Decision trên S-12

S-12 đang hiển thị `OPEN DECISION OD-08` cho nội dung “chưa chốt cách biểu diễn biến động giá trị: chỉ số cuối, danh sách điểm hay biểu đồ”. Trong source-of-truth, OD-08 là quyết định về **fees/cost assumptions**, không phải visualization form.

Cần bỏ mã OD-08 khỏi nội dung này hoặc tạo một decision ID riêng trong spec master. Trong khi chưa có decision, có thể dùng nhãn:

> `Wireframe assumption — performance history is shown as a list; chart treatment remains open.`

#### P0-3. S-12 có simulated value nhưng không có source entry đã confirm

S-12 hiển thị `126.400đ`, có value history và delta, nhưng card `Nguồn của giá trị này` lại hiển thị `Chưa có entry nào được confirm.`. Điều này mâu thuẫn với quy tắc `Confirm Simulation` là hành động tạo simulated invested value và với mục tiêu cốt lõi là transparent ledger.

Cần chọn một trong hai hướng:

- Nếu value 126.400đ là giá trị đã có từ fixture, phải hiển thị ít nhất một hoặc nhiều source entries đã `Confirmed`, kèm source transaction/entry IDs và simulated value contribution; hoặc
- Nếu chưa có entry nào confirmed, current value phải là `0đ`, `Not available` hoặc trạng thái processing/unavailable tùy OD-04/OD-10.

Không nên để một số tiền cụ thể đứng cạnh empty state nói rằng chưa có nguồn nào được confirm.

### P1 — Nên sửa trước Mid-Fi hoặc trước khi chụp portfolio final

#### P1-1. Dashboard đang gộp pending pot và ready for review trong một tổng tiền dễ gây hiểu nhầm

S-03 hiển thị `Pending — not invested: 18.000đ`, trong đó có `5 entry ở pending pot` và `1 entry ở ready for review (3.000đ)`. S-09 lại hiển thị `Pending pot total: 15.000đ`.

Phép tính 15.000đ + 3.000đ = 18.000đ có thể đúng, nhưng label `Pending — not invested` chưa nói rõ đây là tổng umbrella của hai money-state khác nhau. Vì money-state ledger là điểm khác biệt cốt lõi, nên nên đổi thành một trong các cách sau:

- `Uninvested round-up total: 18.000đ`, tách rõ `Pending pot: 15.000đ` và `Ready for review: 3.000đ`; hoặc
- Giữ card Pending pot ở 15.000đ và tạo card/row riêng cho Ready for review 3.000đ.

Nút `Review Pending Pot` cũng nên chỉ rõ đang đưa user đến pending list hay review-ready entry.

#### P1-2. Timestamp đang trộn raw UTC ISO với định dạng local

S-03 có event `Rule paused — effective 2026-08-18T16:00:00.000Z`, trong khi S-06 hiển thị `23:00 18/08/2026`. Với người dùng Việt Nam, raw ISO UTC làm giảm khả năng đọc và đi ngược mục tiêu transparency.

Nên dùng một format hiển thị thống nhất, ví dụ `23:00, 18/08/2026 (GMT+7)`. Nếu cần giữ raw timestamp cho audit, đưa nó vào detail/annotation, không để raw ISO trong dashboard chính.

#### P1-3. Ngôn ngữ Việt–Anh chưa có chiến lược rõ

Một số màn hình dùng tiếng Việt cho title nhưng tiếng Anh cho CTA hoặc label: `Create Demo Profile`, `Review Pending Pot`, `Create Simulated Transaction`, `Xem simulated investment`, `Recent activity`, `Value history`, `Cancellation receipt`, `Rule controls` và `Ready for review`.

Việc giữ một số state key tiếng Anh là hợp lý cho portfolio kỹ thuật, nhưng UI-facing copy nên chọn một chiến lược rõ:

- Tiếng Việt là primary UI, tiếng Anh chỉ ở glossary/state key; hoặc
- English-first toàn bộ UI nếu portfolio nhắm tới hiring manager quốc tế.

Hiện trạng có thể hiểu được nhưng chưa đạt mức polished product UI.

#### P1-4. Global screen navigation đang giống debug menu hơn product navigation

Thanh trên cùng liệt kê gần như toàn bộ screen ID từ S-00 đến S-13. Cách này rất hữu ích cho review nội bộ, nhưng không giống navigation của một ứng dụng người dùng cuối. Nếu mục tiêu là portfolio prototype, nên giữ hai chế độ:

- `Demo navigation / Inspector` trong annotation/debug mode;
- user-facing flow với CTA và route chính trong presentation mode.

S-05 và S-08 không xuất hiện trong global navigation. Nếu đây là flow-only screens như preview/transaction receipt thì cần ghi rõ trong annotation hoặc route map để người review biết chúng tồn tại nhưng không phải tab độc lập.

#### P1-5. Cần test responsive bằng viewport thực tế

Các screenshot hiện thể hiện desktop layout tốt, nhưng chưa có bằng chứng về mobile-width behavior. Cần kiểm tra ít nhất Dashboard, S-02 Disclaimer, S-09 Pending Pot, S-10 Ledger và S-11 Review ở mobile-width reference. Không tự đặt breakpoint mới nếu chưa có quyết định; mục tiêu hiện tại là kiểm tra stacking, readable disclosure, CTA wrapping và ledger row overflow.

#### P1-6. Một số CTA chưa thống nhất hierarchy

CTA chính màu đậm được dùng khá ổn, nhưng một số màn hình có nhiều action ngang hàng như `Resume`, `Amend rule`, `Về Dashboard`; `Start Review`, `Xem Ledger`, `Về Dashboard`; hoặc `Confirm Simulation`, `Leave Funds in Pending Pot`, `Về Dashboard`.

Nên phân biệt rõ primary, secondary và tertiary action. Với S-11, `Confirm Simulation` là primary nhưng disabled trước acknowledgement; `Leave Funds in Pending Pot` là secondary; `Về Dashboard` nên là tertiary link. S-06 và S-09 cũng nên áp dụng cùng hierarchy.

### P2 — Polish sau khi logic đã được sửa

#### P2-1. Bổ sung trạng thái thành công sau các hành động chính

Screenshot hiện tập trung nhiều vào normal/paused/empty/open decision state. Để prototype thuyết phục hơn, nên có success state ngắn sau `Save Rule`, `Resume`, `Cancel Entry`, `Confirm Simulation` và `Create Transaction`, kèm receipt ID hoặc ledger event mới.

#### P2-2. Giảm độ dài annotation trong presentation mode

Annotation panel là điểm mạnh cho BA review nhưng làm giao diện trông như tài liệu kiểm thử. Nên ẩn hoặc thu gọn annotation trong presentation mode, chỉ bật khi người xem cần traceability.

#### P2-3. Xử lý screenshot capture sạch hơn

Các screenshot có overlay của công cụ chụp màn hình ở góc phải và một số ảnh bị cắt viewport. Đây không phải lỗi UI application, nhưng ảnh final cho portfolio cần loại bỏ overlay, giữ cùng viewport ratio và chụp đủ header/content/footer.

## 5. Visual acceptance checklist

| ID | Tiêu chí | Kết quả hiện tại |
|---|---|---|
| VA-01 | Header, badge và page frame nhất quán | Pass |
| VA-02 | Simulation-only boundary dễ nhận biết | Pass |
| VA-03 | Money-state và rule-state không bị gộp | Mostly pass |
| VA-04 | Pending pot và ready for review được tách rõ về số tiền | Needs clarification |
| VA-05 | Transaction → round-up → pending trace được | Pass ở S-09/S-10 |
| VA-06 | Confirm chỉ sau disclosure acknowledgement | Pass |
| VA-07 | Cancel khác Leave Pending và giữ history | Pass về UI intent |
| VA-08 | Cancel receipt và post-cancel total không mâu thuẫn | Needs OD-09 verification |
| VA-09 | Simulated value có source entry đã confirm | Fail ở S-12 |
| VA-10 | Open Decision IDs khớp source-of-truth | Fail ở S-11/S-12 |
| VA-11 | Timestamp dùng format nhất quán | Needs fix |
| VA-12 | Language strategy nhất quán | Needs fix |
| VA-13 | Mobile-width reference đọc được | Not evidenced |
| VA-14 | Debug navigation được phân biệt với user flow | Needs clarification |
| VA-15 | Screenshot final không có capture overlay | Needs recapture |

## 6. Quyết định bàn giao

**Status: Conditional Pass — prototype logic tốt, visual polish và traceability chưa đạt final acceptance.**

Có thể dùng prototype hiện tại để demo ý tưởng, giải thích money-state ledger và trình bày quy trình BA/Product Manager. Chưa nên dùng toàn bộ screenshot hiện tại làm portfolio final hoặc gọi là “validated UI” trước khi sửa ba điểm P0: Open Decision mapping trên S-11, Open Decision mapping trên S-12 và source trace của simulated invested value.

Sau khi sửa P0, nên xử lý P1 theo thứ tự: dashboard pending/ready labeling, timestamp format, language strategy, debug navigation và mobile-width check. P2 là nhóm polish có thể làm sau.

## 7. Đề xuất prompt sửa cho Lovable

```text
Apply a traceability and state-consistency fix to the Digital Wallet simulation-only portfolio prototype.

1. Do not use OD-06 for review disclosure detail. OD-06 is reserved for pending-entry notification. Remove the incorrect OD-06 label or mark the disclosure-depth note as an unassigned open decision.
2. Do not use OD-08 for performance-history visualization. OD-08 is reserved for fees/cost assumptions. Remove the incorrect OD-08 label or mark the visualization note as an unassigned open decision.
3. On the simulated investment value screen, never show a non-zero value together with “no confirmed source entry”. Either show confirmed source entries with IDs and trace links, or show zero/unavailable/processing when no entry has been confirmed.
4. On Dashboard, separate Pending pot subtotal from Ready for review subtotal, or rename the combined value as Uninvested round-up total.
5. Render timestamps consistently in local display format; keep raw ISO timestamp only in detail/annotation.
6. Keep the top screen-ID navigation as an Inspector/Demo mode, not as the primary user-facing product navigation.
7. Test mobile-width stacking for Dashboard, Disclaimer, Pending Pot, Ledger and Review without inventing unapproved breakpoints.
8. Preserve simulation-only boundaries, money-state/rule-state separation, and cancellation history.
```

## 8. Source evidence

- Bộ screenshot prototype do người dùng cung cấp trong phiên review.
- `/home/ubuntu/digital_wallet_use_case_spec_v0.1_vi.md`.
- `/home/ubuntu/digital_wallet_wireframe_ui_handoff_v0.1_vi.md`.
- `/home/ubuntu/lovable_plan_review.md`.
