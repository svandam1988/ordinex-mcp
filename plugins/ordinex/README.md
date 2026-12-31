# Ordinex plugin for Claude

Connects Claude to the [Ordinex](https://mcp.ordinexdata.com) server and adds three skills that turn its data into a
finished answer. Every figure comes with its source and date. Free during the beta.

## What it does

| Skill                  | Ask for example                                          | You get                                                                                                     |
| ---------------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `weekly-gas-briefing`  | "Give me this week's European gas briefing"              | Storage in the EU and the main countries against last year and the previous 5 years, LNG and past weather   |
| `imbalance-day-review` | "What happened on the Dutch imbalance market yesterday?" | Extremes, negative quarter-hours and how unusual the day was, for 28 European areas and Great Britain       |
| `company-check`        | "Do a check of Matador Resources"                        | Scores, results, insider trades, large holders and recent events of a US company, with links to SEC filings |

The other Ordinex tools (US gas and oil, Texas power prices, macro figures and more) also work without a skill: ask in
plain language.

## How to start

1. Install the plugin.
2. Connect Ordinex when Claude asks for it: enter your email and the code you receive. There is no key to copy.
3. Ask one of the questions above. You can write in your own language.

## What data it sends

Claude sends the inputs of each tool call to `https://mcp.ordinexdata.com/mcp`: things like a country, date or company
ticker. Your email address is used to sign in. The skills are text only; the plugin has no scripts and runs nothing on
your computer. See the [privacy page](https://mcp.ordinexdata.com/privacy).

## Good to know

- Descriptive data: no forecasts, no investment or trading advice.
- Not available: stock prices, valuation ratios, and European day-ahead or retail electricity prices.
- The beta has a daily limit on calls per account.
- Questions: contact@ordinexdata.com

## Licence

The files in this folder are under the [MIT licence](LICENSE). It does not cover the Ordinex server or the data. Each
answer names the source of its data and that source's terms.
