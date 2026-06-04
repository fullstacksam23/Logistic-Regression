# Logistic Regression Notebook

`logistic.ipynb` demonstrates the complete workflow of training and evaluating a Logistic Regression model on the dataset in `data.csv`.

## Project overview

The notebook starts by loading the dataset and performing exploratory data analysis. It displays sample rows, dataset shape, column names, data types, missing values, and summary statistics so the structure of the data is easy to understand before modeling.

## Data preparation

After selecting the target, the features and labels are separated, missing values are handled, empty columns are removed, drops identifier-like columns are dropped. Numerical features are standardized with `StandardScaler`.

The data is split into training and testing sets using an 80/20 ratio, and string-based class labels are converted into numeric form so they can be used by the model.

## Model training and evaluation

The model is trained using Logistic Regression. After training, the notebook evaluates performance using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report
- ROC-AUC Score

It also creates visualizations for the confusion matrix, ROC curve, and precision-recall behavior across different thresholds. These plots help explain not only how accurate the model is, but also how confidently it separates the two classes.

## Threshold tuning

Instead of using only the default probability threshold of `0.5`, the notebook checks thresholds from `0.1` to `0.9`. For each threshold, it calculates precision, recall, and F1 score, then identifies the threshold with the best F1 score. The best threshold for the data is identified as 0.3 in this case.

## Files

- `logistic.ipynb`: Main notebook containing the full workflow
- `data.csv`: Dataset used for training and evaluation

## How to run

Open `logistic.ipynb` in Jupyter Notebook or VS Code and run all cells from top to bottom. Make sure `data.csv` is in the same folder as the notebook.

## Final output

At the end, the notebook provides a short conclusion summarizing model performance, ROC-AUC interpretation, the best threshold found, and whether Logistic Regression appears suitable for the dataset.
