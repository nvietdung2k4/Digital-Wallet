# Legal & Regulatory Considerations

> **Purpose and scope.** This section identifies legal and regulatory constraints relevant to the product design of the **Digital Wallet with Transparent Round-Up Investing** case study in Vietnam. It is a product/BA analysis, not legal advice, does not confirm the current licensing status of any company, and does not represent a plan to operate a real-money financial service. Any commercial implementation would require formal review by qualified Vietnamese legal counsel, compliance specialists, licensed financial partners, and the relevant authorities.

## 1. Design Conclusion

The proposed product sits at the intersection of **payment services** and **investment services**. Therefore, the commercial product should not be designed as if a single new fintech entity could independently hold customer wallet funds, collect round-up money, select investments, execute investment transactions, and manage customer assets without the appropriate regulatory permissions.

For this portfolio case study, the safest and most realistic approach is to **simulate the complete customer and money-flow experience without handling real money**. The prototype will not perform real KYC, open a real wallet, execute real payment transactions, place real investment orders, or custody customer assets.

If developed commercially, the product should clearly separate at least two regulated domains:

```text
Customer Experience / Digital Wallet
                │
        ┌───────┴────────┐
        │                │
        ▼                ▼
 Payment Layer      Investment Layer
        │                │
        ▼                ▼
Licensed Payment    Licensed Investment
Infrastructure       Partner
        │                │
        ▼                ▼
Wallet / Payment    Investment Product
Services
```

The key product principle is **role clarity**: users should be able to understand which legal entity provides each service, who is responsible for each step, what state their money is in, and what risks apply.

This becomes part of the product's definition of **transparency-by-design**, rather than merely a visual design preference.

| Area | Portfolio Prototype | Commercial Implication |
|---|---|---|
| Wallet balance and payments | Simulated data only; no real deposits, withdrawals, or transfers | Must operate through appropriately licensed payment infrastructure |
| Round-up | Simulated allocation that can be enabled, paused, and explained | Requires a reviewed money-flow, consent, contractual, and operational structure |
| Investment pot | Simulated value, visually separated from wallet balance | Requires a defined investment product, regulated partner, contractual structure, order/execution flow, and asset-handling model |
| Investment performance | Simulated data clearly labelled as simulation | Must not be presented as guaranteed returns; actual risk, fees, liquidity, and product terms must be disclosed |

## 2. Payment and E-Wallet Regulatory Scope

Vietnam's legal framework for non-cash payments is principally established by **Decree 52/2024/ND-CP**, which took effect on **1 July 2024**. The decree regulates non-cash payment activities and defines e-wallet services within the payment-intermediary framework.

**Circular 40/2024/TT-NHNN**, issued on **17 July 2024**, further regulates the provision of payment intermediary services and applies to payment intermediary service providers, banks, foreign bank branches, and relevant organizations and individuals.

The regulatory framework has direct implications for the product design. In particular, the wallet layer should not be treated as a simple software feature that can independently hold and move customer money without the appropriate licensed structure.

The product therefore assumes:

> **The wallet/payment layer operates through an appropriately licensed payment intermediary, bank, or other institution authorized to provide the relevant payment service.**

The current framework also imposes requirements relating to customer identification, account/wallet linkage, transaction authentication, risk management, and transaction limits. These requirements should be represented as product constraints rather than treated merely as back-office compliance matters.

### Product implications

The prototype should therefore model:

```text
Registration
     ↓
Identity / KYC Flow
     ↓
Wallet Eligibility
     ↓
Payment Authentication
     ↓
Transaction
     ↓
Transaction Record
```

The prototype may simulate these steps, but must clearly label simulated data and must not imply that the case study has implemented a production KYC or payment infrastructure.

## 3. Investment Regulatory Scope

The investment component is subject to a different regulatory domain.

**Law on Securities No. 54/2019/QH14** provides the core securities framework in Vietnam and has been effective since 1 January 2021. It regulates securities activities and the securities market.

The framework has subsequently been amended, including by **Law No. 56/2024/QH15**, effective from 1 January 2025, and further detailed through amendments including **Decree 245/2025/ND-CP**, effective from 11 September 2025.

This is important because an investment feature cannot simply be treated as another internal wallet function.

Depending on the actual product, asset class, contracts, money flow, marketing statements, and operational structure, activities involving brokerage, investment advice, fund management, portfolio management, distribution, or execution may fall within regulated securities activities.

The case study therefore adopts the following design assumption:

> **Investment execution and other regulated investment activities are performed by an appropriately licensed investment partner rather than by the wallet application itself.**

The application acts primarily as the **customer-facing experience and orchestration layer**, within the scope permitted by the eventual legal and contractual structure.

