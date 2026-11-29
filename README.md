<h1 align="center">Foresight</h1>

<p align="center"><strong>Plan today. A brighter tomorrow.</strong></p>

<p align="center">
  Mathematical financial modelling, stochastic simulation and on-device generative AI.<br>
  Built in Swift for iPhone and iPad.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-F05138?logo=swift&amp;logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/SwiftUI-007AFF?logo=swift&amp;logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/iOS_%26_iPadOS-26.5%2B-343434" alt="iOS and iPadOS 26.5 or later">
  <img src="https://img.shields.io/badge/AI-On_device-6750A4" alt="On-device AI">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#technical-highlights">Technical highlights</a> ·
  <a href="#financial-modelling">Financial modelling</a> ·
  <a href="#monte-carlo-forecasting">Monte Carlo</a> ·
  <a href="#on-device-generative-ai">Generative AI</a> ·
  <a href="#software-architecture">Architecture</a> ·
  <a href="#getting-started">Run the app</a>
</p>

<table>
  <tr>
    <th align="center">Goals dashboard</th>
    <th align="center">Purchase Impact</th>
    <th align="center">Monte Carlo forecast</th>
    <th align="center">AI financial explanation</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/goals-dashboard.png" width="200" alt="Goals dashboard with Japan Trip, Emergency Fund and Home Deposit goals, progress and funding status"></td>
    <td align="center"><img src="assets/screenshots/purchase-impact.png" width="200" alt="Purchase Impact comparing baseline savings with a hypothetical Camera purchase"></td>
    <td align="center"><img src="assets/screenshots/forecast-results.png" width="200" alt="Monte Carlo Forecast Results showing 5,000 simulated outcomes, paired success estimates and savings ranges"></td>
    <td align="center"><img src="assets/screenshots/ai-explanation.png" width="200" alt="On-device AI financial explanation with a grounded purchase summary, key consideration and suggested next step"></td>
  </tr>
</table>
<p align="center"><sub>Plan a goal. Compare a purchase. Explore uncertainty. Understand the result. Genuine application captures using fictional financial data.</sub></p>

## Overview

Foresight helps answer a question a transaction history cannot: **how would a decision today change the path to a future goal?** It evaluates savings plans, models hypothetical purchases, and explores how variable income and expenses affect the likelihood of meeting a deadline. An optional language model explains the calculated results in context.

The project brings applied mathematics and computational statistics into a native planning experience: a custom financial engine, a reproducible **5,000-path Monte Carlo simulator**, and a structured AI pipeline with **numerical grounding and response validation**. Each layer has a distinct responsibility, from exact monetary calculations to uncertainty visualisation and natural-language interpretation.

Independently developed by **Ubaid Irfan at Monash University**, Foresight followed an iterative, client-driven software engineering lifecycle: requirements elicitation, proposal approval, scope negotiation, stakeholder consultation, prototyping, architecture, implementation, verification and continuous refinement. The teaching associate acted as the project client within the university setting.

### Technical highlights

- **5,000-path Monte Carlo engine** with $O(N+M)$ working memory for $N$ paths and $M$ months: retain current path balances and monthly summaries rather than a complete simulation matrix.
- **Reproducible stochastic modelling** through seeded SplitMix64, unbiased rejection sampling and paired scenarios sharing identical random inputs.
- **On-device LLM inference** with structured generation, numerical grounding and targeted semantic validation against verified financial results.
- **187 passing automated test executions on each of iOS 26.5 and iOS 27.0**, recorded in historical regression verification; the suite is not distributed in this repository.
- **Privacy-first architecture:** local financial storage and AI inference, with only currency codes sent for exchange-rate lookups.

### Core capabilities

- **Plan:** set savings goals, assess feasibility and inspect projected completion dates and required contributions.
- **Compare:** evaluate a hypothetical purchase against the same financial plan, including foreign-currency purchases.
- **Explore uncertainty:** vary monthly income and expenses, inspect outcome distributions and compare deadline success rates.
- **Understand and revisit:** request contextual AI explanations, preserve decision snapshots and schedule local reminders.

## Financial modelling

The deterministic engine supports **counterfactual scenario analysis**: evaluate the current plan, apply a one-off purchase to starting savings, then evaluate the changed plan using the same financial rules. It calculates goal feasibility, savings trajectories, required monthly contributions, completion delays and deadline-preserving spending thresholds.

