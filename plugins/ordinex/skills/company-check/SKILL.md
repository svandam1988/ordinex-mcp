---
name: company-check
description: Make a sourced fundamental check of one US-listed company from its SEC filings with Ordinex data. Use when the user asks for a check, health check or overview of a US company, covering its results, balance sheet, insider trades, large holders and recent events. Not for stock prices or valuation.
---

# Company check

Give a balanced overview of one company from its SEC filings. Use only figures from the Ordinex tools in this
conversation.

## Get the data

Find the US ticker first. If a name fits more than one company, ask which one.

1. `get_company_scores`: scores, comparison with the sector, trends over one year.
2. `get_company_financials`: `revenue`, `operating_income`, `net_income`, `free_cash_flow`, `cash`, `long_term_debt`,
   for the last 8 quarters.
3. `get_insider_activity`: type `all`, 90 days.
4. `get_institutional_holders`: limit 15, so that a large change by a smaller holder is not missed.
5. `get_ownership_filings`: recent stakes above 5%.
6. `get_company_events`: with `days` 90 (the default is 30).

If one call fails or returns nothing, continue and say what is missing. If the company is not covered, say so. If the
tools are not available, ask the user to connect Ordinex; do not fill in figures from memory.

## Write it

1. **Two sentences first**: what the filings show overall, with the strongest and weakest point. Base
   growth on the last 12 months (`ttm`), because single quarters can swing widely.
2. **Results**: a small table with the last 4 quarters against the same quarters a year earlier.
3. **Strong and weak points**: at most three each, every one with a figure and its period.
4. **Insiders**: open-market purchases and sales, by how many people and for how much. Keep grants, tax withholding and
   option exercises apart; they are not a decision to buy or sell.
5. **Large holders and events**: only what changed recently. Use `by_parent`, and name the largest increases as well as
   the largest decreases.
6. **Sources**: links to the filings that the tools return, and the `as_of` date.

## Rules

- A missing value (`null`) is unknown, not zero and not bad. Banks and insurers lack several figures.
- `get_institutional_holders` covers a fixed list of large managers at the end of a quarter, not all holders. Never call
  the total "institutional ownership".
- Fiscal quarters can differ from calendar quarters. Give the end date of the period.
- There are no stock prices or valuation ratios. If the user asks whether the stock is cheap, say this data cannot
  answer that.
- Describe; do not advise to buy, sell or hold, and do not predict results.
- Answer in the user's language.
