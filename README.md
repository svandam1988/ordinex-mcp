# Ordinex Energy & Company Data — MCP server (free beta)

A remote [MCP](https://modelcontextprotocol.io) server that gives AI agents (Claude, Cursor,
VS Code, ChatGPT and other MCP clients) clean, sourced data on:

- **European electricity imbalance prices** (28 areas incl. NL, BE, FR, ES, IT, PL, the Nordics and the Baltics; 15-minute, ENTSO-E) and the half-hourly **system price of Great Britain** (Elexon)
- **Texas power prices** (ERCOT hubs and load zones) and **US grid demand and generation mix** (7 grid operators, EIA-930)
- **Gas and oil**: European gas storage (GIE AGSI+) and LNG terminals (GIE ALSI); Henry Hub, WTI and Brent spot prices, US gas storage and weekly US oil inventories (EIA); futures positioning (CFTC)
- **Power plants of listed US utilities**: capacity and generation per fuel, projects and planned retirements (EIA via PUDL)
- **Energy factors** with their validation tier and out-of-sample test results
- **Macro**: U.S. Treasury yield curve; inflation, jobs, growth and policy rates for the US (BLS, BEA) and Europe (Eurostat, ECB)
- **US company financials** from SEC filings: fundamentals with links to the source filings, comparisons, screens, insider trades, 5%+ stakes and fund holdings, company events (8-K), commodity exposure, and the text of risk factors, MD&A and earnings releases with changes against the previous filing

Every answer includes its `source` and an `as_of` date. Free during the beta; no ads, nothing to buy.