Let $S$ be savings, $I$ monthly income, $E$ monthly expenses, $T$ the target, $P$ a purchase, and $n$ the number of deposits through the deadline. Monetary values are expressed in integer minor units.

$$
C = I-E, \qquad B_n=S+nC, \qquad B_n^{\mathrm{purchase}}=S-P+nC
$$

For $n>0$, the additional monthly contribution needed after the purchase is:

$$
\Delta C=\left\lceil\frac{\max(T-B_n^{\mathrm{purchase}},0)}{n}\right\rceil
$$

When the baseline meets a current or future deadline, the maximum purchase preserving it is $P_{\max}=\min(S,B_n-T)$. The engine distinguishes a delayed completion from a missed deadline and represents unavailable estimates explicitly.

<p align="center">
  <img src="assets/screenshots/purchase-details.png" width="280" alt="A Camera purchase delays the Japan Trip goal by one month; Purchase Impact shows the extra monthly savings and deadline-safe purchase threshold">
</p>
<p align="center"><sub>A purchase changes the completion date, required contribution and balance at the deadline.</sub></p>

**Numerical precision is part of the model.** Fixed-point monetary arithmetic uses `Int64` minor units to avoid binary floating-point money errors; checked operations detect overflow. Currency conversion uses `Decimal` and rounds once into the destination currency's minor units. Calendar-based deposits follow clamped monthly anniversaries—31 January becomes 28/29 February, then 31 March—with deposits on the deadline included.

For example, A\$10,000 in savings and A\$1,500 monthly capacity produce A\$19,000 after six deposits. A hypothetical A\$2,000 purchase lowers that to A\$17,000: an A\$18,000 goal needs one additional deposit, or A\$166.67 more per month to retain the original deadline. Evaluating or saving this scenario never changes actual savings.

**Explore the implementation:** [FinancialCalculator](Foresight/Domain/FinancialCalculator.swift) · [PurchaseImpactCalculator](Foresight/Domain/PurchaseImpactCalculator.swift) · [FinancialCalendar](Foresight/Domain/FinancialCalendar.swift)

## Monte Carlo forecasting

A single projection assumes unchanged monthly amounts. Foresight's custom simulation engine instead generates **5,000 possible savings paths**, estimating goal achievement under explicitly chosen income and expense variability. Defaults are ±10% for income and ±15% for expenses; both are adjustable from 0% to 100%.

<p align="center">
  <img src="assets/screenshots/forecast-assumptions.png" width="300" alt="Goal Forecast configuration for Japan Trip and a Camera purchase, with income variability of 10% and expense variability of 15%">
</p>
<p align="center"><sub>Explicit income and expense assumptions drive the paired simulation shown in the opening showcase.</sub></p>

### A bounded stochastic model

For each path and month, income and expenses are sampled independently. For an expected amount $a$ and a whole-number variability percentage $p$, the engine draws:

$$
U,V\overset{\mathrm{iid}}{\sim}\operatorname{Uniform}\{-10\,000,\ldots,10\,000\}
$$

$$
X=\left\lfloor\frac{a\left(2\,000\,000+p(U+V)\right)}{2\,000\,000}+\frac{1}{2}\right\rfloor
$$

Adding two independent uniform integers constructs a **discrete triangular distribution**: central variations are more common than extremes. This gives an explainable, bounded model around the user's assumptions. At 0% variability, the sampled amount equals the entered amount; at 100%, it ranges from zero to twice that amount, rounded to minor units.

The implementation splits the scaling calculation into quotient and remainder before multiplication, preserving numerical precision without requiring an oversized intermediate product. Half-unit ties round upward. Overflow aborts the forecast rather than silently clipping balances or discarding paths, which would distort the distribution.

### Reproducible randomness and paired comparisons

**Seeded SplitMix64** provides repeatable pseudorandom sequences. Custom **rejection sampling** maps its output into 20,001 equally likely integers without modulo bias, keeping the mapping independent of Swift's standard-library sampling implementation. A session retains its seed when assumptions change, supporting controlled comparisons.

For path $j$ at month $m$, the engine advances the balance and derives the purchase scenario from identical stochastic inputs:

$$
B_{j,m}=B_{j,m-1}+I_{j,m}-E_{j,m}, \qquad
B_{j,m}^{\mathrm{purchase}}=B_{j,m}-P
$$

