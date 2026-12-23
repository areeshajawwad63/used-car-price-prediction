# Used Car Price Prediction Using Machine Learning

Machine Learning (DS650) course project.
Team: Areesha Jawwad (2604871), Zeenat Malik (2604868), Ayesha Azam (2604845)

## Problem
Predict the asking price (Tk) of a used car from brand, model, transmission, fuel type, car age, kilometers run and engine size.

## Dataset
`Car_Info.csv`: 5,997 listings, 10 columns, collected from https://bikroy.com.
If the file is not in this repository, obtain it from the team and place it where the notebook reads it.

## Setup
Python 3.13 was used.

    pip install -r requirements.txt
    jupyter notebook

## How to run
Open the `.ipynb` notebook, check the CSV path, and run all cells from top to bottom.

## Workflow
Cleaning, outlier removal (5,939 listings remain), fuel and category encoding, EDA, 80/20 split (seed 42), 5-fold cross-validation, model comparison.

## Key results (test set)
| Model | MAE (Tk) | MAPE | R2 |
|---|---|---|---|
| Mean baseline | 1,601,398 | 68.4% | 0.00 |
| Linear Regression | 769,384 | 33.0% | 0.71 |
| Random Forest | 354,748 | 11.3% | 0.91 |
| Random Forest (log price), selected | 356,911 | 10.8% | 0.91 |
| Random Forest (tuned) | 403,975 | 13.9% | 0.89 |
