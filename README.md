# Dev Kandala

**Dev is a consultant and project manager. He finds what is slowing a business, runs the fix, and proves it with data. As a self-taught UX/UI designer, he designs the tools too.**

Dallas, TX · Open to relocation within the US · [devnathkandala10@gmail.com](mailto:devnathkandala10@gmail.com)

## Renewable energy

- **[Fleet-generation-analytics](https://github.com/Devk-stack/Fleet-generation-analytics):** where a 50-plant solar and wind fleet loses energy and revenue; 5.1M rows of SCADA data (simulated data).
- **[solar-om-triage-agent](https://github.com/Devk-stack/solar-om-triage-agent):** an LLM agent that triages solar underperformance, quantifies revenue at risk and drafts work orders (synthetic data).
- **[Solar-portfolio-DCF](https://github.com/Devk-stack/Solar-portfolio-DCF):** with a $1.6B budget, funds 7 of 12 solar projects for $185M NPV at a 9.2% IRR vs a 7.5% hurdle (simulated data).
- **[Solar-OM-analytics](https://github.com/Devk-stack/Solar-OM-analytics):** where a 12-site solar fleet's maintenance budget goes; 500k work orders (simulated data).

## Profile

- **Focus:** Consulting and project management, PMO, commercial and data analytics (first); self-taught UX/UI design (second): [design portfolio](https://devk-stack.github.io/uiux-portfolio/) with 5 case studies
- **Education:** M.Sc. Engineering/Industrial Management, University of Texas at Arlington (2026, with distinction)
- **Core skills:** schedules, earned value and budget-vs-plan; Python, SQL, forecasting, optimization and operations research, financial modeling (DCF, Monte Carlo), Excel and VBA, Power BI, Tableau-ready data

## Experience

- **Accenture, Associate (2020 to 2022).** Built patient-based forecasts, KPI dashboards and launch scorecards for a $120M+ oncology portfolio; automated reporting with Excel VBA and a Python analytics platform, and led UAT for migrating forecasting to a web platform. Promoted within three years.
- **BRDG Group, Associate, Valuation & Due Diligence (2023).** Built a 5-year DCF for a ~$800M Swedish manufacturer, cross-checked against six listed peers, and supported due diligence on European deals.
- **EDPR North America, PMO Intern (2024).** Supported monthly CapEx budgeting and forecasting, project schedules and asset allocation, with direct exposure to the CEO's office.
- **University of Texas at Arlington, Teaching Assistant (2026).** Operations Research and Systems Engineering; taught and ran lab sessions for 140 students.

## Selected engagements

Each repository opens with an executive summary, a key chart and a link to a live dashboard. Engagements marked *simulated data* use synthetic data, generated to be realistic, and are labelled as such in each repository.

### Commercial and financial analytics

| Engagement | Key finding | Methods | Links |
|---|---|---|---|
| **Where is a 50-plant solar and wind fleet losing money? (simulated data)** | $122M of revenue lost over 2024–2026, up 52% in two years; curtailment drives 51% of lost energy but underperformance drives 44% of lost revenue. 5.1M rows of 15-minute SCADA data. | Python, SQL (DuckDB), Power BI (DAX) | [Repo](https://github.com/Devk-stack/Fleet-generation-analytics) · [Dashboard](https://github.com/Devk-stack/Fleet-generation-analytics/blob/main/dashboard/Fleet_Generation_Dashboard.pdf) |
| **Where is a solar fleet's maintenance budget going? (simulated data)** | $904M of O&M cost over 2024–2026; inverters and transformers are 62% of it. Inverter faults rose ~2.5x at two sites in 2026, and one contractor closes tickets 35% slower. 500k work orders. | Python, SQL (DuckDB), Excel pivots, Power BI | [Repo](https://github.com/Devk-stack/Solar-OM-analytics) · [Dashboard](https://github.com/Devk-stack/Solar-OM-analytics/blob/main/dashboard/Solar_OM_Executive_Dashboard.pdf) |
| **Where is margin leaking? (simulated data)** | Gross margin fell 1.0 pt (about $4.4M a year), almost all in one channel. 3M order lines analysed in about 22 seconds. | SQL, Python, Excel, Tableau-ready | [Repo](https://github.com/Devk-stack/Sales-data-automation-pipeline) · [Dashboard](https://devk-stack.github.io/Sales-data-automation-pipeline/dashboard.html) |
| **Which solar projects deserve capital? (simulated data)** | With a $1.6B budget, fund 7 of 12 projects: $185M NPV at a 9.2% IRR against a 7.5% hurdle. | DCF, Monte Carlo, portfolio optimization | [Repo](https://github.com/Devk-stack/Solar-portfolio-DCF) · [Dashboard](https://devk-stack.github.io/Solar-portfolio-DCF/dashboard.html) |
| **Who is taking share? (simulated data)** | A low-price entrant captured 67% of share gained in two years; 54% of the incumbent's loss sits in 4 of 18 segments. | SQL, Python, price elasticity, HHI | [Repo](https://github.com/Devk-stack/Competitive-analysis-share-shift) · [Dashboard](https://devk-stack.github.io/Competitive-analysis-share-shift/dashboard.html) |
| **Retail demand forecasting and inventory planning** | Better forecasts could cut inventory about 19% at the same fill rate by correcting an 11% under-forecast of the holiday ramp. | Python, LightGBM, simulation | [Repo](https://github.com/devk-stack/retail-demand-forecasting) · [Dashboard](https://retail-demand-forecasting-x8vcy875ekpzzkqop9mptp.streamlit.app) |

### Program and portfolio management

| Engagement | Key finding | Methods | Links |
|---|---|---|---|
| **Which projects are heading over budget? (simulated data)** | The portfolio is heading $21.5M (5%) over budget, driven by 3 of 6 projects. One run combines SAP and department cost files, removes duplicates and builds the forecast and dashboard; 700k rows took about 33 seconds. | Python (pandas), Excel, Power BI | [Repo](https://github.com/Devk-stack/pmo-cost-tool) · [Dashboard](https://github.com/Devk-stack/pmo-cost-tool/blob/main/docs/PMO_Executive_Dashboard.pdf) |
| **PMO portfolio health (simulated data)** | 52 of 200 projects are red; forecast overrun is $64.4M (5.8% of budget). | Earned value, early-warning model | [Repo](https://github.com/Devk-stack/PMO-portfolio-health) · [Dashboard](https://devk-stack.github.io/PMO-portfolio-health/dashboard.html) |
| **Clinical-trial operations (simulated data)** | Enrollment is 191 patients behind plan at month 14; the best recovery scenario still finishes about 2 months late. | Simulation, SQL | [Repo](https://github.com/Devk-stack/Clinical-trial-operations) · [Dashboard](https://devk-stack.github.io/Clinical-trial-operations/dashboard.html) |
| **Automated monthly executive reporting** | One command produces a board deck, Excel workbook and summary for any month. | Python, python-pptx, DuckDB | [Repo](https://github.com/Devk-stack/Automated-monthly-reporting) · [Dashboard](https://devk-stack.github.io/Automated-monthly-reporting/dashboard.html) |
| **AI use-case prioritization (illustrative)** | The top five of 12 use cases carry about $60M of expected 3-year net value for $11.8M of build cost. | 10,000-scenario Monte Carlo | [Repo](https://github.com/Devk-stack/AI-use-case-prioritization) · [Dashboard](https://devk-stack.github.io/AI-use-case-prioritization/dashboard.html) |

### Healthcare and public-sector analytics

| Engagement | Key finding | Methods | Links |
|---|---|---|---|
| **AI-assisted cancer-screening triage** | A cost-based alert threshold catches 211 of 212 cancers with 50 false alarms (AUC 0.995). | Python, scikit-learn, SQL | [Repo](https://github.com/Devk-stack/AI-cancer-screening-triage) · [Dashboard](https://devk-stack.github.io/AI-cancer-screening-triage/dashboard.html) |
| **Diabetes risk tiers** | Contacting the top 30% by risk reaches 59% of cases. | Risk model, SQL, Excel pivots | [Repo](https://github.com/Devk-stack/Diabetes-risk-tiers) · [Dashboard](https://devk-stack.github.io/Diabetes-risk-tiers/dashboard.html) |
| **Patient survival analysis** | Median survival is 428 days for fully active patients versus 201 for limited ones; each step down in function raises risk about 1.7x. | Kaplan-Meier, Cox model | [Repo](https://github.com/Devk-stack/Patient-survival) · [Dashboard](https://devk-stack.github.io/Patient-survival/dashboard.html) |
| **COVID-19 hospital strain** | Admissions followed case counts by about 9 days; vaccination halved hospital burden per case. | Python, SQL, Excel pivots | [Repo](https://github.com/Devk-stack/COVID-hospital-strain) · [Dashboard](https://devk-stack.github.io/COVID-hospital-strain/dashboard.html) |
| **COVID-19 vaccine rollout and supplier mix** | Two mRNA makers supplied 87% of 3.5B doses; national income set the pace of rollout. | Clustering, driver model | [Repo](https://github.com/Devk-stack/COVID-vaccine-rollout) · [Dashboard](https://devk-stack.github.io/COVID-vaccine-rollout/dashboard.html) |
| **US health spending versus outcomes** | The US spent 2.1x the peer average per person with 3.6 fewer years of life expectancy (2019). | Regression, SQL, Excel pivots | [Repo](https://github.com/Devk-stack/Health-spending-vs-outcomes) · [Dashboard](https://devk-stack.github.io/Health-spending-vs-outcomes/dashboard.html) |

## Contact

[devnathkandala10@gmail.com](mailto:devnathkandala10@gmail.com)