This paired design isolates the purchase's effect instead of adding unrelated sampling noise between scenarios. It also avoids maintaining a second set of simulated paths.

### From paths to interpretable results

The conditional goal-achievement probability estimate is the fraction of paths meeting the target **at the deadline**:

$$
\widehat{p}_{\mathrm{success}}=\frac{1}{N}\sum_{j=1}^{N}\mathbf{1}\!\left[B_{j,n}\geq T\right], \qquad N=5\,000
$$

Monthly balances are summarised using **nearest-rank P10, P50 and P90 percentiles**. These retain actual minor-unit values; P50 is the lower middle observation for 5,000 paths. The interactive chart displays medians and a pointwise P10–P90 band, with exact-value inspection and paired purchase results. That band describes balances at each month, not a guarantee that an entire trajectory remains inside it. Differences in displayed success rates are expressed in percentage points.

### Algorithmic efficiency and concurrent programming

- **Month-major simulation:** update all paths for one month, aggregate them, then advance. Retain current balances and monthly summaries instead of the full path-by-month matrix.
- **Bounded working memory:** $O(N+M)$ space for $N$ paths and $M$ deposit months; monthly sorting gives $O(MN\log N)$ runtime. Forecast horizons are capped at 1,200 deposits.
- **Off-main-actor execution:** an `@concurrent` entry point runs the sequential engine away from UI isolation. Keeping one deterministic execution order makes seeded results reproducible without parallel-worker merging.
- **Lifecycle protection:** cooperative cancellation checks in path batches, monotonic progress reporting, request identity guards, and source validation before execution and publication prevent obsolete results from replacing current ones.

**Model scope:** these are assumption-based simulated outcomes, not guaranteed financial predictions. The model does not fit historical data or include inflation, investment returns, trends or correlated shocks. Goals are evaluated independently against the same profile; funds are not allocated between them. Negative projected balances remain visible. A zero-variability forecast agrees with the deterministic calculation.

**Explore the implementation:** [ForecastEngine](Foresight/Domain/ForecastEngine.swift) · [ForecastViewModel](Foresight/Domain/ForecastViewModel.swift) · [ForecastChart](Foresight/Components/ForecastChart.swift)

## On-device generative AI

Foresight uses Apple's **Foundation Models** framework to explain financial goals, current purchase evaluations and completed Monte Carlo forecasts. On-device LLM inference turns verified computational results into a short summary, key consideration and relevant next step.

**Swift calculates the finances. The language model interprets the results.** Context construction supplies both the numbers and their relationships—such as a deadline shortfall or the difference between purchase scenarios—so the model does not need to perform arithmetic.

```mermaid
flowchart TD
    A["Financial calculation and Monte Carlo engines"] --> B["Snapshot of verified results"]
    B --> C["Context builder: facts, relationships and scenario rules"]
    C --> D["On-device Foundation Models: structured generation"]
    D --> H["Source and request identity guard"]
    H --> E{"Numerical and semantic checks"}
    E -->|Accepted| F["Explanation and app-authored next step"]
    E -->|Rejected| G["Recoverable error with bounded user retries"]
    F --> I["SwiftUI explanation sheet"]
```

<p align="center">
  <img src="assets/screenshots/ai-explanation.png" width="340" alt="AI Explanation describing the $2,000 one-off purchase, unchanged $1,500 monthly capacity and $1,000 deadline-preserving purchase threshold">
</p>
<p align="center"><sub>A closer look at the generated explanation: verified figures support the summary and key consideration, while the app supplies the next-step wording.</sub></p>

### Grounded generation, validated presentation

1. **Context-aware prompt construction.** Dedicated adapters build immutable snapshots for goals, purchases and forecasts. Checked arithmetic derives comparisons, while scenario-specific instructions separate the summary's purpose from the key consideration.
2. **Structured LLM generation.** `@Generable` types and `@Guide` annotations define the response schema. The model selects a next-step identifier from an enum; the app supplies and ranks applicable actions and owns their displayed wording.
3. **Numerical grounding.** A custom validator checks quoted figures against the supplied facts and relationships, including explicitly supported whole-unit rounding. Unsupported numbers, repeated text and inappropriate certainty or advice cause rejection.
4. **Targeted semantic contradiction detection.** Rule-based checks catch known errors: reversing a surplus and shortfall, swapping scenario success figures, treating a one-off purchase as a recurring expense, or describing percentile balances as probabilities.
5. **Controlled publication.** Availability checks, cancellation and attempt identities govern generation. Source validation rejects explanations whose financial context changed. A first greedy attempt can be followed by user-triggered varied retries, with a three-rejection limit per sheet.

