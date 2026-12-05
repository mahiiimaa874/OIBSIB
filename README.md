# Task: Cleaning Data (Titanic Dataset)

**Intern:** Mahima Barman | **Track:** Data Analytics | **Organisation:** Oasis Infobyte

## Objective
Take a messy dataset and turn it into a clean, analysis-ready dataset, documenting every decision.

## Dataset
Titanic - Machine Learning from Disaster (Kaggle): https://www.kaggle.com/competitions/titanic/data

## Tools Used
Python, pandas, numpy, matplotlib, seaborn, Google Colab

## Steps Performed
1. Data quality report (shape, data types, nulls, duplicates)
2. Missing values: Age filled with median, Embarked with mode, Cabin converted to a HasCabin flag and dropped
3. Duplicate removal (0 found)
4. Standardisation of Sex, Embarked and Name
5. Data type correction (PassengerId, Survived, Pclass, Fare)
6. Outlier detection with the IQR method; Fare capped, Age kept
7. Before vs. after summary table
8. Saved the cleaned dataset as titanic_cleaned.csv

## Key Findings
- 866 missing values were handled, leaving 0 nulls
- Cabin was about 77% missing, so it was converted to a HasCabin flag
- Fare had many high outliers, which were capped at the upper IQR limit

## How to Run
Open the notebook in Google Colab or Jupyter, upload train.csv, and run all cells from top to bottom.
