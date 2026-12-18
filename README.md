# Client Revenue Executive Summary

Every client's monthly recurring revenue on one wall, with the events that moved it and the open decisions ranked by the money on them.

<p align="center">
  <a href="https://athar-karim.github.io/executive-summary/"><img src="https://img.shields.io/badge/Live%20Demo-Open%20in%20browser-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F766E?style=for-the-badge" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Data-Synthetic-115E59?style=for-the-badge" alt="Data: Synthetic">
  <img src="https://img.shields.io/badge/JavaScript-No%20dependencies-134E4A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript, no dependencies">
  <img src="https://img.shields.io/badge/FP%26A-Portfolio-0F766E?style=for-the-badge" alt="Portfolio area: FP&A">
</p>

<p align="center">
  <a href="https://athar-karim.github.io/executive-summary/"><img src="https://athar-karim.github.io/img/executive-summary.png" alt="Client Revenue Executive Summary live demo preview" width="100%"></a>
</p>
<p align="center">
  <b><a href="https://athar-karim.github.io/executive-summary/">Try the Live Demo →</a></b><br>
  <sub>Runs in your browser on synthetic data · no install needed</sub>
</p>

## Why This Exists

Leadership revenue packs usually show totals and a handful of variances, so the question "what happened to this client, and what do we need to decide?" means digging through separate trackers. This summary puts every client's recurring revenue on one page, attaches the events that moved each line, and ranks the open decisions by money at stake so the meeting starts with what matters.

## What It Covers

| Module | What It Shows |
| --- | --- |
| **Decisions With the Most Money on Them** | Open decisions across all clients, ranked by the recurring revenue at stake. |
| **Biggest Changes** | The largest FY27 against FY26 monthly recurring revenue movements. |
| **Decisions That Apply to All Clients** | Portfolio-wide calls that are not tied to one account. |
| **Client Wall** | Every client's MRR line with a status chip, searchable by client name or owner. |
| **Client Detail** | What moved the line (the event trail) and the decisions waiting on you for that client. |

**Screens in the Demo:** Executive Summary · Client Detail · About This Demo

## KPIs Covered

| KPI | What It Measures |
| --- | --- |
| **Recurring Revenue at Stake** | Open decisions across all clients ranked by the recurring revenue at stake. |
| **FY27 vs FY26 Monthly Recurring Revenue Change** | The largest monthly recurring revenue movements between FY27 and FY26. |
| **Client MRR and Status** | Every client's monthly recurring revenue line with a status chip. |
| **Portfolio-Wide Decisions** | Calls that apply to all clients rather than to one account. |

## How It Works

```text
executive-summary/
├── index.html         # the demo: calculation logic, charts and interface (loads data.json)
├── data.json          # synthetic client, event and decision data loaded by index.html
├── docs/
│   └── methodology.md # decision supported, walkthrough, data limits and technical notes
├── README.md          # this file
└── LICENSE            # MIT licence
```

- **Small and self-contained.** `index.html` holds the logic, charts and interface, and loads its synthetic dataset from `data.json` in the same folder with `fetch()`. There are no packages or build tools.
- **Recalculates in the browser.** Changing an input or filter re-runs the logic on the page, so the method is open to inspection.
- **Built-in explanations.** The demo explains its inputs, rules and how to read each result, and flags exceptions for review. See [docs/methodology.md](docs/methodology.md) for the decision it supports, a walkthrough and its limits.
- **Only external request:** the Google Fonts stylesheet. No data is sent anywhere, and any browser storage stays local to your browser.

## Running Locally

```bash
git clone https://github.com/athar-karim/executive-summary.git
cd executive-summary
```

The demo loads `data.json` with `fetch()`, so serve the folder over HTTP rather than opening the file directly (browsers block `fetch()` from `file://` pages):

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

There is no install or build step. Keep `data.json` beside `index.html`.

## Data, Methodology, and Attribution

- **Synthetic data only.** Every figure is synthetic sample data generated for this demo. The companies, clients, people and amounts are invented, and nothing describes a real employer or real results.
- **How it was built.** My idea and method; an AI coding assistant helped execute, and I refined the result against the checks.
- **Methodology.** The decision this demo supports, a short walkthrough, data limits and technical notes are in [docs/methodology.md](docs/methodology.md).
- **Licence.** MIT. You can use and adapt this freely; please keep the copyright notice, which credits Athar Karim. See [LICENSE](LICENSE).

## More Systems by Athar Karim