These safeguards provide **hallucination mitigation**, not a guarantee of factual correctness. The semantic checks recognise particular wording patterns; an accepted explanation can still misinterpret a result. Generated text never changes the calculation, and prompts and explanations are not sent to a cloud AI service or saved in the financial database.

**Explore the implementation:** [Context builder](Foresight/Domain/FinancialInsightContextBuilder.swift) · [Structured types](Foresight/Domain/FinancialInsightTypes.swift) · [Model service](Foresight/Domain/FoundationModelInsightService.swift) · [Response validator](Foresight/Domain/FinancialInsightValidator.swift)

## Software architecture

The architecture separates presentation, numerical domain logic, persistence and platform services. Small value types carry calculation inputs and results, while explicit state machines govern longer-running work. Application code lives in `Foresight/`; `website/` contains the public [privacy policy](website/privacy.html) and [support page](website/support.html).

```mermaid
flowchart TD
    UI["SwiftUI screens and shared components"] <--> State["AppRouter and feature state"]
    UI --> Store["Persistence stores and data controller"]
    Store --> DB[("SwiftData")]
    State --> Snapshots["Immutable requests and snapshots"]
    Snapshots --> Domain["Calculators, projections and Monte Carlo engine"]
    State --> Services["AI, exchange-rate and reminder services"]
    Services --> Platform["Apple frameworks and Frankfurter API"]
```

- **Domain logic without UI dependencies.** Calculators, calendar rules and statistical aggregation can be reasoned about independently of views and storage.
- **Dependency injection at service boundaries.** Forecast runners, AI and notification protocols, URL sessions, clocks and store factories can be substituted to exercise failure, cancellation and timing behaviour.
- **Concurrency-safe snapshots.** `Sendable` values cross execution boundaries; SwiftData models and contexts remain on the main actor. Request identities and fresh-source checks protect against late results and edited inputs.
- **Explicit persistence and state.** Writes are saved deliberately with failure handling and rollback. Navigation is centralised in `AppRouter`; forecast and AI state models distinguish loading, completion, cancellation, failure and stale results.
- **Stable historical meaning.** Saved decisions copy the evaluated inputs and outputs. Reopening a snapshot does not recalculate it from today's profile, and deleting its original goal does not erase the historical result.

**Explore the implementation:** [ForecastSource](Foresight/Domain/ForecastSource.swift) · [SavedDecisionStore](Foresight/Persistence/SavedDecisionStore.swift) · [ReminderCoordinator](Foresight/Domain/ReminderCoordinator.swift) · [AppRouter](Foresight/App/AppRouter.swift)

## Native application engineering

The numerical and AI systems sit within a complete native workflow:

- **Swift Charts:** interactive savings trajectories, percentile bands, scenario comparisons, month selection and bounded chart windows, with textual inspection controls.
- **SwiftData:** persistent profiles, goals, decision snapshots and reminder intent, with recoverable startup and save failures.
- **REST integration:** asynchronous exchange-rate retrieval through `URLSession`, response validation and `Decimal` conversion across AUD, USD, EUR, GBP, NZD, CAD and JPY.
- **Local notifications:** configurable purchase reviews and weekly goal check-ins, stable notification identifiers, pause/resume reconciliation and navigation to the relevant record.
- **Adaptive SwiftUI:** shared visual components, readable content widths, iPhone and iPad layouts, rotation support, and appearance-aware Light and Dark Mode colours.

<p align="center">
  <img src="assets/screenshots/financial-profile.png" width="230" alt="Financial Profile onboarding with currency, savings, income and expenses fields">
  &nbsp;
  <img src="assets/screenshots/goal-detail.png" width="230" alt="Goal Detail integrating progress, a target deadline and an interactive savings chart">
</p>
<p align="center"><sub>From a local financial profile to a goal-specific projection, using a consistent native interface.</sub></p>

## Quality, accessibility and privacy

