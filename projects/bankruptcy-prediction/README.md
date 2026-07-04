# Bankruptcy Prediction

Portfolio project applying classification methods to corporate bankruptcy prediction using financial ratios.

## Project Focus

The case evaluated whether financial ratios could distinguish healthy firms from firms at risk of bankruptcy. The analysis compared multiple classification methods and explored whether reducing noisy variables improved validation performance.

The portfolio version focuses on the applied data mining work:

- Evaluating financial ratios as bankruptcy predictors
- Comparing logistic regression, discriminant analysis, and K-nearest neighbors
- Reviewing validation confusion matrices and accuracy
- Testing dimension reduction through variable removal
- Interpreting financial ratios for stakeholder-facing risk assessment

## Method

The dataset contained labeled firm outcomes, where the target variable indicated bankrupt versus healthy firms. The model workflow used a 60/40 training-validation split, with 79 training records and 53 validation records. No separate test partition was used because the dataset was small.

```mermaid
flowchart LR
    A[Financial ratio dataset] --> B[Train-validation split]
    B --> C[Feature screening]
    C --> D[Classification models]
    D --> E[Validation confusion matrices]
    E --> F[Dimension reduction experiments]
    F --> G[Bankruptcy risk interpretation]
```

## Key Result

The initial all-variable comparison showed discriminant analysis outperforming logistic regression and K-nearest neighbors on validation accuracy.

| Scenario | Logistic Regression | Discriminant Analysis | K-nearest Neighbors |
| --- | ---: | ---: | ---: |
| All 24 ratios | 77.36% | 81.13% | 77.36% |
| Top 3 ratios only | 79.25% | 79.25% | 79.25% |
| Reduced 18-ratio model | 83.02% | 83.02% | 84.91% |
| Reduced 15-ratio model | 84.91% | 77.36% | 81.13% |

The strongest individual ratio signals identified during exploratory analysis were:

- `R9`: current assets / current debt
- `R17`: income plus depreciation / assets
- `R23`: working capital from operations / assets

The analysis showed that reducing variables can improve classification performance, but reducing too aggressively can remove useful signal. The strongest portfolio takeaway is the comparison of interpretability, accuracy, and variable-selection tradeoffs.

## Project Contents

- [data/model_performance.csv](data/model_performance.csv) - cleaned validation accuracy summary
- [data/financial_ratio_dictionary.csv](data/financial_ratio_dictionary.csv) - ratio definitions used in the analysis
- [data/feature_selection_notes.csv](data/feature_selection_notes.csv) - key variable-selection observations
- [diagrams/classification_workflow.mmd](diagrams/classification_workflow.mmd) - Mermaid workflow diagram
- [docs/project-summary.md](docs/project-summary.md) - concise project context and portfolio notes

## Skills Demonstrated

- Bankruptcy-risk classification
- Logistic regression, discriminant analysis, and K-nearest neighbors
- Feature screening and dimension reduction
- Confusion matrix interpretation
- Financial-ratio analysis
- Translating model output into business risk insights
- Privacy-conscious portfolio curation

## Publishing Note

The original Word and Excel files are intentionally excluded from the public portfolio because they include classroom-report formatting, generated model tabs, workbook metadata, and source-case details that are not needed for a concise portfolio presentation. This project keeps only the cleaned, derived artifacts needed to explain the work professionally.