- Endpoint: `https://mcp.ordinexdata.com/mcp` (Streamable HTTP)
- Claude users need no key: connect from Claude's connector directory (see below)
- Free key for Cursor, VS Code and other clients: <https://mcp.ordinexdata.com/signup>
- Data freshness: <https://mcp.ordinexdata.com/status>
- Live example: [European gas storage tracker](https://mcp.ordinexdata.com/tracker/eu-gas-storage)
- MCP Registry name: `com.ordinexdata/mcp`

This is an MCP server: your AI assistant calls it for you, you ask in plain language. It is not
a REST API for your own code.

## Quick start

Which setup is yours?

- **You use Claude** (claude.ai, the desktop app or your phone): connect from the directory, no key.
- **You use Claude Code**: add the server and sign in through your browser, no key needed.
- **You use Cursor, VS Code, Cline or another MCP client**: get a free key and paste it into the config.

**Claude** (claude.ai, Claude Desktop, Claude mobile)

1. Open [Ordinex in Claude](https://claude.ai/directory/connectors/ordinex-energy-company-data), or go to Settings → Connectors and search for **Ordinex**
   (listed as _Ordinex Energy & Company Data_).
2. Click **Connect**, enter your email, type the code you receive and allow access.

No account to set up first and no key to copy. Not finding it? Choose **Add custom connector**
with name `Ordinex` and URL `https://mcp.ordinexdata.com/mcp`, then connect the same way.
On Team and Enterprise plans an owner adds the connector first; members then connect with
their own email.

**Claude Code**

```bash
claude mcp add --transport http ordinex https://mcp.ordinexdata.com/mcp
# then /mcp → Authenticate (browser sign-in), or use a key instead:
claude mcp add --transport http ordinex https://mcp.ordinexdata.com/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

For the clients below, get a free key at <https://mcp.ordinexdata.com/signup> (you sign in
with an emailed code, no password) and replace `YOUR_KEY`.

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "ordinex": {
      "url": "https://mcp.ordinexdata.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**Cline** (MCP Servers → Configure → `cline_mcp_settings.json`)

```json
{
  "mcpServers": {
    "ordinex": {
      "type": "streamableHttp",
      "url": "https://mcp.ordinexdata.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`; VS Code asks for the key once and stores it securely)

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "ordinex-key",
      "description": "Ordinex MCP API key",
      "password": true
    }
  ],
  "servers": {
    "ordinex": {
      "type": "http",
      "url": "https://mcp.ordinexdata.com/mcp",
      "headers": { "Authorization": "Bearer ${input:ordinex-key}" }
    }
  }
}
```

**Any other client**: Streamable HTTP to `https://mcp.ordinexdata.com/mcp`, with OAuth sign-in
(discovered from the 401 response, RFC 9728) or the header `Authorization: Bearer YOUR_KEY`.

### Claude plugin

[`plugins/ordinex`](plugins/ordinex) holds a plugin for Claude: this server plus three skills, for a weekly European gas
briefing, a review of an imbalance-price day, and a check of a US company. The plugin folder is under the MIT licence;
that licence does not cover the server or the data.

### Example questions

- "How many negative imbalance-price quarter-hours did the Netherlands have last week?"
- "What would a 2-hour battery have earned on Belgian imbalance prices last year, gross?"
- "Are US gas inventories high or low for this time of year?"
- "How did Henry Hub and Brent move this quarter?"
- "Revenue and free cash flow of NVDA over the last 8 quarters."
- "Compare the operating margin of AAPL, MSFT and GOOGL."
- "Companies with a Piotroski score of 7+ and ROIC above 15%."
- "Which companies had several insiders buying in the last 30 days?"

## Tools

| Tool                          | What it answers                                                                                                                                                                                                                   | Source                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `get_imbalance_prices`        | Settled imbalance prices for 28 European areas (15-minute) and Great Britain (half-hourly, GBP): min/max/avg, negative intervals, per local day and per hour of day.                                                              | ENTSO-E Transparency Platform (CC BY 4.0), Elexon BMRS   |
| `get_battery_imbalance_value` | What a grid battery would have earned, gross, on past imbalance prices in one of 28 European areas: per month and per MW, by a simple rule and as a theoretical ceiling. Not a forecast.                                          | ENTSO-E (CC BY 4.0), computed by us                      |
| `get_ercot_prices`            | Texas power prices (USD/MWh) per hub or load zone: day-ahead or real-time, daily stats, cheapest block.                                                                                                                           | ERCOT public data (compiled by us)                       |
| `get_ercot_price_history`     | Texas day-ahead prices per year or month since December 2010: average, median, extremes, negative hours, gap between the cheapest and most expensive hours of the day.                                                            | ERCOT public data (compiled by us)                       |
| `get_us_grid`                 | US grid operators (ERCOT, CAISO, PJM, MISO, NYISO, ISO-NE, SPP): daily demand and peak, generation by fuel, renewable and carbon-free share, net imports, vs the past year; hourly for up to 2 days.                              | U.S. Energy Information Administration (EIA-930)         |
| `get_commodity_prices`        | Daily Henry Hub gas, WTI and Brent spot prices, with change, min/max and monthly averages for long ranges.                                                                                                                        | U.S. EIA (public domain)                                 |
| `get_gas_storage`             | US working gas in storage (Bcf): latest week, weekly change, year ago, 5-year range and seasonal percentile.                                                                                                                      | U.S. EIA (public domain)                                 |
| `get_eu_gas_storage`          | European gas storage per country or EU total: fill %, TWh, flows, year ago, 5-year range, season-end scenario, a warning when flows and stock do not match, and for DE, NL, FR, IT and AT how cold it was and what that explains. | Gas Infrastructure Europe (GIE) AGSI+; ERA5 (Copernicus) |
| `get_eu_lng_terminals`        | European LNG terminals per country or EU total: send-out (GWh/d), LNG in tanks, share of declared capacity, year ago, 5-year range.                                                                                               | Gas Infrastructure Europe (GIE) ALSI                     |
| `get_energy_factors`          | Energy factors with their test results and tier (crude spread, ERCOT spark spreads, DE-LU capacity/flows, 50Hertz balancing price; US storage percentile as context only).                                                        | EIA, ERCOT, ENTSO-E (CC BY 4.0)                          |
| `get_energy_anomalies`        | What is unusual right now across all energy data (imbalance prices, EU gas storage, LNG, gas/oil prices, US storage, Texas power), ranked, each with source and chart link.                                                       | ENTSO-E, GIE AGSI+/ALSI, EIA, ERCOT                      |
| `get_company_financials`      | Revenue, profit, cash flow, balance sheet, margins, YoY growth and TTM of one US company.                                                                                                                                         | SEC EDGAR XBRL (public domain)                           |
| `compare_companies`           | One metric across 2-10 companies, with YoY change and rankings; companies with outdated figures are not ranked.                                                                                                                   | SEC EDGAR XBRL                                           |
| `screen_companies`            | Screen ~4,300 US companies on SEC-based fundamentals and quality scores (Piotroski, ROIC, margins, ...).                                                                                                                          | Computed from SEC EDGAR filings                          |
| `get_company_scores`          | Quality check-up of one company: Piotroski, financial health, business and management quality, cash flow.                                                                                                                         | Computed from SEC EDGAR filings                          |
| `get_insider_activity`        | Insider purchases and sales for one company, or companies with the most insiders buying.                                                                                                                                          | SEC EDGAR Form 4                                         |
| `get_insider_clusters`        | Companies where several insiders bought independently in a recent window, with holding increase, Piotroski and financial health, and the previous comparable cluster.                                                             | SEC EDGAR Form 4 + own scores                            |
| `get_ownership_filings`       | Who filed a 5%+ stake (Schedule 13D activist / 13G passive, with amendments) or a planned insider sale (Form 144) in one company, or all recent filings.                                                                          | SEC EDGAR filings                                        |
| `get_institutional_holders`   | Which tracked investment managers hold a company per 13F quarter, and who bought, added to, trimmed or sold the position. Managers are also summed per parent company, share classes added up.                                    | SEC EDGAR Form 13F                                       |
| `get_ordinex_metrics`         | Ordinex Gas Stress (EU countries), Energy Imbalance (28 European areas) and Insider Conviction (US companies): 0-100 scores with visible components and an open method.                                                           | GIE AGSI+/ALSI, ENTSO-E, SEC EDGAR (computed by us)      |
| `get_company_events`          | Company events from 8-K items (leadership changes, deals, restatements, auditor changes, ...) and 10-K/10-Q.                                                                                                                      | SEC EDGAR filings index                                  |
| `get_filing_section`          | Text of a 10-K/10-Q section (risk factors, MD&A, business, market risk, legal proceedings) or the latest earnings release, paged; optionally what changed vs the previous filing.                                                 | SEC EDGAR filings                                        |
| `get_commodity_exposure`      | How closely one company's quarterly revenue, profit, cash flow or margins moved with Henry Hub, WTI or Brent prices.                                                                                                              | SEC EDGAR + U.S. EIA (public domain)                     |
| `get_yield_curve`             | U.S. Treasury yield curve (nominal or real): yields 1 month to 30 years, changes over 1 week/month/year, 10y-2y, 10y-3m and 30y-5y spreads with inversion history.                                                                | U.S. Department of the Treasury (public domain)          |
| `get_macro_indicators`        | US and euro-area inflation (CPI, PCE, HICP, core), unemployment with the Sahm rule, payrolls, wages, GDP, industrial production and ECB policy rates.                                                                             | BLS, BEA, Eurostat, ECB                                  |
| `get_macro_exposure`          | How closely one company's quarterly revenue, profit, cash flow or margins moved with the 10-year yield, inflation, unemployment or GDP growth.                                                                                    | SEC EDGAR + Treasury, BLS, BEA                           |
| `get_utility_power_plants`    | Power plants of 33 listed US utilities: capacity and generation per fuel, largest plants, construction projects by status, planned retirements; or a ranking by the share of one fuel.                                            | U.S. EIA via PUDL (Catalyst Cooperative, CC BY 4.0)      |
| `get_us_oil_inventories`      | US crude, Strategic Petroleum Reserve, Cushing, gasoline and distillate stocks and refinery utilisation: weekly change and the same week of the 5 previous years.                                                                 | U.S. EIA (public domain)                                 |
| `get_cftc_positions`          | Weekly futures positioning in WTI, Henry Hub, RBOB gasoline and ULSD: managed-money long, short and net with 3-year context, plus producers and swap dealers.                                                                     | CFTC Commitments of Traders (public domain)              |
| `get_watchlist_changes`       | What changed in the last days for your saved watchlist (or a list you give): filings, insider trades, stakes, gas storage, imbalance and commodity prices.                                                                        | SEC EDGAR, GIE, ENTSO-E, EIA                             |

Every answer carries `source`, `as_of` and a `citation` (ready-to-paste credit plus the licence of
each source); gas storage, LNG and imbalance answers also link a shareable chart (`chart`).
On the dashboard you can set email alerts, e.g. "German gas storage below 40%", and save a watchlist
of companies and energy areas, with an optional weekly email on what changed.

Not offered, because the data is not licensed for reuse: European day-ahead or retail
electricity prices, stock prices, valuation ratios (P/E etc.), market cap.

Conventions: amounts in USD (not thousands), margins and returns in %, European energy times in UTC
plus the area's local time, ERCOT hours as hour ending in Texas time (America/Chicago).

Context: answers place values in their history or peer group. Commodity prices against 1 year,
5 years and the full history; imbalance and ERCOT days against the 90 days or year before;
European gas storage against the same date in the previous 5 years;
company scores against all covered companies and the company's sector. Each comes with
percentiles and the most recent earlier higher or lower value.

## Prompts

Ready-made requests (in Claude: the **+** menu, then the connector):

| Prompt                 | Arguments                  | What it does                                                              |
| ---------------------- | -------------------------- | ------------------------------------------------------------------------- |
| `company_health_check` | `ticker`                   | Scores, peers, trends, financials and insiders of one company             |
| `imbalance_day_review` | `area` (28 areas), `date`  | Extremes, negative quarter-hours and how unusual the day was              |
| `ercot_day_review`     | `settlement_point`, `date` | Day-ahead (and real-time for Houston) prices, cheapest block, unusualness |
| `gas_market_snapshot`  | –                          | US gas storage versus 5-year range, gas and oil prices in context         |
| `eu_gas_storage_check` | `area` (EU or country)     | European gas storage: fill level, drawdown pace, versus last 5 years      |

## Limits, privacy and terms

- Beta limits per account (all keys and connectors together): **500 tool calls per day** (reset 00:00 UTC) and **30 per minute**.
  Listing tools does not count. At the limit the tool returns a readable `limit_hit` message.
- We log per call: key, tool, time, success, response time and a normalised summary of the
  arguments (e.g. a ticker or date range). We never see your prompts or conversations.
  Details: <https://mcp.ordinexdata.com/privacy>
- Data is provided as is and is not financial advice: <https://mcp.ordinexdata.com/disclaimer>
- Feedback and questions: contact@ordinexdata.com

## Data sources and licences

| Data                                          | Source                                              | Licence                                                                                                                      |
| --------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Imbalance prices (28 areas)                   | ENTSO-E Transparency Platform                       | CC BY 4.0 (attributed in every response)                                                                                     |
| Great Britain system prices                   | Elexon Limited (BMRS)                               | [BMRS open data licence](https://www.elexon.co.uk/bsc/data/balancing-mechanism-reporting-agent/copyright-licence-bmrs-data/) |
| Power plants of US utilities                  | U.S. EIA (forms 860, 860M, 923) via PUDL            | CC BY 4.0 (PUDL), public domain (EIA)                                                                                        |
| European gas storage, LNG                     | Gas Infrastructure Europe (GIE) AGSI+ and ALSI      | Reuse with attribution (in every response)                                                                                   |
| Temperatures next to European gas storage     | ERA5, Copernicus Climate Change Service (C3S/ECMWF) | CC BY 4.0, with attribution                                                                                                  |
| Gas/oil prices, US gas storage                | U.S. Energy Information Administration              | Public domain                                                                                                                |
| US grid demand and generation mix             | U.S. EIA (EIA-930)                                  | Public domain                                                                                                                |
| US oil inventories                            | U.S. EIA (Weekly Petroleum Status Report)           | Public domain                                                                                                                |
| Futures positioning                           | U.S. CFTC Commitments of Traders                    | Public domain                                                                                                                |
| Yield curve                                   | U.S. Department of the Treasury                     | Public domain                                                                                                                |
| US macro indicators                           | BLS, BEA                                            | Public domain                                                                                                                |
| European macro indicators                     | Eurostat, ECB                                       | Reuse with attribution                                                                                                       |
| Company financials, insider trades, ownership | SEC EDGAR (XBRL, Form 4, 13D/13G, 144, 13F)         | Public domain                                                                                                                |

Contains BMRS data © Elexon Limited copyright and database right 2026.
If you republish these prices, include this statement as well.

Scores in `screen_companies` (Piotroski, ROIC, margins, ...) are computed from SEC filings only.
No data from paid vendors is passed on.

## About this repository

This repository holds the public documentation and the MCP Registry metadata
([`server.json`](server.json)) for the hosted server. The server itself runs at
`https://mcp.ordinexdata.com/mcp`; its source code is not public.

Questions, bugs or data requests: open an issue here or email contact@ordinexdata.com.
