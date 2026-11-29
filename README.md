# Car Mileage Prediction

## Goal
Predict the mileage of used cars from details such as brand, model, age, kilometres driven and fuel type.

## Dataset
CarDekho used car data (source: https://www.kaggle.com/datasets/mert034/cardekho-dataset )
- 15,411 rows originally
- 13,841 rows after removing duplicates

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn

## Steps
1. Data cleaning
2. Visualisation
3. Preparing the data (encoding and train-test split)
4. Modelling
5. Evaluation

## Results
| Model | MAE | R2 |
|---|---|---|
| Linear Regression | 1.20 | 0.827 |
| Random Forest | 0.71 | 0.895 |

Random Forest performed better, with a lower error and a higher R2 score.

## Limitation
The same car models appear in both training and test data, which helps the scores. Results may be weaker for models the program has not seen.

## What I Learned
- How to clean data and remove duplicates
- How to explore data using charts
- How to convert text columns into numbers
- How to train and compare two regression models
