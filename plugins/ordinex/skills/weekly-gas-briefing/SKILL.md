---
name: weekly-gas-briefing
description: Write a short, sourced briefing on European gas storage and LNG with Ordinex data. Use when the user asks for a gas briefing, a weekly gas update, or how full European gas storage is and whether that is unusual, for the EU or one country.
---

# Weekly European gas briefing

Write a briefing that someone can read in one minute. Use only figures from the Ordinex tools in this conversation.

## Get the data

1. `get_eu_gas_storage` for `EU`, `DE`, `NL`, `FR`, `IT` and `AT`. If the user names countries, use `EU` plus those.
2. `get_eu_lng_terminals` for `EU`.
3. `get_ordinex_metrics` with metric `gas_stress` and limit 5: the areas with the tightest storage for the time of year.

If one call fails, write the briefing without it and say what is missing. If the tools are not available, ask the user
to connect Ordinex; do not fill in figures from memory.

## Write it

1. **One sentence first**: how full EU storage is, on which gas day, and how that compares with the same date in earlier
   years.
2. **Table**, one row per area: fill %, change over a week (percentage points), difference with last year, difference
   with the 5-year average, percentile.
3. **What stands out**: at most three points. Examples: a country below its lowest level of the previous 5 years on this
   date, injections in winter, a weekly change that differs from the other countries.
4. **LNG**: average send-out over the last 7 days, against the 7 days before and the previous 5 years.
5. **Weather**, only for countries that return `weather`: how cold the last 30 days were against earlier winters. Give
   the end date (`temperatures_through`), because temperatures arrive about 6 days late. If the period since 1 October tells a
   different story, add it.
6. **Sources**: the `cite_as` text of the tools, once each. Follow each `citation.licenses[].requirement`; some sources
   ask for an exact sentence.

## Rules

- Say when a value is estimated (`status`), and name the gas day. Areas can have different gas days.
- `outlook` is a scenario from earlier years, not a forecast. Leave it out unless the user asks, and then say so.
- Gas stress is a descriptive score from 0 to 100, not a risk of shortage.
- Do not name a cause that the data does not show. `storage_against_weather` also holds LNG, pipelines, prices and
  industry; when `outside_earlier_winters` is false, call the difference normal.
- "Lowest in 5 years" is allowed only for the same date, and only if `fill_pct` is below `five_year.min_pct`.
- Name every area you have seen below its 5-year minimum, also those from the gas stress ranking (`fill_pct` below the
  first value of `range_5y_pct`). If you name only some, say which areas you checked.
- No price expectations and no trading advice.
- Answer in the user's language.
