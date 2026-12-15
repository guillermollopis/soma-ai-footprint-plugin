---
name: client-ai-footprint
description: Runs a consultant's AI footprint assessment for one client company and one reporting period with SOMA, from scoping and usage collection through credit check, create_client_assessment, assumption review and the client-facing write-up. Use when a consultant asks to assess, estimate or report on a client's AI use, energy, carbon or water, to prepare a client AI usage questionnaire, to check SOMA credits, or to compare models and regions for a client.
---

# Client AI footprint assessment

For consultants using SOMA. One assessment covers one client company and one reporting period and uses one credit. Running the same client and period again within 12 months does not use another credit. Every number is estimated, covers inference only (no model training, no hardware embodied in client devices), and comes as low, central and high.

## Rules
1. Say "estimated", never "measured". Say the method is peer-reviewed (Sustainable Production and Consumption, 2026). Never say validated, certified, guaranteed or real time.
2. Always show low, central and high together. The range is the spread between models and message sizes, not a confidence interval.
3. Take every number from a tool result in this conversation. Do not calculate or recall figures yourself.
4. Show the `method_note` with the figures, and list every default used from `assumptions`.
5. Never mention prices or push a purchase. If a tool says credits are missing, tell the consultant to add credits on their SOMA account at https://somaai.earth/consultants and stop.
6. Keep client data at company level: tools, seat counts, token totals, spend. No prompts, no staff names, no invoices with contacts.
7. Reductions are "indicative", never "guaranteed".

## Free tools or one credit
| Need | Use | Credit |
|---|---|---|
| Quick order of magnitude for a tool or model | `estimate_chat_usage`, `estimate_footprint` | No |
| Non-text usage (embeddings, image, audio, video) | `estimate_modality` | No |
| Which model class a model name belongs to | `model_class` | No |
| Region codes, region comparison | `list_regions`, `compare_regions` | No |
| Check credits and expiry | `my_account` | No |
| A client deliverable with per-line results, assumptions, method note and report section | `create_client_assessment` | One per client and period |

Use the free tools while scoping and for sales conversations. Spend a credit only when the consultant is ready to hand a result to the client and the usage lines are complete enough to defend.

## Workflow
```
- [ ] 1. Scope: client label, reporting period (for example "2026"), region if known, headcount
- [ ] 2. Collect usage (see below)
- [ ] 3. Order-of-magnitude check with a free tool, show it as indicative
- [ ] 4. my_account: credits remaining and next expiry
- [ ] 5. Confirm with the consultant before running the assessment
- [ ] 6. create_client_assessment
- [ ] 7. Review assumptions with the consultant, rerun if a default is replaced by real data
- [ ] 8. Write the client section and next steps
```

### 1. Scope
Ask for the client label (company name or the consultant's own code), the period, the region the client's AI is served from if known, and the number of employees. Ask whether the client already reports AI inside cloud dashboards or a spend-based Scope 3 Category 1 line, to avoid double counting.

### 2. Collect usage
Ask for what the client can see in ten minutes. For each AI service:
- Tool or API (ChatGPT Enterprise, Claude, Copilot, Gemini, a coding tool, an API such as gpt-5)
- Model or plan if known, and whether reasoning mode is on by default
- Seats or users, and roughly how many requests per user per day
- Billed tokens per month (input, output) when an invoice or usage export exists
- Monthly spend in EUR if known
- Image, audio or video features: record the volume and use `estimate_modality` separately

Mark every cell the client does not know as unknown. Never invent a value. The tool applies defaults and lists them in `assumptions`.

If the consultant needs to ask the client, offer this questionnaire to send as is:

> Subject: AI tools used at [Company], [period]
> To prepare the AI section of your sustainability report, please reply with the following for [period]. Rough numbers are fine, and "don't know" is a valid answer.
> 1. Which AI tools does your company pay for (chat assistants, copilots, coding tools, AI features in other software, APIs)? Include tools staff buy themselves.
> 2. For each: how many people use it, and roughly how many requests per person per day?
> 3. Which model or plan, if you know it?
> 4. If you use an API: the monthly token totals per model from the invoice or usage page.
> 5. Roughly what do you spend on each per month?
> 6. Does any tool generate images, audio or video?
> 7. Is AI already counted in a cloud carbon dashboard or in a spend-based purchased services figure?
> Please send totals only. Do not send prompts, staff names or invoices with personal details.

### 3 and 4. Check and credits
Run a free estimate for the largest line to sanity-check scale. Then call `my_account` and tell the consultant how many credits remain and when the next ones expire. If the same client and period was assessed in the last 12 months, say the rerun does not use a credit.

### 5 and 6. Run
Show the consultant the usage lines as a table (tool, model, users, requests, tokens, spend, source, default or provided) and ask for a yes. Then call `create_client_assessment` with `client_label`, `period`, optional `region`, `usage` (1 to 50 lines), and optional `employees` and `ai_spend_eur_per_month`. If the result says no credits remain, relay it and stop.

### 7. Review assumptions
Walk through `assumptions` line by line. For each default, ask whether the client can supply the real value. Typical high-impact items are model class, region and reasoning mode. Rerunning the same client and period with better data is free within 12 months.

### 8. Write up
Give, in this order:
1. A two-line summary: total energy (kWh), CO2e (kg) and water (L) for the period, each low / central / high, labelled estimated and inference only.
2. A table per usage line with the same three values.
3. The three biggest drivers (largest line, region, model class).
4. `reduction_options`, labelled indicative, with the percentage change in CO2e and a euro change only when spend was provided.
5. The `method_note` verbatim.
6. The draft `report_section_markdown`, edited with the consultant, or hand over to the `ai-footprint-report-section` skill for CSRD, GHG Protocol or sustainability-report wording.
7. Next steps for the client: move from seats to billed tokens (the data ladder: seats, then admin export, then invoice tokens, then token logs), confirm the serving region in vendor contracts, decide materiality, and rerun next period.

## Boundary to state with any figure
Estimate of purchased AI inference (Scope 3 Category 1, purchased goods and services), location-based. Excludes model training and development beyond what the method note states, staff devices, fine-tuning, and image, audio and video unless estimated separately. Providers' renewable purchases are not reflected. Estimated, not measured.

## Hand off
Factor values, class assignment and method questions go to SOMA at guillermollopis@somaai.earth. Do not give legal or compliance conclusions. The client decides materiality and the verifier decides assurance.
