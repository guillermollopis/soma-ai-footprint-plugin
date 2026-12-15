# SOMA AI Footprint (Claude plugin)

For sustainability consultants. Collect a client's AI usage, run a client assessment on SOMA's peer-reviewed method (Sustainable Production and Consumption, 2026), review the assumptions, and write the client-facing section. All figures are estimated, cover inference only, and come with low, central and high values.

## What it contains

- Skill `client-ai-footprint`: the end-to-end consultant workflow.
- Skill `ai-footprint-report-section`: turns an assessment into CSRD / ESRS E1, GHG Protocol Scope 3 Category 1, or sustainability-report text.
- MCP server `soma` at https://mcp.somaai.earth/mcp. Factor lookups and quick estimates are free and rate-limited. A full client assessment uses one credit from a SOMA account.

## Setup

1. Create or top up a SOMA account at https://somaai.earth/consultants and copy your key (starts with `sk_soma_`).
2. Install: `claude plugin marketplace add guillermollopis/soma-ai-footprint-plugin` then `claude plugin install soma-ai-footprint@soma-ai`. Claude Code asks for the key and stores it in its credential store.
3. Ask: "Run an AI footprint assessment for my client Acme for 2026."

## Data handling

The plugin sends the usage figures you give it (tools, seat counts, token totals, spend) to the SOMA endpoint. Put company-level data in, not prompts, personal data or invoices with contacts. Privacy policy: https://somaai.earth/privacy. Support: guillermollopis@somaai.earth.

## Licence

Plugin files: MIT. SOMA emission factors: see https://somaai.earth/licensing.
