# Personas & User Journey Map

## Digital Wallet with Transparent Round-Up Investing

**Document type:** Product-design brief for a portfolio prototype.  
**Status:** Proto-personas and hypothesis-led journeys; to be validated through user research before any real product development.

> **Design principle:** The product must not use one total balance to obscure the difference between spending, pending round-ups, and invested value. At any time, a user should be able to answer: *What state is this money in? Is it immediately available to spend or withdraw? Who is responsible for the next step?*

## 1. Scope and design inputs

This document does not describe an operating e-wallet that handles real money. It defines an experience for a **portfolio prototype** using simulated transactions, balances, KYC, and investment performance. Its purpose is to examine how a product could help users build an investing habit from spare change while preserving clarity, user control, and an understanding of risk.

Two inputs define the design. First, the payment/wallet layer and the investment layer must be presented separately. Second, the product’s differentiated value is a **transparent money-state ledger** that can trace a transaction through to invested value. These inputs are translated into hypotheses about behavior, pain points, and decision moments; they are not interview findings or quantitative user data.

| Confirmed design input | UX implication |
|---|---|
| Legal & Regulatory Considerations | Simulate all money and investments; distinguish the wallet provider from the investment partner; show separate states, risks, liquidity characteristics, and responsible parties. |
| Competitive Analysis | Do not compete merely by “offering investments.” Focus on the ability to view and verify the money flow: transaction → round-up → pending pot → simulated invested value. |
| Prototype boundary | No real deposits, withdrawals, KYC, bank linking, personalized investment advice, order routing, or guaranteed returns. |

## 2. Money-state ledger: the center of the journey

The ledger is not simply a transaction history. It is an interface model that gives every amount of money a state, an available action, and a distinct risk meaning. It directly addresses the confusion between “setting money aside” and “investing money.”

| State | Meaning for the user | What the user can do | Required presentation |
|---|---|---|---|
| **Wallet balance** | Simulated money available for spending. | View simulated balance and spending transactions. | Label as “Wallet — simulated spending balance”; do not combine with the pot or investments. |
| **Transaction posted** | A simulated spending transaction has been recorded. | Open the source transaction details. | Show transaction amount, timestamp, and the applicable round-up rule. |
| **Round-up accrued** | The difference calculated from a transaction has been recorded. | See the calculation; switch off future round-ups. | Use a clear example: `VND 47,000 → rounded to VND 50,000 → VND 3,000 round-up`. |
| **Pending pot** | Round-ups waiting under the simulation mechanism; **not invested yet**. | Review, cancel, or adjust pending round-ups in the prototype. | Label as “Pending — not invested”; show state and last-update time. |
| **Ready to invest** | Simulated funds are ready for the user to review before proceeding. | Review the simulated partner, risks, simulated fees, and confirm. | Provide a short disclosure that invested value may rise or fall. |
| **Simulated invested value** | The simulated value of an investment after it has been “invested.” | View changes, history, risks, and the source of each amount. | Label as “Simulated investment”; do not present it as cash or a guaranteed return. |
| **Paused** | The user has stopped future round-ups. | Turn the rule back on or change it. | Confirm that history remains visible but no new round-ups will accrue. |

## 3. Persona 01 — Minh: the first-time investor who fears losing control

> **“I want to start with a small amount, but I do not want money to be taken automatically and then not know where it is.”**

**Minh, 26**, is an early-career professional who uses digital payments every day but has not developed an investing habit. Minh is motivated to start with small amounts because investing feels as though it requires too much capital. However, uncertainty about risk, when money moves, and whether the feature can be stopped makes Minh postpone action. Minh is the **primary persona** because round-ups directly address the barrier of “getting started,” while a transparent ledger addresses the barrier of “not trusting automation.”

| Aspect | Design assumption |
|---|---|
| **Functional goal** | Build a small and regular investing habit without having to make an investment decision after every transaction. |
| **Emotional goal** | Feel informed and in control, rather than feeling that the app is investing on the user’s behalf without clarity. |
| **Current behavior** | Pays digitally frequently; leaves idle money in an account; consumes financial content but rarely acts on it. |
| **Primary barriers** | Fear of losing money; belief that a small amount is meaningless; confusion between investing and saving; concern that the feature cannot be stopped during an unexpected-spending month. |
| **Definition of success** | After one month, can accurately explain how much was rounded up, how much is pending, how much was simulated as invested, and why the invested value changed. |
| **Device and context** | Mobile-first, with short attention windows between transactions; needs clear content in 5–15 seconds, with a deeper explanation available on demand. |

### Minh’s jobs to be done

