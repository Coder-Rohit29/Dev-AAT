# Breast Cancer Wisconsin (Diagnostic): EDA and Modelling

DEV AAT project: exploring, visualising and modelling how cell nucleus measurements differ between benign (B) and malignant (M) tumours.

## Team

| Name | USN |
|---|---|
| Rohit Kumawat | 1BF24CS256 |
| Subash Jaisawal | 1BF24CS301 |
| Sudhir Upadhaya | 1BF24CS304 |
| Suryansh Singh | 1BF24CS309 |

## What the project covers

### Exploratory data analysis
- Data quality checks: shape, types, missing values, duplicates
- Descriptive statistics: mean, median, mode, range, variance, standard deviation
- Percentiles, quartiles, IQR and outlier detection
- Skewness and kurtosis
- Box plots, count plot, scatter plot, histograms with KDE, pair plot
- Correlation coefficient, correlation matrix and heatmap
- Group-by, aggregation and pivot table by diagnosis

### Regression
Predicts `area_mean` from `radius_mean` using an 80/20 train-test split.

| Model | R² | MSE |
|---|---|---|
| Polynomial Regression (degree 2) | 0.9977 | 267.16 |
| Random Forest | 0.9975 | 286.65 |
| Support Vector Regression | 0.9943 | 653.67 |
| Decision Tree | 0.9893 | 1230.88 |
| Ridge | 0.9813 | 2158.13 |
| Linear Regression | 0.9812 | 2169.47 |
| Lasso | 0.9812 | 2167.93 |

A degree-2 polynomial fits well because area grows roughly with the square of the radius.

### Classification
Predicts the diagnosis (benign or malignant) from the 30 numeric features, using a stratified 80/20 split (455 training and 114 test samples).

| Model | Accuracy | Precision | Recall | F1 score |
|---|---|---|---|---|
| SVM | 0.9737 | 1.0000 | 0.9286 | 0.9630 |
| Random Forest | 0.9737 | 1.0000 | 0.9286 | 0.9630 |
| Logistic Regression | 0.9649 | 0.9750 | 0.9286 | 0.9512 |
| KNN | 0.9561 | 0.9744 | 0.9048 | 0.9383 |
| Decision Tree | 0.9211 | 0.9459 | 0.8333 | 0.8861 |

SVM and Random Forest tie for the best F1 score. The models are compared using confusion matrices and ROC curves. These results come from a single test split and are for academic use, not medical diagnosis.

## Dataset

Breast Cancer Wisconsin (Diagnostic), from the UCI Machine Learning Repository: 569 samples (357 benign, 212 malignant) and 32 columns. The code expects `data/wdbc.csv` with a header row that includes `id`, `diagnosis`, `radius_mean`, `texture_mean`, `perimeter_mean`, `area_mean` and the other feature columns. The CSV is not included in this repository.

## Google Colab

[Open the notebook in Google Colab](https://colab.research.google.com/drive/1LjPm8HT1PZyilITPcaqM9Cta39DxpvuA) and upload `wdbc.csv` when asked.

## How to run

```bash
pip install -r requirements.txt
python src/eda.py
```

For the notebooks, open `notebooks/breast_cancer_eda.ipynb` (analysis) or `notebooks/Modelling.ipynb` (regression and classification) in Jupyter or Google Colab. `Modelling.ipynb` uses Colab's upload button in its first cell, so in Jupyter, skip that cell and keep `wdbc.csv` in the same folder as the notebook.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn
