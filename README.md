# Breast Cancer Wisconsin (Diagnostic): Exploratory Data Analysis

DEV AAT project: exploring and visualising how cell nucleus measurements differ between benign (B) and malignant (M) tumours.

## Team

| Name | USN |
|---|---|
| Rohit Kumawat | 1BF24CS256 |
| Subash Jaisawal | 1BF24CS301 |
| Sudhir Upadhaya | 1BF24CS304 |
| Suryansh Singh | 1BF24CS309 |

## What the project covers

- Data quality checks: shape, types, missing values, duplicates
- Descriptive statistics: mean, median, mode, range, variance, standard deviation
- Percentiles, quartiles, IQR and outlier detection
- Skewness and kurtosis
- Box plots, count plot, scatter plot, histograms with KDE, pair plot
- Correlation coefficient, correlation matrix and heatmap
- Group-by, aggregation and pivot table by diagnosis

## Dataset

Breast Cancer Wisconsin (Diagnostic), from the UCI Machine Learning Repository. The code expects `data/wdbc.csv` with a header row that includes `id`, `diagnosis`, `radius_mean`, `texture_mean`, `perimeter_mean`, `area_mean` and the other feature columns. The CSV is not included in this repository.

## Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1LjPm8HT1PZyilITPcaqM9Cta39DxpvuA)

Run the project online: [Open the notebook in Google Colab](https://colab.research.google.com/drive/1LjPm8HT1PZyilITPcaqM9Cta39DxpvuA). Upload `wdbc.csv` when asked.

## How to run

```bash
pip install -r requirements.txt
python src/eda.py
```

Or open `notebooks/breast_cancer_eda.ipynb` in Jupyter or Google Colab. In Colab you will be asked to upload `wdbc.csv`.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy
