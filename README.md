# CMP6202 - Predicting Product Returns (Online Retail II)

Student ID: 26191965

This repository contains the source code for my CMP6202 coursework on predicting product returns within 90 days using the Online Retail II dataset. The notebook covers data cleaning, EDA, feature engineering, baseline models (Logistic Regression, Random Forest, XGBoost), time-series cross-validation, hyperparameter tuning, and test evaluation.

## Files

- `CMP6202_Predicting_Product_Returns_Source_Code_26191965.ipynb` - main Jupyter notebook with all code and outputs
- `requirements.txt` - Python libraries used

## Dataset

The raw file (`online_retail_II.csv`) is too large to upload directly to GitHub. You can download it from:

- Kaggle: https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci
- UCI Repository: https://doi.org/10.24432/C5CG6D

## How to run

The notebook was originally run on Google Colab.

1. Download `online_retail_II.csv` and upload it to Google Drive (or put it in a local folder if running locally).
2. Update `file_path` in the first code cell to match where you saved the CSV file.
3. If running locally instead of Colab, comment out the `google.colab` drive mount lines and install the packages first:

```bash
pip install -r requirements.txt
```

4. Run all cells from top to bottom.