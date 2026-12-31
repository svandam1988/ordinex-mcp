---
name: imbalance-day-review
description: Explain one day (up to 7 days) of settled electricity imbalance prices in a European area with Ordinex data. Use when the user asks what happened on the imbalance market, about price spikes or negative quarter-hours, or how unusual a day was, for example in the Netherlands, Belgium, France or Great Britain.
---

# Imbalance day review

Show what happened and how unusual it was. Use only figures from the Ordinex tools in this conversation.

## Get the data

1. Take the area and date from the question. With no area, ask for it. With no date, use yesterday in that area.
2. Call `get_imbalance_prices` with `area`, `date` and `days`. For one or two days you also get the separate prices per
   settlement period; for longer periods only summaries. The maximum is 7 days per call.
3. If `completeness.complete` is false, or the day has no data yet, say so first. Offer the last complete day.

There is no imbalance price data for Germany, Switzerland, Portugal and Ireland. Say so instead of using a neighbouring
country. If the tools are not available, ask the user to connect Ordinex; do not fill in figures from memory.

## Write it

1. **One sentence first**: was it a normal day or not, against the 90 days before (`context_90d`).
2. **Figures**: average, highest and lowest price with their local times, and the number of negative periods. Use the
   unit that the tool returns; it is not always euros.
3. **Course of the day**: the hours with the highest and lowest averages, and the largest spikes.
4. **How unusual**: the percentiles, and the last day with a higher maximum.
5. **Source**: the `cite_as` text. Follow each `citation.licenses[].requirement`; some sources
   ask for an exact sentence.

## Rules

- Some areas publish two prices. Name them: the price for a shortage (`insufficient_balance`) and for a surplus
  (`excess_balance`). Do not average them. Others publish one price for both; `pricing` tells you which applies.
- Great Britain has half-hourly periods and prices in pounds. Follow the note in the answer about its status.
- Times are local to the area. Percentiles compare with 90 days, so never write "record" or "highest ever".
- The data shows prices, not causes. If the user asks why, say that the cause is not in this data; you may list what to
  check (wind and solar output, outages, demand), clearly as open questions.
- These are not day-ahead or retail prices.
- No forecasts and no trading advice.
- Answer in the user's language.
