# Predictive Modelling in R: HDB Resale Prices

What drives Singapore HDB resale prices, and which model predicts them best?

Using a curated dataset of **6,000 HDB resale transactions from 2021**, this project identifies the key determinants of resale prices and compares several predictive models on a held-out test set.

## Approach

- **Exploratory analysis:** correlations and single-variable regressions for floor area, floor level, remaining lease, and distance to the CBD, MRT stations, schools, hospitals and other amenities.
- **Models compared (test-set RMSE):**
  - Multiple linear regression, with all predictors and with selected subsets
  - K-nearest neighbours regression, with k chosen by cross-validation and different kernels
  - Regression trees, pruned with cross-validation (`rpart`, `tree`)
  - Principal component regression
- **Key drivers:** remaining lease, floor area, floor level, whether the estate is mature, and distance to the CBD and the nearest MRT station.

## Files

| File | Contents |
|---|---|
| `Predictive Modelling Code.R` | Full analysis and modelling code |
| `HDB Dataset 2021.xlsx` | Dataset used |
| `Project Report - HDB Resale Prices.docx` | Written report with findings |

## Tools

R · caret · kknn · rpart · tree · pls · ggplot2
