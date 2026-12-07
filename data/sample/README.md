# Data

The full datasets are **not stored in this repository** (the main file is ~86 MB, close to GitHub's 100 MB hard limit, and the data belongs to its original provider). Small random samples are in `sample/` so you can see the structure.

## Source
Bilateral trade flows in UN Comtrade format (reporter, partner, HS commodity code, value in USD). Please confirm the exact download date and terms at <https://comtradeplus.un.org> before redistributing the raw data.

## Files (as loaded by `powerquery/load_queries.txt`)

| File | Rows | Description |
|---|---|---|
| `FactsTable.csv` | 338,361 | Exports of the 11 industries from the 30 European exporters to every partner, 2020–2025. One row per exporter, partner, year and HS code. |
| `World_Exports.csv` | 17,226 | Exports to the world for the same HS codes from a panel of 143 reporting countries, ≤ 2024. Used for competitor and share analysis. |
| `Europe_Total.csv` | 31,993 | Total (all-goods) exports of the European exporters by partner, 2020–2024. Used as the denominator for revealed comparative advantage. |
| `Fact_Imports.csv` | 161,020 | Imports of the 11 industries by buyer and supplier. Used for the buyer-side dependency ratios. |

## Key columns
`period` year · `reporterCode / reporterISO / reporterDesc` exporting country · `partnerCode / partnerISO / partnerDesc` destination (`0 / W00 / World` = world total) · `cmdCode` HS product code · `primaryValue` trade value in USD · `Industry` one of 11 industries.

## Definitions
- **Europe-30** = EU-27 + United Kingdom + Switzerland + Norway.
- **External (extra-European) exports** = exports to the world minus exports to Europe-30 partners.
- 2025 is partial, so the Q1 and Q3 analyses cover 2020–2024.

## Rebuilding the full data
Download the exports for the 11 industries (HS codes listed in the report's methodology) from UN Comtrade, then follow `powerquery/load_queries.txt`, which combines the files and applies the panel and year filters. Place the resulting CSVs in a local folder and point the Power Query sources to it.