**Numerical and behavioural regression coverage.** Swift Testing verifies monetary edge cases, calendar boundaries, currency conversion, persistence and migration, seeded simulation, cancellation, stale-result rejection, AI validation, reminder reconciliation and data erasure. The **31 October 2026** verification recorded **187 passing test executions on each of iOS 26.5 and iOS 27.0**, with zero failures or skips. These are historical development results; the automated suite is maintained separately from this public repository.

**Native workflow verification.** Simulator checks cover persistence across relaunch, startup recovery, confirmed erasure and selected iPad layouts, complemented by developer-performed iPhone, iPad and VoiceOver testing. Release verification continues to focus on device-specific notification delivery, model availability and accessibility behaviour.

**Accessible interaction.** Native patterns informed by Apple's Human Interface Guidelines support semantic text styles, Dynamic Type reflow, VoiceOver labels and monetary descriptions, actionable error recovery and focus handling. Chart inspection also works through labelled controls, so navigating financial data does not depend on dragging gestures.

**Local data and minimisation.** Financial records stay in SwiftData, with no accounts, banking connection, app-operated cloud sync, advertising or analytics SDK. Exchange-rate requests contain currency codes rather than financial amounts or names. Local reminders request permission when enabled; notification previews may show goal or purchase names. Confirmed erasure removes financial records and retries incomplete notification cleanup; existing device backups remain managed by iOS.

**Release engineering.** A privacy manifest, offline policy, recoverable storage and erasure flows accompany successful historical build and analysis checks and an unsigned Release archive. Signing, distribution validation and App Store publication remain future release steps.

## Technology stack

| Layer | Technologies and methods |
| --- | --- |
| Language and concurrency | Swift, async/await, `MainActor`, `Sendable`, Observation |
| Native application | SwiftUI, SwiftData, Swift Charts, UserNotifications, Foundation/URLSession |
| Applied mathematics | Integer monetary arithmetic, calendar projections, counterfactual analysis, Monte Carlo simulation, discrete triangular sampling, SplitMix64, rejection sampling, percentile aggregation |
| Generative AI | Apple Foundation Models, structured generation, contextual prompting, numerical grounding, rule-based response validation |
| Engineering tools | Xcode, Swift Testing, Git |

## Getting started

Use **Xcode 27.1**, the documented development baseline, or a compatible newer toolchain. The app targets **iOS and iPadOS 26.5+** and references iOS 27 SDK APIs behind runtime availability checks. The deployment target does not mean an older SDK can compile the current source. The project uses Swift 5 language mode with approachable concurrency and default main-actor isolation.

```sh
git clone https://github.com/UBAIDIRFAN11/Foresight.git
cd Foresight
open Foresight.xcodeproj
```

1. Select the **Foresight** scheme and a supported iPhone or iPad simulator.
2. Choose **Product → Run** (`⌘R`). For a physical device, select your development team in **Signing & Capabilities** and use a bundle identifier your team can sign.
3. Enter a financial profile, create a goal with a future deadline, and evaluate a purchase.

The public project contains the app target and a shared **Foresight** scheme. Private development documentation and automated tests are excluded; neither is needed to build or run the app. The bundle identifier (`edu.monash.p9`) and Swift module name (`p9`) retain their original identities for compatibility with existing installations and development tooling.

The application uses Apple system frameworks with no third-party package setup, backend or API keys. Same-currency planning and forecasting work offline; foreign-currency lookups require connectivity.

**Optional AI:** explanations require an available Apple Intelligence system model, supported device/region/locale, Apple Intelligence enabled and downloaded model assets. Availability is checked at runtime; core planning remains usable without AI. The current interface, prompts and validation are written in English. See Apple's [Foundation Models availability guidance](https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel).

## Author and acknowledgements

**[Ubaid Irfan](https://github.com/UBAIDIRFAN11)** — independent developer and software engineer responsible for Foresight's requirements, architecture, mathematical modelling, implementation and verification.

- **Apple:** native frameworks, SF Symbols, system typography and developer documentation.
- **Frankfurter:** exchange-rate data accessed by the currency client.
- **Sebastiano Vigna:** the public-domain SplitMix64 reference underlying the Swift generator adaptation.
- **appicon.co:** application icon generation tooling.

Development was assisted by **OpenAI's ChatGPT and Codex, and Anthropic's Claude Code**, as disclosed in the application's About screen.

---

Foresight provides educational planning estimates. Simulated outcomes and AI explanations are not guarantees or a substitute for professional financial advice.