| When... | I want to... | So that... |
|---|---|---|
| I pay for things daily but find it hard to save consistently, | automatically set aside a very small amount through a rule I choose, | I can begin without giving up a large amount of money immediately. |
| The app says a round-up has occurred, | see the formula and the source transaction, | I trust that the amount was not calculated incorrectly or created without explanation. |
| Money is about to be “invested,” | review its state, the simulated partner, and the risks first, | I do not mistake it for cash or a risk-free savings balance. |
| I have an unusually expensive month, | pause the feature or set a limit immediately, | I retain control over my budget. |

### Minh’s priority pain points

| Priority | Pain point | Risk if unresolved | Required design response |
|---|---|---|---|
| **P0** | Does not know whether money is in the wallet, pending, or invested. | Loss of trust; treats every displayed amount as immediately withdrawable. | A ledger with at least three distinct states, state labels, and a timeline for each round-up. |
| **P0** | Does not know who performs the investment step or whether money can lose value. | Incorrect expectations about capital protection or returns. | Simulated partner card, short disclosure, simulation labels, and risk information before confirmation. |
| **P1** | Is not sure the automated rule can be stopped. | Will not activate the feature or will abandon it. | Toggle, cap, pause, cancel-pending action, and a clear statement of the effect on future round-ups. |
| **P1** | Small amounts do not feel like progress. | Low motivation to continue using the feature. | Show habit progress and total round-ups without promising investment returns. |

## 4. Persona 02 — Huong: the budget manager who needs evidence, not reassurance

> **“I do not object to automation; I object to being unable to reconcile a number when it changes.”**

**Huong, 32**, already has a budgeting habit and uses digital payments. Huong does not need to be persuaded that setting money aside is useful. She needs to know where money goes, when rules can be changed, and whether invested value is being presented as cash that can be used immediately. Huong is a **secondary but essential persona** because her needs force the product to be honest, traceable, and useful even for users with a stronger level of financial awareness.

| Aspect | Design assumption |
|---|---|
| **Functional goal** | Maintain a round-up rule without distorting the monthly budget or obscuring available money. |
| **Emotional goal** | Be able to verify and explain the figures independently instead of relying on an aggregated dashboard. |
| **Current behavior** | Tracks spending, compares information before agreeing, and pauses or adjusts services when fees or terms are unclear. |
| **Primary barriers** | Vague total balances; partner information hidden in hard-to-find locations; descriptions of returns without risk context; unclear ability to cancel pending money. |
| **Definition of success** | Can reconcile a specific amount from the original transaction to the pot or to simulated invested value in no more than three actions. |
| **Device and context** | Uses mobile for fast checks but is willing to open detail screens before activating a feature or when a discrepancy appears. |

### Huong’s jobs to be done

| When... | I want to... | So that... |
|---|---|---|
| I am considering enabling round-ups, | see transaction examples, limits, and how pausing works, | I know the exact impact on my budget. |
| A number in the pot changes, | trace it to its source transaction, rule, and update time, | I can reconcile it myself instead of contacting support. |
| Pending money is about to become a simulated investment, | know that it is not cash, identify the simulated partner, and review risk, | I explicitly approve what I understand. |
| I want to stop, | pause immediately and receive confirmation that the new rule is active, | no unexpected round-ups occur afterward. |

### Huong’s priority pain points

| Priority | Pain point | Risk if unresolved | Required design response |
|---|---|---|---|
| **P0** | Cannot trace the source of an amount in the pot. | The ledger is not trustworthy; support demand increases. | Drill down from each pot entry to the source transaction and rule. |
| **P0** | Does not know how pending, simulated investment, and cash differ. | Makes budget decisions on the wrong figures. | Use distinct language, labels, and visual states; never show a “total available cash” amount. |
| **P1** | Does not know when a rule change takes effect. | Feels charged after switching the feature off. | Timestamp and receipt for toggle, cap, pause, and cancel actions. |
| **P1** | Partner and risk information is hidden in legal terms. | Does not trust the experience and will not activate it. | Show disclosures during setup, review, and details—not only on a legal screen. |

## 5. Exclusion persona: protecting MVP scope

This prototype is **not** designed for users seeking trading signals, frequent trading, margin, portfolio optimization, personalized advice, or guaranteed returns. Bringing those needs into the MVP would blur the core objective of helping users begin a small-amount habit clearly, while increasing the risk of confusing a supporting interface with a regulated investment service.

## 6. Shared pain points and design responses

