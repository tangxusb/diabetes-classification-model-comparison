# Diabetes Classification: Model Comparison

A post-assignment portfolio refinement of my **NUS DSA1101 Introduction to Data Science** individual assignment. This project compares **K-nearest neighbours, decision trees and logistic regression** to predict diabetes status using 2,000 tabular patient records.

## Project overview

- **Goal:** Compare three classification approaches and explain their trade-offs on an imbalanced binary target.
- **Inputs:** Gender, age, hypertension, heart disease, smoking history, BMI, HbA1c and blood glucose.
- **Methods:** EDA, four-category smoking-history regrouping, train/test split, preprocessing pipelines, stratified 5-fold cross-validation and held-out evaluation.
- **Evaluation:** ROC-AUC, average precision, accuracy, precision, recall, false-positive rate and ROC/PR curves.

## Why this is different from my original assignment

My submitted assignment explored these same three classifiers and compared performance, but tuned some parameters using test data and reported final metrics calculated on the full training dataset. This portfolio version fixes those evaluation problems by selecting hyperparameters using cross-validation **on the training split only** and reporting final metrics on a held-out test split. It also fixes a KNN probability-threshold error and makes the notebook portable. The original submitted files remain in `original/` for transparency.

## How to run

1. Install Python 3.10+ and open a terminal in the repository folder.
2. Run `python -m pip install -r requirements.txt`.
3. Run `jupyter notebook` and open `diabetes_classification.ipynb`.
4. Run all cells from top to bottom. The dataset is loaded from `data/diabetes-dataset-2k.csv`.

## Repository contents

- `diabetes_classification.ipynb`: improved, reproducible analysis
- `data/diabetes-dataset-2k.csv`: original assignment dataset (include publicly only if redistribution is authorised)
- `original/`: original submitted notebook and report (include publicly only if permitted)
- `requirements.txt`: dependencies

## Results and interpretation

The notebook calculates test-set metrics directly when run. **Do not substitute the original assignment's full-data metrics for held-out performance.** For this imbalanced dataset, interpret recall alongside precision and false-positive rate rather than relying on accuracy alone.

## Limitations

Educational demonstration only, not a medical diagnostic system. The 0.15 classification threshold is retained from coursework, not clinically calibrated. Results come from one small dataset and require external validation before any real-world use.

## Attribution

Original analysis and assignment by the repository author; portfolio refactoring and evaluation improvements prepared with AI assistance and reviewed by the author. Confirm the course dataset's sharing permissions before publishing.
