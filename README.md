# Data Mining Portfolio

Small, focused data mining projects that demonstrate analytical modeling, feature preparation, interpretable metrics, and stakeholder-facing recommendations.

This repository is intentionally organized as a portfolio collection, not as an installable package. Each project should stand alone with a concise README, cleaned shareable data artifacts, and enough context to explain the analytical decision-making.

## Projects

| Project | Techniques | Portfolio Signal |
| --- | --- | --- |
| [Bankruptcy Prediction](projects/bankruptcy-prediction) | Logistic regression, discriminant analysis, KNN, feature reduction | Classification modeling, financial-ratio analysis, model validation |
| [Department Store Forecasting](projects/department-store-forecasting) | Trend analysis, seasonal adjustment, event-impact estimation | Time-series forecasting, external shock analysis, business recommendations |
| [Higher Education Association Rules](projects/higher-education-association-rules) | Association rule mining, collaborative filtering framing, support/confidence/lift | Educational data mining, recommender-system thinking, interpretable analytics |

## Repository Pattern

Each project should keep a simple structure:

```text
projects/<project-name>/
├── README.md
├── data/
├── diagrams/
└── docs/
```

Use `data/` only for cleaned, shareable artifacts. Keep raw Office exports, classroom reports, tool-generated model internals, and files with personal metadata out of the public repo.

## Future Project Ideas

- Collaborative filtering recommendation examples
- Market-basket style association rules
- Clustering and segmentation case studies
- Classification examples with interpretable model metrics
- Anomaly detection examples for operations or data quality
