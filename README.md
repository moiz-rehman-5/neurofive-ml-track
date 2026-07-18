# Titanic Survival Prediction using Logistic Regression

**Author:** Moiz Rehman

## Project Overview

This project predicts whether a passenger survived the Titanic disaster using a Logistic Regression model.
The dataset was cleaned before training, and categorical features were encoded using one-hot encoding.

## My Approach

1. Loaded the cleaned Titanic dataset.
2. Encoded categorical columns (`Sex` and `Embarked`) using `pd.get_dummies()`.
3. Selected the input features (`X`) and target variable (`y`).
4. Removed unnecessary columns such as `PassengerId`, `Name`, and `Ticket`.
5. Split the dataset into 80% training data and 20% testing data.
6. Trained a Logistic Regression model.
7. Evaluated the model using Accuracy Score, Confusion Matrix, and Classification Report.

## Final Accuracy

**Accuracy:** `81.01%`

## What I Learned

- How to prepare data for a machine learning model.
- Why categorical variables need to be encoded.
- The difference between features (`X`) and the target (`y`).
- How Logistic Regression performs binary classification.
- How to evaluate a model using Accuracy, Confusion Matrix, and Classification Report.

## Challenges I Faced

- Understanding one-hot encoding using `pd.get_dummies()`.
- Deciding which columns should be removed before training.
- Understanding list comprehensions used to safely remove columns.
- Learning how to interpret the confusion matrix instead of relying only on accuracy.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