| Shared pain point | Personas most affected | Product decision | Prototype acceptance signal |
|---|---|---|---|
| “I do not know where this money is.” | Minh, Huong | A state-based ledger with transaction origins. | A test participant can correctly explain the state of any amount. |
| “I do not know whether this is still cash.” | Minh, Huong | Separate wallet, pending, and invested values; label liquidity and simulation. | No participant calls simulated invested value “spendable balance.” |
| “I do not know what I agreed to.” | Minh | Rule preview, consent receipt, toggle, cap, and pause. | A participant can change a rule and predict the effect correctly. |
| “I do not know who is responsible.” | Minh, Huong | Partner card and role labels at decision moments. | A participant can state the distinct roles of the simulated wallet provider and investment partner. |
| “I am worried I cannot control this month’s spending.” | Minh, Huong | Cap, pause, cancel-pending, and balance-impact preview. | A participant can find and complete pause in under 15 seconds. |

## 7. User Journey Map — Minh’s core journey

This journey prioritizes the end-to-end path from understanding the mechanism, consenting to activation, making a simulated purchase, checking the round-up, reviewing pending money, and tracking simulated invested value. It does not represent opening a real account, moving real money, or placing a real investment order.

| Stage | User goal and action | Thoughts and emotions | Money-state ledger | Required information and controls | Pain point or risk | Design opportunity and test measure |
|---|---|---|---|---|---|---|
| **1. Discover** | View an explanation of “how round-ups work” and a transaction example. | Curious but skeptical: “Will VND 3,000 really go anywhere?” | No state yet. | Example: `VND 47,000 → VND 3,000`; distinguish **round-up ≠ return**; show a prototype/simulation badge. | Vague promises make the user believe this is savings with a guaranteed gain. | Explain on one screen; test whether the user can name the three money states before continuing. |
| **2. Set up and consent** | Select rounding rule and weekly/monthly cap; view simulated wallet provider and investment partner; enable toggle. | Cautious: “Could this take too much? Can I stop it?” | No money accrued; rule is **active**. | Amount preview; cap; pause; timestamped consent receipt; “How it works” link. | The user agrees without understanding the impact or believes a real wallet/investment account has been opened. | Put consent immediately before activation; test whether the user predicts an example spending outcome correctly. |
| **3. Simulated purchase** | Complete a sample VND 47,000 spending transaction. | Neutral; wants confidence that the transaction and spare change are recorded correctly. | `Wallet balance → Transaction posted`. | Transaction receipt; statement that this is sample data. | Spending and investing are shown in the same total. | Keep spending feed separate from investment feed; test whether the user identifies the correct amount spent. |
| **4. Round-up accrues** | Open notification or receipt to see that VND 3,000 was rounded up. | Wants to verify: “Is it really VND 3,000?” | `Transaction posted → Round-up accrued`. | Calculation, applied rule, timestamp, and link to source transaction. | Cannot see the origin; assumes the round-up was invested immediately. | One-tap drill-down; test whether the user can recalculate the round-up without help. |
| **5. Pending pot** | Check the accumulated round-ups; consider continuing or cancelling a pending amount. | Growing interest but concern: “Where is this money now?” | `Round-up accrued → Pending pot`. | **Pending — not invested** label; source-item list; cancel/adjust action in prototype; update timestamp. | Pending money is interpreted as available cash or invested value. | Separate state card; test whether the user identifies the correct state and available action. |
| **6. Pre-investment review** | View pending amount, simulated investment partner, simulated fees/risks, and confirm to continue. | Constructive hesitation: “I need to understand this before I tap.” | `Pending pot → Ready to invest`. | Short risk disclosure; no-guaranteed-return statement; partner role; “Back” and “Confirm simulation.” | A dark pattern or default investment flow makes the user miss the state change. | Require explicit confirmation; test whether the user recognizes that value may decrease. |
| **7. Simulated investment and monitoring** | View simulated invested value, change over time, and detailed ledger. | Wants visible progress but does not want to be misled by an upward chart. | `Ready to invest → Simulated invested value`. | **Simulated investment** label; values may rise or fall; source entries; never shown as available cash. | Treats gain/loss as an app error or a guaranteed return. | Explain changes with neutral language; test whether the user distinguishes value from cash. |
| **8. Pause and reconcile** | Pause round-ups when spending needs increase; review the pause receipt and history. | Needs reassurance: “No new amount will accrue from now.” | `Active rule → Paused`; history remains intact. | Dashboard-level pause; effective time; cap usage; fully traceable history. | Pause is hard to find or its effective time is unclear. | Provide a visible control and receipt; test whether the user completes pause in under 15 seconds. |

## 8. Critical variation — Huong’s journey when an amount seems unexpected

Huong does not need an entirely different journey. The product must withstand a trust-checking situation: she sees a **pending pot** that is higher than expected and needs to reconcile it before allowing the money to proceed to a simulated investment.

