# CRM & Commercial Analytics Dashboard

An interactive Power BI dashboard analyzing B2B SaaS sales pipeline, win/loss
performance, sales rep productivity, and subscription retention — built on a
synthetic CRM dataset modeled after real-world sales operations.

## Why this dashboard

Most CRM tools (Salesforce, HubSpot) show you *what happened deal by deal*, but
leadership needs the aggregate picture: **is the pipeline healthy, are we winning
more than we're losing, which reps and channels perform best, and are we retaining
the customers we already won?** This dashboard answers those four questions across
four report pages.

## The dataset

**File:** [`crm_commercial_dataset.xlsx`](./crm_commercial_dataset.xlsx)

Synthetic data (generated with Python/Faker, fully safe to publish — no real
company or customer data) modeling a B2B software vendor selling 5 product lines
across 7 regions. Six related tables:

| Table | What it holds |
|---|---|
| `dim_accounts` | 180 customer companies (industry, region, country, segment) |
| `dim_contacts` | 470 contact people at those companies |
| `dim_sales_reps` | 28 sales reps (team, region, quota) |
| `fact_opportunities` | 551 deals moving through the sales pipeline |
| `fact_activities` | ~3,070 calls/emails/meetings logged against deals |
| `fact_contracts` | ~280 subscription contracts created from won deals |

### How to get / use the data

1. Download `crm_commercial_dataset.xlsx` from this repo
2. Open Power BI Desktop → **Get Data** → **Excel workbook** → select the file
3. Load all 6 sheets
4. Build a `DateTable` (see [Setup](#setup) below) and set up the relationships
   described in each page's section

## Setup

```dax
DateTable = CALENDAR(DATE(2024,1,1), DATE(2026,6,30))
```
Add columns `Year`, `Month Label` (`FORMAT([Date],"MMM YYYY")`), and `MonthSort`
(`YEAR([Date])*100+MONTH([Date])`) — sort `Month Label` by `MonthSort`.

**Key relationships:**
- `dim_accounts[account_id]` → `fact_opportunities[account_id]`
- `dim_sales_reps[rep_id]` → `fact_opportunities[owner_rep_id]`
- `fact_opportunities[opp_id]` → `fact_activities[opp_id]`
- `fact_opportunities[opp_id]` → `fact_contracts[opp_id]`
- `dim_accounts[account_id]` → `fact_contracts[account_id]`
- `DateTable[Date]` → `fact_opportunities[created_date]` (active)
- `DateTable[Date]` → `fact_opportunities[actual_close_date]` (inactive — activated
  via `USERELATIONSHIP` in close-date measures)

---

## Page 1 — Executive Overview

![Executive Overview](screenshots/01-executive-overview.png)
<!-- Replace the path above with your uploaded screenshot -->

High-level snapshot of commercial health for leadership.

| Element | Meaning |
|---|---|
| **Open Pipeline Value** | Total value of deals currently in progress (Prospecting → Negotiation), excludes Won/Lost |
| **Open Pipeline Count** | Number of deals currently in progress |
| **Win Rate** | Share of *closed* deals (Won + Lost) that were won |
| **Avg Deal Size** | Average value of a Closed-Won deal |
| **Avg Sales Cycle** | Average days from deal creation to close, Closed-Won only |
| **Revenue & Pipeline Trend** | Deals created vs. closed-won revenue by month (dual date-relationship combo chart) |
| **Revenue by Product Line** | Which of the 5 products drives the most closed-won revenue |
| **Revenue by Region** (map) | Closed-won revenue plotted by customer country, grouped into 7 commercial regions |

---

## Page 2 — Pipeline & Forecast

![Pipeline & Forecast](screenshots/02-pipeline-forecast.png)
<!-- Replace the path above with your uploaded screenshot -->

Where deals sit right now, and what the pipeline is actually worth once
probability is factored in.

| Element | Meaning |
|---|---|
| **Funnel (count/value by stage)** | Snapshot of open deals by stage — not a cohort funnel, so counts don't strictly decrease stage over stage |
| **Stacked bar — pipeline by team** | Which sales team (Enterprise / Mid-Market / SMB / Partner) holds how much open pipeline, broken down by stage |
| **Opportunities closing this quarter** | Open deals with an expected close date inside the current quarter — the "what needs attention now" list |
| **Weighted Forecast** | Open pipeline value adjusted by a probability-per-stage assumption (10%/25%/50%/75%), giving a more realistic revenue expectation than raw pipeline value |

---

## Page 3 — Win/Loss, Rep Performance & Retention

![Win/Loss, Rep Performance & Retention](screenshots/03-winloss-retention.png)
<!-- Replace the path above with your uploaded screenshot -->

Combines two related questions on one page: *are we winning, and are we keeping
what we win?*

**Win/Loss & Rep Performance**

| Element | Meaning |
|---|---|
| **Win Rate Trend** | Monthly win rate — how consistently the team converts closed deals |
| **Win Rate by Lead Source** | Which acquisition channel (referral, inbound, outbound...) converts best |
| **Rep Leaderboard** | Each rep's quota, closed revenue, quota attainment %, and win rate |
| **Loss Reasons** (pie) | Why lost deals were lost — no single dominant cause in this dataset |

**Retention & Expansion**

| Element | Meaning |
|---|---|
| **Active ARR** | Annual Recurring Revenue currently live across all active/at-risk contracts |
| **Renewal Rate** | Share of ended contracts that renewed (vs. churned/downgraded) |
| **Churn Rate** | Share of ended contracts that were lost entirely |
| **At-Risk ARR** | ARR sitting in contracts flagged "At Risk" of non-renewal |
| **Contracts by Status** | Count of contracts in each lifecycle state |
| **ARR Trend** | Active ARR as of each month-end — a point-in-time balance, not a monthly sum |
| **Renewal Risk table** | Contracts expiring in the next 90 days, sorted by urgency, for proactive account management |

---

## Page 4 — Recommendations

![Recommendations](screenshots/04-recommendations.png)
<!-- Replace the path above with your uploaded screenshot -->

Narrative takeaways and prioritized next steps derived from the pages above —
insight cards, an impact-vs-effort matrix for proposed initiatives, and a
priority action list.

---

## Key DAX measures

A selection of the more interesting ones (full list spread across the pages above):

```dax
Weighted Forecast =
SUMX(
    FILTER(fact_opportunities, fact_opportunities[stage] IN
        {"Prospecting","Qualification","Proposal","Negotiation"}),
    fact_opportunities[amount_eur] * [Stage Probability]
)

Active ARR at Month End =
CALCULATE(
    SUM(fact_contracts[arr_eur]),
    FILTER(ALL(fact_contracts),
        fact_contracts[start_date] <= MAX(DateTable[Date]) &&
        fact_contracts[end_date] > MAX(DateTable[Date])
    )
)

Win Rate (by Close Date) =
VAR Won = CALCULATE(COUNTROWS(fact_opportunities),
    USERELATIONSHIP(DateTable[Date], fact_opportunities[actual_close_date]),
    fact_opportunities[stage]="Closed Won")
VAR Closed = CALCULATE(COUNTROWS(fact_opportunities),
    USERELATIONSHIP(DateTable[Date], fact_opportunities[actual_close_date]),
    fact_opportunities[stage] IN {"Closed Won","Closed Lost"})
RETURN DIVIDE(Won, Closed)
```

## Tools used

- **Power BI Desktop** — data modeling, DAX, report design
- **Python (pandas, Faker)** — synthetic dataset generation

## Disclaimer

All company names, contact names, and figures are synthetically generated and do
not represent any real business, customer, or transaction.
