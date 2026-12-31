# House Price Prediction

This repository contains a notebook-style exercise in preparing housing data and comparing regression models with scikit-learn. The work follows a common tabular regression workflow rather than a deployed prediction service.

## What the notebook covers

- Loading and inspecting a housing dataset with columns such as `CHAS` and `MEDV`.
- Creating a train/test split, including a stratified split based on `CHAS`.
- Exploring correlations and trying a derived feature (`TAXRM`).
- Handling missing values with median imputation.
- Building a preprocessing pipeline with `SimpleImputer` and `StandardScaler`.
- Fitting a `RandomForestRegressor`, checking RMSE, and using 10-fold cross-validation.
- Saving and loading the fitted model with joblib.

## Run it

The notebook script expects a file named `data.csv` in the working directory. That dataset is not included in this repository, so provide a compatible dataset before running the cells. It should contain the features used in the notebook, including `CHAS` and the target column `MEDV`.

The file was exported from a Jupyter notebook and contains IPython-specific calls. Open it in Jupyter and run the cells in order rather than treating it as a standalone command-line application.

## Notes

The repository title mentions a decision tree, but the final estimator selected in the notebook is `RandomForestRegressor`. The notebook also imports linear regression and decision-tree regression as alternatives. I have not included a headline accuracy claim: regression performance should be reported from a fresh run on the supplied dataset, with the split and RMSE clearly stated.

This is a learning project. It is not a real-estate valuation service and its predictions should not be used for financial decisions without further data checks and validation.
