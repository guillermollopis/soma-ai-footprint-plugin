---
name: ai-footprint-report-section
description: Turns a SOMA AI footprint assessment into client report text for CSRD and ESRS E1, GHG Protocol Scope 3 Category 1, or a sustainability-report paragraph, with the right caveats. Use when a consultant asks to write up, draft or phrase the AI footprint section, a disclosure note, a methodology statement or an executive paragraph from assessment results.
---

# AI footprint report section

Writes the client-facing text from results already produced by `create_client_assessment` (or its `report_section_markdown`). Do not run new numbers here. If no assessment exists in the conversation, run the `client-ai-footprint` workflow first.

## Rules
1. Use only figures from the assessment. Always give low, central and high.
2. Say "estimated". Never "measured", "validated", "certified", "guaranteed", "audit-ready" or "compliant".
3. Say the scope is inference only: model training and hardware embodied in client devices are out of scope, and no provider-specific renewable claims are reflected.
4. Name the method as peer-reviewed (Sustainable Production and Consumption, 2026) and copy the factor version from `method_note`.
5. Never write that a standard requires AI reporting. Whether AI is material is the client's double-materiality decision.
6. The text is a draft. The consultant and the client approve it before it leaves the consultant.

## Choose the format
| Client asks for | Format |
|---|---|
| CSRD reporter, ESRS E1 | A: ESRS E1 |
| GHG inventory, CDP, SBTi screening | B: Scope 3 Category 1 |
| Annual or sustainability report, board paper | C: paragraph |

### A. CSRD and ESRS E1
Place AI inside the gross Scope 3 greenhouse gas emissions disclosed under E1-6, in the purchased goods and services category. Provide:
- One sentence on what was included (purchased AI services used by employees and via APIs) and the period.
- The estimated figure with range, in tCO2e or kg CO2e as the report uses.
- Methodology and significant assumptions, as ESRS asks for an explanation of calculation methods: token-based or message-based estimate, SOMA emission factors version, location-based grid, inference only.
- Data quality statement: which lines rest on billed tokens, which on seat counts and defaults.
- A note that the estimate may be refined as supplier-specific data becomes available.
Add that materiality of AI use is assessed by the company. Do not state that the company is obliged to report it.

Template:
> Purchased AI services (employee use of [tools] and API use) are included in Scope 3, purchased goods and services, for [period]. We estimate [central] kg CO2e (range [low] to [high]) using a token-based method for [n] services and a message-based method for [m] services, with SOMA AI emission factors [version]. Figures are estimated, location-based and cover inference only. [Share]% of the estimate rests on default assumptions, which we intend to replace with supplier data.

### B. GHG Protocol Scope 3 Category 1
Frame as purchased goods and services, sub-category purchased cloud and data-centre services. State the method tier per line: average-data using billed tokens (stronger), average-data using messages or seats (weaker), spend-based (screening only). Report location-based. Market-based equals location-based unless the client holds a documented supplier-specific figure, so do not lower the number for a provider's renewable purchases. Remove double counting with cloud dashboards and spend-based Category 1 lines. Copy the boundary statement from the assessment `method_note`.

Template:
> Scope 3, Category 1 (purchased goods and services), purchased AI inference, [period]. Method: average-data estimate, [tier statement per line], SOMA AI emission factors [version]. Basis: location-based, life-cycle grid factors. Boundary and exclusions: [from method_note]. Status: estimate, not measured. Method peer-reviewed (Sustainable Production and Consumption, 2026).

### C. Sustainability-report paragraph
Plain language, under 120 words, no jargon:
> We estimate that our use of AI tools in [period] led to about [central] kg CO2e, between [low] and [high], and about [water central] litres of water. This is an estimate based on SOMA's peer-reviewed method (Sustainable Production and Consumption, 2026) and covers the running of the AI services we use, not their training. Our next step is to replace assumptions with data from our suppliers and to review model and region choices, which can change the figure materially.

## Caveats to include every time
- Estimated, with a range that reflects differences between models and message sizes. It is not a confidence interval, and the true value is more likely above the central value than below.
- Inference only. Training and hardware embodied in devices are excluded.
- Depends on the usage data supplied and the defaults listed in the assumptions.
- Factor version and licence line as given in `method_note`.

## Next steps to offer
Move the biggest lines up the data ladder (billed tokens instead of seats), confirm the serving region with vendors, review `reduction_options` as indicative levers, rerun next period.
