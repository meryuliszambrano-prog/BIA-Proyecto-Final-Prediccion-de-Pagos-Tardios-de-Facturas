# Final Project – Predicting Late Invoice Payments (Accounts Receivable)

*Versión en español: ver [README_ES.md](README_ES.md)*

**Course:** Introduction to AI – Diploma in Business Intelligence Analyst (BIA), Willis College
**Student:** Meryulis Zambrano
**Date:** December 2026

## Project Overview

Late customer payments hurt cash flow and make collection work harder. This project builds an end-to-end machine learning application that predicts, **on the day an invoice is issued**, whether it will be paid late. An accounts receivable (AR) team can use it to prioritize collection calls before the due date.

**Type of problem:** supervised learning – binary classification (`Late`: 1 = paid after the due date, 0 = paid on time), plus unsupervised customer segmentation with K-Means.

## Dataset

**IBM sample dataset "Accounts Receivable"** – `WA_Fn-UseC_-Accounts-Receivable.csv`, available on Kaggle (*Finance Factoring – IBM Late Payment Histories*).
2,466 invoices · 100 customers · 5 countries · January 2012 – December 2013 · 36% of invoices paid late.

| Column | Use |
|---|---|
| `countryCode`, `InvoiceAmount`, `Disputed`, `PaperlessBill`, `InvoiceDate` | Model inputs |
| `customerID` | Used to build each customer's payment history |
| `SettledDate`, `DaysToSettle`, `DaysLate` | Outcome only (known after payment) – used to create the target and the history, never as direct inputs |

## Repository Contents

| File | Description |
|---|---|
| `Final_Project_Late_Payment_Prediction.ipynb` | Complete Google Colab notebook: preprocessing, modelling, evaluation and deployment |
| `Final_Project_Late_Payment_Prediction.pdf` | Notebook exported to PDF with all outputs and charts |
| `Proyecto_Final_Prediccion_Pagos_Tardios.ipynb` / `.pdf` | Spanish version of the notebook and its PDF |
| `Final_Project_Report.pdf` / `Reporte_Proyecto_Final.pdf` | Final report in English and Spanish |
| `WA_Fn-UseC_-Accounts-Receivable.csv` | Dataset |
| `README.md` / `README_ES.md` | This file, in English and Spanish |

## Methodology

1. **Problem definition** – business problem, ML problem type and success metrics (recall, precision, F1, ROC-AUC).
2. **Preprocessing and exploration** – date conversion, consistency checks, outlier analysis (IQR), data leakage control, EDA with bar charts and a correlation heatmap.
3. **Feature engineering** – customer payment history built **only from invoices paid before each invoice date** (past late rate, average days late, dispute rate, open invoices), binary flags, invoice month, and one-hot encoding of country.
4. **Time-based train/test split** – train on Jan 2012 – Jun 2013, test on Jul – Dec 2013 (the "future").
5. **Models** – Logistic Regression, Random Forest and Gradient Boosting vs two baselines; 5-fold time-series cross-validation; K-Means customer segmentation.
6. **Optimization** – Grid Search (Logistic Regression with **L1/L2 regularization**, Gradient Boosting), Randomized Search (Random Forest), feature selection with permutation importance, decision threshold analysis.
7. **Deployment** – model saved and reloaded with `joblib`, `predict_invoice()` function, **interactive `ipywidgets` form** in Colab, and a batch "priority list" for collectors.

## Results

| Model (test set, Jul–Dec 2013) | Accuracy | Precision (late) | Recall (late) | F1 (late) | ROC-AUC |
|---|---|---|---|---|---|
| Baseline: disputed = late | 0.744 | 0.557 | 0.450 | 0.498 | 0.655 |
| Random Forest (tuned) | 0.830 | 0.653 | 0.848 | 0.738 | 0.899 |
| Gradient Boosting (tuned) | 0.840 | 0.690 | 0.781 | 0.733 | 0.906 |
| **Final: Logistic Regression (L1, 5 features)** | **0.85** | **0.69** | **0.85** | **0.76** | **0.916** |

- The final model caught **128 of 151 late invoices** in the test period.
- Focusing on HIGH and MEDIUM risk invoices (38% of all invoices) would reach **87% of late invoices**.

## Key Insights

- **Past behaviour is the best predictor:** customer history features raised ROC-AUC from about 0.71 to 0.92.
- **Disputes delay payment:** 68% of disputed invoices were late vs 26% of undisputed ones.
- **Electronic billing helps:** 28% late vs 43% for paper invoices.
- **Three customer segments:** 37 chronic late payers and 63 mostly on-time payers (paper vs electronic billing).

## How to Run

1. Open `Final_Project_Late_Payment_Prediction.ipynb` in **Google Colab**.
2. Upload `WA_Fn-UseC_-Accounts-Receivable.csv` using the Files panel (folder icon on the left).
3. Click **Runtime → Run all**.
4. Scroll to **Section 5.3**, choose a customer and invoice details in the form, and click **Predict**.

Libraries (all pre-installed in Colab): `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `joblib`, `ipywidgets`.

## Tools

Python · Google Colab · pandas · NumPy · scikit-learn · matplotlib · seaborn · ipywidgets · joblib · GitHub

## AI Use Disclosure

AI tools (Claude) were used to support code development, code review, visualizations and report writing.
