# London Fire Brigade (LFB) Data Analysis — Kensington and Chelsea Borough

This repository contains a comprehensive data analysis project for the London Fire Brigade (LFB) incident data in the Kensington and Chelsea borough from 2019–2022.

## Project Overview

The analysis covers:
- Data loading and preprocessing
- Exploratory data analysis (EDA) with visualizations
- Data quality assessment
- Feature engineering
- Machine learning models:
  - Classification: Predicting on-time arrival (Decision Tree vs Logistic Regression)
  - Regression: Predicting notional cost (Linear Regression vs Decision Tree)
  - Clustering: K-Means clustering of incidents
- Model evaluation and interpretation
- Business recommendations for LFB

## Files

- `main.ipynb`: Jupyter notebook containing the complete analysis code and outputs
- `LFB_Dataset_2019_2022.csv`: The dataset used for analysis
- `fig1_incident_type.png` to `fig14_cluster_composition.png`: Generated plots and visualizations

## Requirements

- Python 3.x
- Libraries: pandas, numpy, matplotlib, scikit-learn

## How to Run

1. Clone the repository
2. Open `main.ipynb` in Jupyter Notebook or VS Code
3. Ensure the CSV file is in the same directory
4. Run all cells to reproduce the analysis

## Key Findings

- False Alarms account for 58.3% of incidents
- Response times are most at risk during 10:00–17:00
- Notional cost is highly predictable (R²=0.84)
- Three incident clusters identified: Overnight/AM, Afternoon Single-Pump, Evening Multi-Pump

## Student Information

- Student ID: 4433235
- Borough: Kensington and Chelsea (E09000020)
- Dataset: LFB Incident Reports 2019–2022