## 4. Historical Regulatory Warning and Product Learning

The State Securities Commission (SSC/UBCKNN) issued a public warning in October 2022 concerning the provision of securities-related services online without appropriate authorization.

The warning is useful for this project because it demonstrates a real regulatory concern around digital platforms presenting investment-like products or activities without fitting within the applicable securities framework.

However, this document intentionally treats the 2022 warning as:

> **Historical evidence of regulatory risk associated with certain types of activities — not evidence of the current licensing status of any specific fintech platform.**

This distinction is important.

The project must not take a historical regulatory warning and infer that a particular competitor is currently operating unlawfully. Current licensing status must be verified separately from official sources during the Competitive Analysis phase.

The product lesson is broader:

> **The user should never have to guess who is providing the investment product, where the money is going, or whether the activity is an investment rather than a bank deposit.**

## 5. Transparency-by-Design Requirements

The project's primary differentiator is not simply "automated investing". Automated investing already exists in multiple markets.

The differentiator is:

> **Automated investing with explicit, traceable, and understandable information about risk, product, provider, and money status.**

This should become a set of product requirements.

### TR-001 — Investment Product Identification

The system SHALL display the exact investment product before the user confirms an investment action.

### TR-002 — Regulated Provider Identification

The system SHALL identify the relevant investment provider or regulated financial entity associated with the investment product.

### TR-003 — Risk Disclosure

The system SHALL communicate that investment returns are not guaranteed and that the investment may gain or lose value.

### TR-004 — Money-Flow Transparency

The system SHALL explain, at an appropriate level of detail, what happens to the round-up amount after it is generated.

### TR-005 — Transaction Traceability

Each round-up amount SHALL be traceable through its lifecycle:

```text
Payment
   ↓
Round-up Calculated
   ↓
Round-up Accumulated
   ↓
Ready for Investment
   ↓
Investment Instruction
   ↓
Investment Executed
   ↓
Investment Value / Status
```

### TR-006 — User Control

The user SHALL be able to enable, pause, and resume the automated round-up feature.

### TR-007 — Clear Money States

The product SHALL distinguish between:

1. **Wallet Balance**
2. **Round-up Pending / Accumulated**
3. **Investment Value**

These values must not be presented as one undifferentiated "total balance".

## 6. Round-Up Money Flow

The core mechanic is intentionally simple from the user's perspective:

```text
Purchase: ₫35,000
       ↓
Round-up: ₫5,000
       ↓
Round-up Accumulated
       ↓
Threshold Reached
       ↓
Investment Instruction
       ↓
Licensed Investment Partner
       ↓
Investment Product
```

However, the prototype should not assume that the wallet itself simply "takes" the extra ₫5,000 and holds it indefinitely.

The round-up amount should be modelled as a distinct **allocation/state** whose eventual handling depends on the commercial structure.

This distinction becomes important when handling:

- refunds;
- failed investment instructions;
- cancelled transactions;
- paused round-up;
- insufficient funds;
- settlement delays;
- investment execution failures;
- withdrawal requests.

### Example

If a user makes a ₫35,000 purchase and the round-up amount is ₫5,000:

```text
Merchant Payment
       │
       ├── ₫35,000 → Payment Transaction
       │
       └── ₫5,000 → Round-up Allocation
                         │
                         ▼
                   Pending / Accumulated
                         │
                         ▼
                  Investment Flow
```

The prototype must therefore avoid implying that the ₫5,000 is already invested at the moment the payment occurs.

## 7. Portfolio Prototype Scope and Exclusions

To avoid misleading users about a simulated financial product, this portfolio prototype will explicitly exclude:

- Real deposits or withdrawals
- Real bank-account linking
- Real payment processing
- Real KYC or identity-document storage
- Real AML screening
- Real investment-order execution
- Real securities or fund transactions
- Real asset custody
- Personalized investment advice
- Guaranteed-return claims
- Real tax calculation or reporting

All wallet balances, round-up amounts, investment values, fees, and performance figures will be **simulated data**.

Investment-related screens should display a concise disclaimer such as:

> **Portfolio prototype — simulated balances and performance only. No real money is stored, transferred, or invested.**

This distinction is part of the product's credibility, not merely a disclaimer added at the end.

## 8. Data Protection and Privacy

The wallet is expected to process potentially sensitive information such as:

- identity information;
- payment information;
- transaction history;
- financial information;
- investment information.

Vietnam's **Decree 13/2023/ND-CP on Personal Data Protection** took effect on 1 July 2023 and establishes requirements relating to personal-data processing and protection.

For this portfolio project, the implication is not that a full production privacy architecture must be built immediately. Instead, data protection should be treated as a recognized non-functional and compliance constraint.

