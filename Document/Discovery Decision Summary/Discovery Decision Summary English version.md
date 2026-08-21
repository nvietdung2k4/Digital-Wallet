# Discovery Decision Summary

## Digital Wallet with Transparent Round-Up Investing

**Status:** Discovery checkpoint before diagram design  
**Scope:** Vietnam-focused portfolio prototype — simulated data and balances only  
**Evidence convention:** **Fact** = supported by a reviewed source or evidence trail; **Design implication** = a design inference grounded in fact; **Hypothesis** = an assumption that requires user research to validate.

> **Purpose of this document.** This is a decision memo, not another research report. It compresses the Problem Statement/Market Research, Legal & Regulatory, Competitive Analysis, and Personas/User Journey Map into one checkpoint: what the team knows, what it is inferring, what remains unknown, and whether there is sufficient basis to proceed to prototype design.

## 1. Explicit Decision

> **Decision:** Proceed now to **Use Cases, User Flows, and BPMN** for the portfolio prototype. The prototype will simulate a transparent round-up investing experience rather than operate an e-wallet or invest real money. The team accepts that the current personas, pain points, and behavioural expectations have not yet been tested with real users; they will remain labelled as hypotheses rather than presented as verified facts.

This decision is appropriate because the legal boundaries, MVP scope, and differentiation opportunity are sufficiently clear to become design flows. It **does not** mean that the product has been user-validated, is permitted to operate commercially, or has achieved product–market fit.

| Outcome | Decision |
|---|---|
| Start diagramming | **Yes.** Begin with Use Cases, then create User Flows and BPMN/Process Flows for the MVP journeys. |
| Build or integrate real-money functionality | **No.** This is outside the portfolio-prototype scope. |
| Treat personas as conclusions about real users | **No.** They are proto-personas and require validation. |
| Continue broad market or legal research before drawing flows | **Not in this cycle.** Conduct additional research only if a flow introduces a new claim or constraint. |
| Validate if time permits | Validate understanding of the money-state ledger, perceived control from review/cap/pause controls, and trust when partner/risk information is displayed. |

## 2. Target Users and Priority Problem

### Target users

The prototype prioritises **early-career digital-payment users who have not yet developed an investment habit**, represented by the proto-persona **Minh**. A secondary persona, **Hương**, already maintains a budget and expects the ability to reconcile money movements. Both have the same core need: they do not merely want to see a number increase; they need to understand **where money is, what state it is in, whether it can be spent or withdrawn immediately, and who is responsible for the next step**.[3]

### Priority problem

> Users want to start with small amounts, but unclear money flows and risk prevent them from trusting an automated mechanism that moves money from spending into investment.

The original Problem Statement/Market Research identified two barriers: the perception that investment requires substantial starting capital, and confusion between **saving/accumulation** and **investment that carries risk**.[4] The legal and competitive research further establishes that for a payment–investment model, this confusion is not only a communication problem; it also concerns the separation of responsibilities, money states, and risk information.[1] [2]

## 3. Job to Be Done and Product Hypothesis

### Primary job to be done

> **When** I make daily purchases but struggle to set aside a large amount to start investing, **I want to** accumulate small amounts automatically under a rule I can control, **so that** I can establish a habit while knowing where my money is, whether it is still pending or already invested, and how to stop when my budget changes.

### Product hypothesis

> If an application makes each amount traceable from **transaction → round-up → pending pot → simulated invested value**, while allowing users to see the calculation, state, simulated partner, risk disclosure, and controls such as cap/pause/cancel, then first-time investors will understand and trust the round-up mechanism more than they would in an experience that shows only a combined balance or an investment return.

This is a **hypothesis**, not a fact. It must be tested through usability testing or interviews; desk research alone cannot validate it.

## 4. Facts, Design Implications, and Hypotheses

| Category | Agreed finding | Design or research consequence | Confidence level |
|---|---|---|---|
| Legal boundary | A commercial product combining wallet/payment and investment should not be represented as one party independently holding payment funds, taking investment funds, and managing assets. Payment and investment roles need to be separated.[1] | The prototype must distinguish a simulated wallet provider from a simulated investment partner; it must not imply that one app operates the entire financial stack itself. | **Fact → Design implication** |
| Money states | Wallet money, pending round-up money, and investment value have different characteristics, liquidity, and risk.[1] | There must be no single “total available cash” figure. Each state requires its own label, explanation, and available actions. | **Fact → Design implication** |
| Prototype boundary | The prototype does not receive, transfer, or invest real money; it does not perform real KYC, real bank linking, or personalised investment advice.[1] | All flows use mock data and must display a clear “simulation only” label. | **Fact / Scope decision** |
| Competitive context | Across the six researched apps, payment capability, investment capability, and the entity/legal role may sit in different layers or entities. A brand name must not be used to infer licence scope.[2] | Flows must explain **roles**, not merely show a logo or brand; partner information belongs at decision moments. | **Fact → Design implication** |
| Differentiation opportunity | Products may offer payment or investment features, but traceability and reconciliation across every money state are a credible positioning opportunity for the prototype.[2] | The money-state ledger is the core experience, not a secondary transaction-history screen. | **Design implication** |
| First-time-user behaviour | New users may be deterred by perceived high entry capital, unclear risk, and a loss of control in automated systems.[3] [4] | Set-up needs concrete examples, caps, pause controls, a review gate, and short contextual disclosure. | **Grounded hypothesis** |
| Need for reconciliation | Some users may evaluate trust through the ability to trace an amount to its source transaction, rule, and state-transition timestamp.[3] | The ledger needs drill-down, a timeline, and receipts for rule changes. | **Grounded hypothesis** |
| UX effectiveness | Showing states, partners, and risks at decision moments will improve understanding and trust without creating excessive friction. | Test comprehension and perceived control before claiming this is a UX advantage. | **Hypothesis requiring validation** |

