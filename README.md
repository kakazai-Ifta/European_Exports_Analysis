# Europe's Edge

### Where does the world depend on Europe, and how fragile is that dependence?

An interactive report on the export strength of 30 European economies (EU-27, UK, Switzerland, Norway) across **11 strategic industries**, from aircraft to wine, covering **2020–2024**.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![Data](https://img.shields.io/badge/data-UN%20Comtrade-blue)
![Status](https://img.shields.io/badge/status-completed-brightgreen)

> **Live interactive dashboard:** [Open the dashboard](https://kakazai-ifta.github.io/European_Exports_Analysis/)
> 
> **Course:** [Story Telling & Data Analysis, Aix Marseille University] · **Authors:** [Ifta Kakazai, Simrat Khalsa, Dario Marcolin]

---

## Preview

[![Overview](screenshots/Overview_Q1.png)](https://kakazai-ifta.github.io/European_Exports_Analysis/)

*Click the image to open the interactive dashboard.*

## Report pages

### Q1. Where does Europe have a real edge, and is it growing?
![Q1 page 1: Is Europe's edge growing?](screenshots/Q1_Page1.png)
![Q1 page 2: How big, against whom?](screenshots/Q1_Page2.png)

### Q2. Who buys Europe's strengths, and who depends on whom?
![Q2 dashboard 1: Who buys?](screenshots/Q2_Dashboard1.png)
![Q2 page 2: Who depends on Europe?](screenshots/Q2_Page2.png)
![Q2 page 3: How concentrated is demand?](screenshots/Q2_Page3.png)

### Q3. How exposed is Europe to demand shocks?
![Q3 page 1: Shock exposure](screenshots/Q3_Page1.png)
![Q3 page 2: Structural vulnerability](screenshots/Q3_Page2.png)
![Q3 page 3: Trade diversification](screenshots/Q3_Page3.png)

---

## The question

Europe exports high-value goods to the world. This project asks four connected questions:

|#|Question|Pages|
|-|-|-|
|**Q1**|Where is Europe's competitive edge, and is it growing or fading?|Q1 Overview, Q1.1, Q1.2|
|**Q2**|Who buys European exports, and how concentrated is that demand?|Q2 Overview, Q2.1–Q2.3|
|**Q3**|How exposed are European exporters to demand shocks from major buyers, and can diversification offset the losses?|Q3 Overview, Q3.1–Q3.3|

## Industries covered

Aircraft \& Parts · Cars · Chip Making Equipment · Jewellery · Leather · Machine Tools · Medical Instruments · Medicines \& Vaccines · Perfumes \& Cosmetics · Watches · Wine \& Spirits

## Key findings (Q3, 2020–2024)

* Europe's 30 economies sold about **$3.17 trillion** of these goods outside Europe.
* The **USA alone takes $1.12 trillion, or 35%**, far ahead of China ($399 bn, 13%), Japan ($170 bn) and Korea ($127 bn).
* A **20% demand shock from the USA** would put roughly **$225 bn** of exports at risk. That exposure grew from about $37 bn (2020) to $53 bn (2024) as sales to the USA rose.
* **Germany** has the largest absolute exposure to the USA (about $275 bn of exports), mainly through medicines and cars. **Ireland** (about 75% of its non-European exports), Finland and Belgium are the most dependent relative to their size.
* If the USA were lost, the largest existing alternative market is **China**; the **top five alternatives hold about 47.6%** of alternative demand, with **Türkiye** and the **UAE** among the fastest-growing large markets.

*\[Add one or two headline findings each for Q1 and Q2 here.]*

## Report structure

```
Q1  Competitive edge   → revealed comparative advantage (RCA), momentum, competitors
Q2  Buyers             → who buys, who depends, how concentrated (HHI)
Q3  Stress test        → shock loss, structural vulnerability, trade diversification
```

## Methodology

* **Europe-30** = EU-27 + UK + Switzerland + Norway. **External exports** = exports to the world − exports to Europe-30.
* **Buyer dependence** = exports to the selected buyer ÷ total external exports of the selection.
* **Potential export loss** = exports to the shocked buyer × demand shock (default 20%). This is a proportional, gross-exposure estimate.
* **Concentration** is measured with the Herfindahl–Hirschman Index (HHI) and top-5 shares.
* **Alternative markets** exclude the shocked buyer and unallocated aggregates ("Special Categories", "Other Asia, nes", and similar).
* **Revealed comparative advantage (RCA)** = Europe's share of an industry's exports ÷ its share of all exports; momentum is the slope of RCA over time.

### Limitations

Losses are hypothetical and assume proportional demand reductions. They do not model price effects, exchange rates, rerouting capacity or indirect economic effects. Values are in current US dollars, so part of the growth reflects prices. 2025 data is partial and excluded from Q3.

## Data

Bilateral trade data in UN Comtrade format. The full files (≈ 100 MB) are **not** in this repository; see [`data/README.md`](data/README.md) for sources, definitions and how to rebuild them. Small samples are in [`data/sample/`](data/sample).

## Repository structure

```
europes-edge/
├── report/        Power BI report (.pbix)
├── data/          Data notes and small samples (full data not included)
├── powerquery/    Power Query (M) used to load and shape the data
├── dax/           DAX measures and model fixes (TMDL scripts)
└── docs/          Screenshots and presentation material
```

## How to open the report

1. Download `report/Europes\\\_Edge\\\_Final.pbix` and open it in **Power BI Desktop**.
2. The file already contains the data, so it opens and works as is.
3. To refresh from source, rebuild the CSVs (see `data/README.md`) and change the folder in *Transform data → Data source settings*.

## Tech

Power BI Desktop · Power Query (M) · DAX · custom visuals (Ranked Bar Chart, Deneb)

## Team

|Part|Author|
|-|-|
|Q1 – Competitive edge|Dario Marcolin|
|Q2 – Buyer side|Ifta Kakazai|
|Q3 – Stress test|Simrat Khalsa|

## 

## Licence

Report, code and documentation under the [MIT Licence](LICENSE). Underlying data remains subject to its original provider's terms.