| Step | Huong’s question | Required system response | What the product must not do |
|---|---|---|---|
| Open dashboard | “What is included in this number?” | Show subtotals for pending and invested value, rather than only a total. | Do not force the user through a chatbot or FAQ first. |
| Drill down into pending pot | “Where did this VND 18,000 come from?” | Show the six source round-ups, original transactions, applied rule, and timestamps. | Do not show only one “round-up aggregate” line. |
| Review rule | “Did anything change?” | Show rule, cap, current state, change history, and effective time. | Do not leave the effective time of a new rule ambiguous. |
| Decide | “I want to pause.” | Pause future round-ups, show a receipt, and provide a way to re-enable. | Do not remove history or describe pausing as withdrawing an investment. |
| Check invested value | “Is this cash?” | Show the distinction between pending and invested, a risk label, and simulation note. | Do not use a “Withdraw” CTA in the prototype unless it is a separately defined, clearly simulated flow. |

## 9. MVP requirements derived from the personas and journey

| Group | MVP requirement | Why it is needed | Priority |
|---|---|---|---|
| **Ledger** | Each round-up must link to its source transaction, rule, timestamp, and current state. | This is the differentiating mechanism and addresses P0 for both personas. | **P0** |
| **State separation** | Dashboard must display Wallet, Pending Pot, and Simulated Invested Value separately. | Prevents users from confusing cash, pending amounts, and investments. | **P0** |
| **Rule controls** | On/off, round-up rule, cap, pause, and effective-action receipt. | Preserves a sense of control before and during automation. | **P0** |
| **Review gate** | Review before pending money changes to simulated invested value, including risks and simulated partner. | Prevents investing from appearing to be an invisible consequence of payment. | **P0** |
| **Partner clarity** | A card showing simulated wallet provider and investment partner, their roles, and simulation status. | Helps users understand responsibilities and the boundary between two service layers. | **P0** |
| **Education** | “How it works,” arithmetic examples, and microcopy about risk and liquidity. | Reduces misunderstanding without making the experience unnecessarily long. | **P1** |
| **Insights** | Total round-ups over time and progress toward a user-defined goal. | Sustains motivation without promising returns. | **P1** |
| **Support path** | FAQ/prototype disclosure and simulated complaint or support entry point. | Helps cautious users find information without hiding it in legal terms. | **P2** |

## 10. Minimum dashboard information hierarchy

The MVP dashboard should follow this reading order so that Minh and Huong do not fall into a “total-balance trap.”

1. **Wallet — simulated spending balance:** represents sample spending only.
2. **Round-up pending pot:** amount waiting; labeled “not invested.”
3. **Simulated invested value:** simulated investment value; shows that it may rise or fall and is not immediately withdrawable cash.
4. **Ledger activity:** the three most recent updates, each opening to its source transaction or rule.
5. **Controls:** round-up active/paused state, remaining cap, and “review pending pot.”

> Required microcopy on investment-related screens: **“This is a portfolio prototype. Balances and performance are simulated only; the app does not store, transfer, or invest real money.”**

## 11. Hypotheses to validate through user research

| Hypothesis | Suggested validation method | Success signal |
|---|---|---|
| New users understand three money states when shown through a ledger. | Usability test with a task to classify five sample amounts. | Most participants correctly classify wallet, pending, and invested amounts without prompting. |
| A review gate increases the sense of control without excessive drop-off. | Compare prototypes with and without the review gate in a task-based test. | Users can state what they are confirming while still completing the task. |
| A cap and pause control are prerequisites for new users to enable round-ups. | Scenario interviews involving unexpected spending. | Participants spontaneously identify cap/pause as reasons they would feel comfortable activating the feature. |
| Partner labels help users understand the two service layers. | Recall test after onboarding. | Users correctly name the different roles of the simulated wallet provider and investment partner. |
| Transaction-level drill-down reduces distrust of the pending pot. | Task: trace the origin of an unexpected pending amount. | Users complete the task in fewer than three actions and report higher confidence afterward. |

## 12. Handoff to User Flow / BPMN

The next User Flow/BPMN document must model, at minimum: enabling/disabling round-ups, generating a sample transaction, calculating the round-up, adding to the pending pot, reviewing/confirming simulation, updating simulated invested value, pausing the rule, and drilling into the ledger. Every transition must identify the actor, before/after state, and user-facing message. No transition may be described as moving or investing real money.

## 13. Design conclusion

Neither persona asks for “more investment features.” They ask for a product that is **easier to verify**. Therefore, the MVP’s differentiation is not only automatic transaction rounding. It is the user’s ability to see and control the entire path of every small amount of money—before, during, and after it is simulated as invested.