## 5. MVP Scope Frozen for Diagramming

### In scope

The MVP is limited to the sequence **Payment → Round-up → Investment → Transparency**. It simulates a spending balance, creates a round-up from a simulated transaction, moves the round-up to a pending pot, requires the user to review before creating a simulated invested value, and supports viewing, reconciling, and changing the rule.[1] [3]

| MVP component | Rule to freeze before flow design |
|---|---|
| Transaction simulator | A simulated spending transaction has an amount, timestamp, and applied rule. |
| Round-up rule | The user selects a rounding method; the flow must preview it with a concrete example. |
| Cap and pause | The user can set a limit and pause future round-ups; state changes have a timestamp and receipt. |
| Money-state ledger | At minimum, the model includes `wallet balance`, `transaction posted`, `round-up accrued`, `pending pot`, `ready to invest`, `simulated invested value`, and `paused`. |
| Review gate | A pending pot must never be presented as already invested. Before simulated investment, the user views the simulated partner, risk, and simulated fees, then confirms or cancels. |
| Transparency layer | Each state explains liquidity/risk, and every entry can be traced to a source transaction and round-up formula. |
| Portfolio safeguards | “Simulation only” labels and short disclosures appear at points where users might otherwise infer real money or real investment activity. |

### Out of scope

The MVP flows exclude real deposits or withdrawals, bank linking, identity verification, real trading or order placement, custody, personalised advice, portfolio optimisation, margin, tax, guaranteed returns, and real QR payment.[1] [3]

## 6. Hypotheses to Protect During Design

The following hypotheses **must not be silently turned into fixed product rules**. In the portfolio, they should appear in a “Validation Plan” or test script.

| Priority | Hypothesis to validate | Validation method after a prototype exists | Initial success signal |
|---|---|---|---|
| P0 | Users correctly distinguish a pending pot from simulated invested value. | Usability test: ask users to describe the state of a specific amount. | Users do not describe invested value as money that can be spent or withdrawn immediately. |
| P0 | Users understand the round-up formula and trust that the system has not calculated it incorrectly. | Ask users to recalculate a transaction and find its ledger entry. | Users can trace the source transaction and explain the round-up amount. |
| P0 | The review gate and risk disclosure increase perceived control without causing excessive abandonment. | Observe completion, comprehension answers, and reasons for exit. | Users can explain risk and the simulated partner while deliberately completing the review. |
| P1 | Cap, pause, and cancel-pending controls are sufficiently important to influence willingness to enable round-ups. | Compare activation willingness with and without these controls. | Users find pause in under 15 seconds and predict its effect correctly. |
| P1 | A contextual partner card is more trustworthy than information placed only on a legal-information page. | Compare task comprehension with disclosure at the review screen versus only on a legal page. | Users can identify the simulated wallet provider and investment partner. |

## 7. Handoff to Use Cases, User Flows, and BPMN

The next step is to define **Use Cases first**, then create User Flows and BPMN. This order avoids converting an experience-level journey into a business-process diagram containing undefined actions.

| Order | Next artifact | Purpose | Available input |
|---|---|---|---|
| 1 | Use Case Catalogue | Freeze the actor, trigger, precondition, happy path, exceptions, and outcome of each MVP capability. | MVP scope, personas, ledger states, and controls in this summary. |
| 2 | User Flow | Show screens and user decisions within each journey. | Minh’s journey, design responses, and validation signals. |
| 3 | BPMN / Process Flow | Show events, state transitions, responsibility lanes, and exception logic. | Approved use cases and a prototype architecture with separate simulated payment and investment layers. |
| 4 | BRD / User Stories | Convert flows into business rules and requirements with acceptance criteria. | State, control, disclosure, and exception decisions in BPMN. |

### First use cases to diagram

1. **Configure round-up rule:** The user chooses a rounding method, sets a cap, and accepts a simulated rule.
2. **Generate a round-up from a simulated transaction:** A simulated transaction is posted, the round-up calculation is shown, and the ledger creates a `round-up accrued` entry.
3. **Review pending pot and simulate investment:** The user checks the pending pot, sees the simulated partner/risk/fees, then confirms or cancels.
4. **Trace an invested entry:** The user opens a simulated invested value and traces it backward to the pending pot, round-up, and source transaction.
5. **Pause or amend the rule:** The user pauses, changes the cap, or disables the rule; the system confirms the impact and prevents future round-ups after the effective time.

## 8. Discovery Completion Criteria and Limits of the Conclusion

Discovery is **sufficient to design a controlled portfolio prototype** because the team now has legal boundaries, a competitive framework, product scope, a money-state model, proto-personas, a journey, and documented validation assumptions. Discovery is **not sufficient** to conclude market demand, willingness to pay, real user behaviour, or the feasibility of a commercial product.

> **Portfolio statement:** “The prototype explores whether transparent money-state tracking and explicit controls can help a first-time investor understand a round-up investment journey. It does not claim to validate demand, operate real money, or provide regulated investment services.”

## References

[1]: ./digital_wallet_legal_regulatory_considerations.md "Legal & Regulatory Considerations"
[2]: ./competitive_analysis_6_apps.md "Competitive Analysis — Vietnam FinTech Applications"
[3]: ./personas_user_journey_map_en.md "Personas & User Journey Map"
[4]: ./upload/pasted_content_2.txt "Conversation summary of the original Problem Statement/Market Research"
