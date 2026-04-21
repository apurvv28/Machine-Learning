# Assignment 5


![Linear, ridge, and lasso sticker](https://media.giphy.com/media/3o7TKMt1VVNkHV2PaE/giphy.gif)

## What is implemented

This notebook works on the Uber ride fare dataset and builds a regression workflow. It includes data preprocessing, outlier inspection, correlation analysis, linear regression, ridge regression, lasso regression, and model comparison using scores such as R2, RMSE, and MAE.

## How to run in Google Colab

1. Open the `.ipynb` file in Google Colab by uploading it or using the notebook's Colab badge.
2. Upload `uber.csv` into the Colab session before running the dataset cells.
3. Run the notebook cells in order.
4. Check the cleaned dataframe, plots, and evaluation metrics after each stage.
5. Keep the notebook in Drive if you want to preserve the executed results.

## Implementation notes

- The notebook begins by loading the ride dataset and removing unnecessary columns.
- It explores correlations and outliers before model fitting.
- Three regression variants are compared to show the effect of regularization.
- The final outputs focus on predictive performance and metric comparison.
