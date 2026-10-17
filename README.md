# House Prices Data Preprocessing

<div dir="rtl">

**تجهيز بيانات أسعار المنازل:** دفتر Jupyter يجهّز بيانات أسعار المنازل للنمذجة: معالجة القيم المفقودة، إزالة القيم الشاذة، تحويل السعر لوغاريتمياً، تحليل الارتباط، هندسة خاصية جديدة للمساحة الكلية، ترميز الخصائص الفئوية، ثم خط معالجة (Pipeline) في scikit-learn لتعويض القيم المفقودة بالوسيط وتوحيد مقاييس الخصائص.

</div>

## Overview

This Jupyter notebook prepares the House Prices dataset for machine learning. It cleans the data, explores it visually, engineers a new feature, encodes categorical columns and finishes with a scikit-learn pipeline that produces a scaled feature matrix ready for a regression model.

## Dataset

- `train.csv`: 1,460 rows × 81 columns (including the target `SalePrice`)
- `test.csv`: 1,459 rows × 80 columns

These are the files from Kaggle's [House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) competition. They are not included in this repository.

## Preprocessing steps

1. **Data types:** converts text columns to the pandas `category` type in both sets.
2. **Missing values:**
   - `PoolQC`, `MiscFeature`, `Alley`, `Fence` and `FireplaceQu` are filled with `"None"`, because a missing value there means the house has no such feature.
   - Numeric columns are filled with their median.
3. **Target and outliers:** plots the `SalePrice` distribution, removes training houses with `GrLivArea` of 4,000 sq ft or more, and applies `log1p` to `SalePrice` to reduce skew.
4. **Exploratory analysis:** a correlation heatmap and a `GrLivArea` vs. `SalePrice` scatter plot colored by `OverallQual`. The features most correlated with the (log) sale price are `OverallQual` (0.82), `GrLivArea` (0.72), `GarageCars` (0.68) and `GarageArea` (0.66).
5. **Feature engineering:** adds `TotalSF = TotalBsmtSF + 1stFlrSF + 2ndFlrSF`.
6. **Encoding:**
   - Label encoding for `ExterQual` and `KitchenQual`, fitted on train and test labels together.
   - One-hot encoding (`pd.get_dummies`) for the remaining categorical columns, then aligning the test columns to the training columns.
7. **Pipeline:** a scikit-learn `Pipeline` with `SimpleImputer(strategy="median")` and `StandardScaler` turns the training features into the final matrix `X_processed`, with the log-transformed `SalePrice` as the target `y`.

## Tech stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Google Colab

## How to run

The notebook was written for **Google Colab** and reads the data from Google Drive:

1. Download `train.csv` and `test.csv` from the Kaggle competition page.
2. Upload both files to the root of your Google Drive (`MyDrive`).
3. Open the notebook in Google Colab, allow it to mount your Drive, and run all cells.

To run it locally instead, remove the `google.colab` lines and change the paths in `pd.read_csv(...)` to where you saved the files.

## Author

**Ismail Salha**, Computer & Intelligent Systems Engineer

[Portfolio](https://ismailsalha.vercel.app) · [GitHub](https://github.com/ismailsalha) · [LinkedIn](https://www.linkedin.com/in/ismail-salha-b571633b6)
