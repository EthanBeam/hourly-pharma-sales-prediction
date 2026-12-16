# Hourly Pharmacy Sales Prediction

How well can hourly sales of a pharmacy's best-selling product category be predicted with basic models? This project explores hourly sales data for eight categories of pharmaceutical products and compares several regression approaches on predicting the top seller (N02BE).

Semester project for Introduction to Data Science.

**See the full analysis:** [hourly_pharma_sales_prediction.ipynb](hourly_pharma_sales_prediction.ipynb)

## Contents

- [Key finding](#key-finding)
- [Approach](#approach)
- [Results](#results)
- [Data](#data)
- [How to run](#how-to-run)
- [Repository contents](#repository-contents)
- [Limitations and next steps](#limitations-and-next-steps)
- [Acknowledgements](#acknowledgements)

## Key finding

Time alone explained essentially none of the variation in hourly sales: every model that used only hours since the start performed no better than predicting the average (R² ≤ 0). The only model that did better used other products' same-hour sales (R² ≈ 0.14), which points to hour-of-day and day-of-week features as the logical next step.

## Approach

- **Data:** hourly sales counts for eight product categories from a single pharmacy (about 6 years).
- **Cleaning:** parsed timestamps, dropped the incomplete final day, created a "hours since start" feature.
- **EDA:** sales by hour and weekday, product totals, and product correlations.
- **Target:** N02BE, which makes up roughly half of all units sold.
- **Split:** chronological. The first 80% of the timeline is used for training and the last 20% for testing.
- **Models compared** (all predicting N02BE):
  1. Mean baseline
  2. Decision tree (depth 3)
  3. Decision tree (depth 6)
  4. Linear regression (scikit-learn)
  5. Linear regression via manual gradient descent
  6. PCA + linear regression (using other products' same-hour sales)

## Results

Test set (final 20% of the timeline):

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| Mean baseline | 1.602 | 2.472 | -0.0002 |
| Decision tree (depth 3) | 1.459 | 2.503 | -0.0254 |
| Decision tree (depth 6) | 1.454 | 2.507 | -0.0284 |
| Linear regression (scikit-learn) | 1.604 | 2.472 | -0.0002 |
| Linear regression (gradient descent) | 1.604 | 2.472 | -0.0002 |
| PCA + linear regression | 1.389 | 2.294 | 0.1384 |

The models that use only time did not beat the mean baseline on RMSE or R². The linear regressions essentially match it, because their fitted trend is nearly flat, and the trees score slightly worse (negative R²). The trees do have a lower MAE than the baseline, but their RMSE is higher, which suggests they predict typical hours better while missing large sales spikes by more. Gradient descent matches scikit-learn to four decimals, which confirms the implementation. PCA regression is the only model that clearly beats the baseline (R² ≈ 0.14), but it uses other products' sales from the same hour, so it shows association rather than forecasting ability.

## Data

This project uses the "Pharma Sales Data" dataset by Milan Zdravković, available at https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data/ and licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). The data file is used unmodified; all cleaning is done in the notebook. This project is not endorsed by the dataset's author.

The data file is not included in this repository. Download `saleshourly.csv` from Kaggle and place it in the `data/` folder.

## How to run

1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Download `saleshourly.csv` into `data/` (see above).
4. Open `hourly_pharma_sales_prediction.ipynb` and run all cells.

## Repository contents

- `hourly_pharma_sales_prediction.ipynb`: the full analysis
- `requirements.txt`: Python dependencies
- `data/`: place the dataset here (see `data/README.md`)

## Limitations and next steps

- The models use only `time` (hours since start), so they can't capture the daily and weekly patterns visible in the EDA.
- The PCA model uses same-hour sales of other products, so it measures association, not true forecasting ability.
- Results come from one chronological split at a single pharmacy.
- Next steps: add hour, weekday and month features, add lag features, try count models or gradient boosting, and validate with `TimeSeriesSplit`.

## Acknowledgements

The gradient descent function was adapted from the `GradientDescentExamples` notebook provided in the course.
