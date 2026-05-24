# Predictive Analysis of Police-Related Fatalities and Racial Disparities in the U.S.

A machine learning project analyzing police-related fatality data from 2013–2024 to predict fatality rates and uncover racial disparities across U.S. cities and police departments.

**Authors:** MacKenna Landry, Kieran Givens, Arshia Thota

---

## Overview

This project uses regression modeling, feature ablation, and unsupervised clustering to answer two questions:
1. What factors best predict police-related fatality rates across jurisdictions?
2. How do racial disparities in police fatalities cluster across U.S. cities?

---

## Project Structure

### Part 1 — Data Preprocessing & Feature Engineering
- Loaded a dataset of 2013–2024 police killings across U.S. cities
- Averaged multi-year columns (fatalities, violent crimes, arrests, officers) to reduce dimensionality
- Computed per-capita rates per 100,000 population for each racial group (Black, Hispanic, White, Native American, Asian)
- Imputed missing values (median for numerical, median for disparity indices)
- Applied StandardScaler normalization across all features

### Part 2 — Baseline Regression Models
- Used LazyPredict to benchmark 30+ regressors; identified Linear Regression and Ridge as top performers
- Trained Linear Regression, Ridge, and Lasso with 5-fold cross-validation (MSE metric)
- Linear Regression achieved the lowest test error; Ridge chosen as robust alternative due to regularization
- Plotted actual vs. predicted fatality rates on the test set

### Part 3 — Advanced Analysis
- **Feature Ablation:** Removed one feature at a time to measure MSE impact; top features were `black_fatalities_per_100k`, `White`, `hispanic_fatalities_per_100k`, and annual homicide rate metrics
- **K-Means Clustering:** Applied Elbow Method and Silhouette Scores to find optimal K=5 clusters
- **PCA Visualization:** Reduced features to 2 components to visualize cluster separation
- **Cluster Interpretation:** Identified 5 distinct jurisdiction profiles ranging from low-fatality/low-disparity to high-fatality/high-disparity clusters

---

## Key Findings

- Racial fatality rate features (Black, Hispanic, and racial disparity indices) were the most predictive of overall fatality rates
- Low-impact features included total population and overall reported crime rate
- Clustering revealed distinct groups of jurisdictions — some with best-practice policing patterns and others with severe racial disparities and high fatality rates
- Linear Regression fit the data near-perfectly, suggesting strong feature-target relationships (and potential overfitting worth investigating)

---

## Tech Stack

- Python, pandas, NumPy, scikit-learn
- LazyPredict (automated model benchmarking)
- Matplotlib (visualization)
- K-Means, PCA (unsupervised analysis)

---

## Files

| File | Description |
|------|-------------|
| `Predictive_Analysis_of_Police_Related_Fatalities_and_Racial_Disparities_in_the_U_S_.ipynb` | Full analysis notebook — preprocessing, regression, ablation, clustering |
| `PredictiveModeling.pptx` | Presentation slides summarizing methodology and findings |

---

## Dataset

The notebook uses `2013-2024 Police Killings.xlsx`, which contains city-level police fatality counts broken down by race, alongside crime, arrest, and demographic data. The dataset is not included in this repository due to size — contact the authors or refer to [Mapping Police Violence](https://mappingpoliceviolence.org/) for source data.

---

## Context

Course project analyzing systemic patterns in police use of force across the United States using publicly available data.
