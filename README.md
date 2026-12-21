# Europe's Edge

### Where does the world depend on Europe, and how fragile is that dependence?

Europe's Edge is a data-driven assessment of Europe's position in global trade in high-value goods. Using UN Comtrade bilateral export data for 30 European economies (EU-27, UK, Switzerland, Norway) across **11 strategic industries**, from aircraft to wine, over **2020–2024**, it measures where Europe holds a competitive advantage, who buys and depends on its exports, and how exposed European exporters are if a major buyer cuts demand.

The analysis moves in three steps: **competitive edge** (revealed comparative advantage and its momentum), **buyer dependence** (market shares and concentration, measured with the HHI) and a **stress test** (shock-loss scenarios, structural vulnerability and the scope for trade diversification). It is delivered as an interactive Power BI report with a companion web dashboard.


![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![Data](https://img.shields.io/badge/data-UN%20Comtrade-blue)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

> **Live interactive dashboard:** [Open the dashboard](https://kakazai-ifta.github.io/European_Exports_Analysis/)
>
> **Economic briefing report (PDF):** [Read the report](report/Europes_Edge_Economic_Report.pdf)
>
> **Course:** Story Telling & Data Analysis, Aix-Marseille University
>
> **Authors:** Ifta Kakazai, Simrat Khalsa, Dario Marcolin

---

## Preview

| | | |
|---|---|---|
| ![Q1 Overview](docs/screenshots/Q1_Overview.png) | ![Q1 RQ1](docs/screenshots/Q1-RQ1.png) | ![Q1 RQ2](docs/screenshots/Q1-RQ2.png) |
| **Q1 Overview** | **Q1.1** Is Europe's edge growing? | **Q1.2** Challenges |
| ![Q2 Overview](docs/screenshots/Q2_Overview.png) | ![Q2 RQ1](docs/screenshots/Q2-RQ1.png) | ![Q2 RQ2](docs/screenshots/Q2-RQ2.png) |
| **Q2 Overview** | **Q2.1** Who buys | **Q2.2** Who depends |
| ![Q2 RQ3](docs/screenshots/Q2-RQ3.png) | ![Q3 Overview](docs/screenshots/Q3-Overview.png) | ![Q3 RQ1](docs/screenshots/Q3-RQ1.png) |
| **Q2.3** How concentrated | **Q3 Overview** | **Q3.1** Shock loss |
| ![Q3 RQ2](docs/screenshots/Q3-RQ2.png) | ![Q3 RQ3](docs/screenshots/Q3-RQ3.png) | |
| **Q3.2** Structural vulnerability | **Q3.3** Trade diversification | |

---

## The question

Europe exports high-value goods to the world. This project asks three connected questions:

| # | Question | Pages |
|---|---|---|
| **Q1** | Where is Europe's competitive edge, and is it growing or fading? | Q1 Overview, Q1.1, Q1.2 |
| **Q2** | Who buys European exports, who depends on Europe, and how concentrated is that demand? | Q2 Overview, Q2.1–Q2.3 |
| **Q3** | How exposed are European exporters to demand shocks from major buyers, and can diversification offset the losses? | Q3 Overview, Q3.1–Q3.3 |

## Industries covered

Aircraft & Parts · Cars · Chip Making Equipment · Jewellery · Leather · Machine Tools · Medical Instruments · Medicines & Vaccines · Perfumes & Cosmetics · Watches · Wine & Spirits

## Key findings

**Q1: Europe's edge**

- **Watches and Leather** have a strong and growing edge (RCA above 2.5). Across the five luxury industries the average RCA is 2.54.
- Europe's exports outside Europe in these industries grew **37%** between 2020 and 2024, but Europe's share of world exports slipped **3 percentage points to 29%**. Cars is losing ground.

**Q2: Buyers and dependence**

- The **USA, China and Japan take 53%** of Europe's non-European sales; the USA alone takes 35.8%.
- Buyers get **46%** of their imports in these industries from Europe, most of all Watches (76%), Leather (74%) and Medicines (70%). The biggest buyers (USA 48%, China 52%) have other suppliers, so they need Europe the least.
- **Medicines & Vaccines** is the most concentrated industry (HHI 3,072): the USA alone takes 54% of its sales.

**Q3: Stress test (2020–2024)**

- Europe's 30 economies sold about **$3.17 trillion** of these goods outside Europe.
- The **USA alone takes $1.12 trillion, or 35%**, far ahead of China ($399 bn, 13%), Japan ($170 bn) and Korea ($127 bn).
- A **20% demand shock from the USA** would put roughly **$225 bn** of exports at risk. That exposure grew from about $37 bn (2020) to $53 bn (2024) as sales to the USA rose.
- **Germany** has the largest absolute exposure to the USA (about $275 bn of exports), mainly through medicines and cars. **Ireland** (about 75% of its non-European exports), Finland and Belgium are the most dependent relative to their size.
- If the USA were lost, the largest existing alternative market is **China**; the **top five alternatives hold about 47.6%** of alternative demand, with **Türkiye** and the **UAE** among the fastest-growing large markets.

## Report structure

```
Q1  Competitive edge   → revealed comparative advantage (RCA), momentum, competitors
Q2  Buyers             → who buys, who depends, how concentrated (HHI)
Q3  Stress test        → shock loss, structural vulnerability, trade diversification
```

## Methodology

- **Europe-30** = EU-27 + UK + Switzerland + Norway. **External exports** = exports to the world − exports to Europe-30.
- **Revealed comparative advantage (RCA)** = Europe's share of an industry's exports ÷ its share of all exports; momentum is the slope of RCA over time.
- **Concentration** is measured with the Herfindahl–Hirschman Index (HHI = sum of squared buyer shares × 10,000) and top-5 shares.
- **Buyer dependence** = exports to the selected buyer ÷ total external exports of the selection.
- **Potential export loss** = exports to the shocked buyer × demand shock (default 20%). This is a proportional, gross-exposure estimate.
- **Alternative markets** exclude the shocked buyer and unallocated aggregates ("Special Categories", "Other Asia, nes", and similar).

### Limitations

Losses are hypothetical and assume proportional demand reductions. They do not model price effects, exchange rates, rerouting capacity or indirect economic effects. Values are in current US dollars, so part of the growth reflects prices. 2025 data is partial and excluded from Q1 and Q3.

## Data

Bilateral trade data in UN Comtrade format. The full files (≈ 100 MB) are **not** in this repository; see [`data/README.md`](data/README.md) for sources, definitions and how to rebuild them. Small samples are in [`data/sample/`](data/sample).

## Repository structure

```
European_Exports_Analysis/
├── index.html                      Live interactive dashboard (GitHub Pages)
├── index_powerbi.html              Power BI-style dashboard (same pages and charts as the .pbix)
├── index_old_ui.html               Earlier version of the dashboard
├── screenshots/                    Screenshots of every report page
├── report/                         Power BI report (.pbix) and economic briefing report (PDF)
├── data/                           Data notes and small samples (full data not included)
├── powerquery/                     Power Query (M) used to load and shape the data
└── dax/                            DAX measures and model fixes (TMDL scripts)
```

## How to open the report

1. Open the [live dashboard](https://kakazai-ifta.github.io/European_Exports_Analysis/) in any browser, or
2. Download `report/Europes_Edge_DataAnalysis.pbix` and open it in **Power BI Desktop**. The file already contains the data, so it opens and works as is.
3. To refresh from source, rebuild the CSVs (see `data/README.md`) and change the folder in *Transform data → Data source settings*.

## Tech

Power BI Desktop · Power Query (M) · DAX · custom visual (Deneb) · HTML, CSS and JavaScript for the web dashboard

## Team

| Part | Author |
|---|---|
| Q1 – Competitive edge | Dario Marcolin |
| Q2 – Buyer side | Ifta Kakazai |
| Q3 – Stress test | Simrat Khalsa |

## Licence

Report, code and documentation under the [MIT Licence](LICENSE). Underlying data remains subject to its original provider's terms.
