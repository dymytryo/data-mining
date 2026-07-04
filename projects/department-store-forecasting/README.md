# Department Store Forecasting

Portfolio project applying time-series forecasting and event-impact analysis to department store sales.

## Project Focus

Carlson Department Store suffered hurricane damage on August 31, 2003 and was closed from September through December 2003. The analysis estimated what the store would likely have sold without the hurricane and whether broader countywide sales showed storm-related uplift during the same period.

The portfolio version focuses on the applied forecasting work:

- Organizing monthly sales history from September 1999 through August 2003
- Building trend-based sales forecasts
- Adjusting forecasts for seasonal sales patterns
- Comparing store-level forecasts with countywide department store activity
- Estimating the impact of an external disruption on expected sales

## Method

The analysis combined linear trend modeling, seasonal adjustment, and external-event comparison. Carlson's historical sales were used to estimate expected September-December 2003 sales without the hurricane. Countywide department store sales were used as a broader market signal to estimate whether post-storm sales activity increased across the region.

```mermaid
flowchart LR
    A[Historical monthly sales] --> B[Trend analysis]
    B --> C[Seasonal adjustment]
    C --> D[No-hurricane sales forecast]
    D --> E[Countywide actual-vs-forecast comparison]
    E --> F[Storm impact estimate]
```

## Key Result

The forecast estimated Carlson would have generated 12.35 in source-workbook sales units from September through December 2003 without the hurricane, or 32.0 for full-year 2003.

Countywide department store sales were forecast at 718.3 for full-year 2003 without the hurricane, compared with actual sales of 802.8. That implied a 10.53% estimated storm-related uplift in broader market activity. Applying that uplift to Carlson's forecasted September-December sales produced an estimated adjustment of 1.30.

| Metric | Value |
| --- | ---: |
| Carlson September-December 2003 no-hurricane forecast | 12.35 |
| Carlson full-year 2003 no-hurricane forecast | 32.00 |
| County full-year 2003 no-hurricane forecast | 718.28 |
| County full-year 2003 actual sales | 802.80 |
| Estimated county storm-related uplift | 10.53% |
| Estimated Carlson lost-sales adjustment | 1.30 |

## Project Contents

- [data/historical_sales.csv](data/historical_sales.csv) - cleaned monthly sales history for Carlson and countywide department stores
- [data/forecast_monthly_detail.csv](data/forecast_monthly_detail.csv) - September-December 2003 forecast detail
- [data/impact_summary.csv](data/impact_summary.csv) - extracted forecast and impact metrics
- [diagrams/forecasting_workflow.mmd](diagrams/forecasting_workflow.mmd) - Mermaid workflow diagram
- [docs/project-summary.md](docs/project-summary.md) - concise project context and portfolio notes

## Skills Demonstrated

- Time-series forecasting
- Trend analysis
- Seasonal adjustment
- External-event impact estimation
- Data cleaning from spreadsheet-based source material
- Translating model output into business recommendations
- Privacy-conscious portfolio curation

## Publishing Note

The original Excel workbook is intentionally excluded from the public portfolio because it includes workbook metadata, embedded charts, and classroom-style modeling sheets that are not needed for a concise portfolio presentation. This project keeps only the cleaned, derived artifacts needed to explain the analysis professionally.