| Repository | System | Live Demo |
| --- | --- | --- |
| [revenue-forecasting-engine](https://github.com/athar-karim/revenue-forecasting-engine) | Line-Level Revenue Forecaster | [Open](https://athar-karim.github.io/forecasting-engine/) |
| [revenue-flash-dashboard](https://github.com/athar-karim/revenue-flash-dashboard) | Monthly Revenue Flash | [Open](https://athar-karim.github.io/revenue-flash/) |
| [order-to-billing-revenue-assurance](https://github.com/athar-karim/order-to-billing-revenue-assurance) | Order to Billing Revenue Assurance Check | [Open](https://athar-karim.github.io/order-to-billing-check/) |
| [compensation-review-model](https://github.com/athar-karim/compensation-review-model) | Compensation Review Model (Hand-Built in Excel) | [Open](https://athar-karim.github.io/compensation-review/) |
| [workforce-analytics-dashboard](https://github.com/athar-karim/workforce-analytics-dashboard) | Workforce and Engagement Dashboard (Hand-Built in Excel) | [Open](https://athar-karim.github.io/workforce-dashboard/) |
| [acquisition-payback](https://github.com/athar-karim/acquisition-payback) | Acquisition Cost and Payback by Cohort | [Open](https://athar-karim.github.io/acquisition-payback/) |
| [attrition-cost](https://github.com/athar-karim/attrition-cost) | Attrition and Replacement Cost (Hand-Built in Excel) | [Open](https://athar-karim.github.io/attrition-cost/) |
| [benefits-toolkit](https://github.com/athar-karim/benefits-toolkit) | Benefits Design Toolkit (Hand-Built in Excel) | [Open](https://athar-karim.github.io/benefits-toolkit/) |
| [billing-code-and-uptake-map](https://github.com/athar-karim/billing-code-and-uptake-map) | Billing Code Tree and Uptake Map | [Open](https://athar-karim.github.io/billing-code-and-uptake-map/) |
| [c-steam-delegation](https://github.com/athar-karim/c-steam-delegation) | C-STEAM Task Delegation Kit | [Open](https://athar-karim.github.io/c-steam-delegation/) |
| [decision-split](https://github.com/athar-karim/decision-split) | Decision Split for Reports | [Open](https://athar-karim.github.io/decision-split/) |
| [forecast-accuracy-scorecard](https://github.com/athar-karim/forecast-accuracy-scorecard) | Forecast Accuracy Scorecard | [Open](https://athar-karim.github.io/forecast-accuracy-scorecard/) |
| [invoice-variance-commentary](https://github.com/athar-karim/invoice-variance-commentary) | Invoice Variance Commentary | [Open](https://athar-karim.github.io/invoice-variance-commentary/) |
| [key-person-capacity](https://github.com/athar-karim/key-person-capacity) | Key-Person Capacity Check | [Open](https://athar-karim.github.io/key-person-capacity/) |
| [managed-services-revenue-check](https://github.com/athar-karim/managed-services-revenue-check) | Managed-Services Revenue Check | [Open](https://athar-karim.github.io/managed-services-revenue-check/) |
| [nine-box-talent-grid](https://github.com/athar-karim/nine-box-talent-grid) | Nine-Box Talent Grid with Budget Weights | [Open](https://athar-karim.github.io/nine-box-talent-grid/) |
| [position-priority-score](https://github.com/athar-karim/position-priority-score) | Position Priority Score | [Open](https://athar-karim.github.io/position-priority-score/) |
| [price-increase-impact](https://github.com/athar-karim/price-increase-impact) | Price-Increase Impact and Letter Campaign | [Open](https://athar-karim.github.io/price-increase-impact/) |
| [problem-register](https://github.com/athar-karim/problem-register) | Problem Register | [Open](https://athar-karim.github.io/problem-register/) |
| [revenue-ambition-bridge](https://github.com/athar-karim/revenue-ambition-bridge) | Revenue Ambition Planner | [Open](https://athar-karim.github.io/revenue-ambition-bridge/) |
| [task-board](https://github.com/athar-karim/task-board) | Month-End Task Board | [Open](https://athar-karim.github.io/task-board/) |
| [athar-karim.github.io](https://github.com/athar-karim/athar-karim.github.io) | Source for the Portfolio Site and All Live Browser Demos | [Open](https://athar-karim.github.io/) |

**Full Portfolio:** [athar-karim.github.io](https://athar-karim.github.io/) (26 systems) · [CV (PDF)](https://athar-karim.github.io/Athar-Karim-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/athar-karim/) · [GitHub Profile](https://github.com/athar-karim)
