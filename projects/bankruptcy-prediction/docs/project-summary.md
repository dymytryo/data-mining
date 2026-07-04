# Project Summary

## Context

This project evaluated whether financial ratios could be used to classify firms as healthy or bankrupt. The work compared model performance across several classification methods and tested whether reducing variables improved validation accuracy.

## Portfolio Framing

The public version highlights the data mining value:

- Translating financial ratios into predictive model inputs
- Comparing logistic regression, discriminant analysis, and K-nearest neighbors
- Using validation confusion matrices to compare model performance
- Testing dimension reduction to reduce noisy variables
- Interpreting predictor importance in financial terms

## Data

The source workbook contained labeled firm outcomes and 24 financial ratios. The public portfolio excludes the raw workbook and generated model tabs, keeping only cleaned summary artifacts.

## Interpretation

The all-variable model comparison showed discriminant analysis performing best among the initial models. Feature reduction changed model behavior: top-three ratios alone did not improve accuracy, while broader reduced-ratio models reached stronger validation results.

The strongest individual exploratory signals were `R9`, `R17`, and `R23`, which represent liquidity, earnings/depreciation relative to assets, and operating working capital relative to assets.

## Tooling Note

The original classroom analysis used spreadsheet-based data mining output. The portfolio version does not emphasize the tool because the enduring value is the classification workflow, validation reasoning, financial-ratio interpretation, and dimension-reduction tradeoff analysis.
