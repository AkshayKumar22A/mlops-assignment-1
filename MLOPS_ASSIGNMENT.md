# MLOps Assignment 1

## Repository purpose

This repository demonstrates the MLOps workflow for a Boston housing regression assignment. The project loads the Boston housing dataset, prepares the features and target, trains a regression model, evaluates it with mean squared error (MSE), and keeps the Python dependencies in a requirements file.

## Branch and pull request status

The repository's active branch is `main`. It contains the merged implementation of the decision tree regressor.

An earlier branch named `kernelridge` was used for an open pull request, **Kernelridge** (`PR #1`). The pull request was closed and the branch was deleted; it was not merged into `main`. As a result, the `main` branch remains focused on the current decision tree implementation and does not include the unmerged Kernel Ridge or GitHub Actions changes.

## Work completed on `main`

- Added `train.py`, which initializes and trains a `DecisionTreeRegressor` using a fixed random seed.
- Added `misc.py`, which:
  - Downloads and converts the Boston housing dataset into a pandas DataFrame.
  - Separates the `MEDV` target from the predictor features.
  - Splits the data into training and testing sets.
  - Provides reusable model training and MSE evaluation functions.
- Added `requirements.txt` to record the project dependencies.
- Updated `README.md` with a short project description.

## Main model pipeline

1. Load the Boston housing dataset.
2. Split it into features and the `MEDV` target.
3. Divide the data into 80% training and 20% testing sets.
4. Train a `DecisionTreeRegressor`.
5. Generate predictions for the test set.
6. Report the mean squared error.

## Running the project

```bash
pip install -r requirements.txt
python train.py
```