The later system design should therefore consider:

- data minimization;
- access control;
- encryption;
- audit logging;
- consent/notice;
- separation of personal and financial data;
- appropriate retention and deletion rules.

The prototype should use synthetic user data rather than real identity or financial information.

## 9. Regulatory Constraints for Product Design

| ID | Constraint |
|---|---|
| REG-001 | Wallet/payment functionality must operate through appropriately licensed payment infrastructure. |
| REG-002 | Customer onboarding must support applicable identity/KYC requirements. |
| REG-003 | Payment flows must support applicable authentication, limits, and risk controls. |
| REG-004 | Regulated investment activities must be performed through an appropriately authorized investment partner. |
| REG-005 | Investment products must not be presented as guaranteed bank deposits. |
| REG-006 | The relevant investment product and responsible financial entity must be identifiable to the user. |
| REG-007 | Wallet balance, pending round-up, and investment value must be represented as distinct states. |
| REG-008 | Every round-up amount must be traceable through its lifecycle. |
| REG-009 | Investment-related risk and product information must be presented before relevant confirmation actions. |
| REG-010 | Personal and financial data must be handled consistently with applicable Vietnamese data-protection requirements. |
| REG-011 | Refund, reversal, failed-investment, and cancellation scenarios must be defined before implementation. |
| REG-012 | The prototype must clearly distinguish simulated functionality from real regulated financial infrastructure. |

## 10. Fact, Inference, and Assumption

### Verified regulatory facts

- Decree 52/2024/ND-CP governs non-cash payment activities and took effect on 1 July 2024.
- Circular 40/2024/TT-NHNN regulates the provision of payment intermediary services and took effect on 17 July 2024.
- Vietnam's securities framework is based on Law 54/2019/QH14 and has subsequently been amended, including by Law 56/2024/QH15 and relevant implementing regulations.
- Vietnam has a dedicated personal-data protection framework under Decree 13/2023/ND-CP.
- The SSC issued a historical warning in 2022 concerning unauthorized online securities-related activities.

### Product inference

> A partner-based architecture is a more realistic and defensible design for this portfolio than assuming the startup independently provides both payment and regulated investment services.

This is a **design inference**, not a statement that Vietnamese law mandates one universal technical architecture.

### Project assumptions

For this case study, we assume:

```text
Our Digital Wallet
        +
Licensed Payment Partner
        +
Licensed Investment Partner
```

The prototype therefore focuses on the customer experience, business rules, orchestration, transparency, and system requirements rather than attempting to reproduce the complete regulated financial infrastructure.

### Open questions for later discovery

Before moving into detailed system design, the project still needs to determine:

1. What investment product should receive the round-up funds?
2. What minimum accumulated amount should trigger an investment?
3. Should investments run immediately, daily, or on another schedule?
4. Which entity executes the investment?
5. Which entity manages the investment product?
6. How is the user's legal relationship with the investment provider structured?
7. What happens to round-up money when a payment is refunded?
8. What happens when an investment instruction fails?
9. When can a user withdraw investment value?
10. What level of risk assessment or suitability process is appropriate for the selected product?

These questions should **not be invented prematurely**. They will be addressed during Product Discovery, Competitive Analysis, User Research, and later Requirements Analysis.

## 11. Implications for the Next Phase

The regulatory baseline leads directly into **Step 2 — Competitive Analysis**.

The competitive analysis should not ask only:

> "What features does this competitor have?"

It should also ask:

- Who is the legal/service provider?
- What regulated service is actually being offered?
- What licenses or registrations does the provider publicly identify?
- Who handles the investment function?
- How are customer funds/assets described?
- Who does the customer contract with?
- What risks and fees are disclosed?
- How transparent is the money flow?
- Where does the product separate payment money from investment value?

Current licensing status must be verified from authoritative sources at the time of analysis. Historical media reports or old regulatory warnings should not be used as proof of a company's current legal status.

---

### References

1. Government of Vietnam — **Decree 52/2024/ND-CP on non-cash payment**, issued 15 May 2024, effective 1 July 2024.
2. State Bank of Vietnam — **Circular 40/2024/TT-NHNN on payment intermediary services**, issued and effective 17 July 2024.
3. Government of Vietnam — **Law 54/2019/QH14 on Securities**.
4. National Assembly — **Law 56/2024/QH15 amending the Securities Law and related laws**, effective 1 January 2025.
5. Government of Vietnam — **Decree 245/2025/ND-CP amending Decree 155/2020/ND-CP**, effective 11 September 2025.
6. Government of Vietnam — **Decree 13/2023/ND-CP on Personal Data Protection**, effective 1 July 2023.