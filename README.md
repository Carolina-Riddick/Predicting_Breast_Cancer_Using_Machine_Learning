# Predicting_Breast_Cancer_Using_Machine_Learning

[Kaggle Notebook](https://www.kaggle.com/code/carolinariddick/predicting-breast-cancer-using-machine-learning/edit/run/269522164)


### Notebook: Breast Cancer Classification with Logistic Regression
This notebook implements a classification model using Logistic Regression to predict whether a tumor is malignant or benign using the scikit-learn Breast Cancer dataset. It also evaluates the model and visualizes important results.

### Content and Main Steps
### Importing libraries

- pandas, matplotlib, seaborn for data analysis and visualization.
- sklearn for loading data, splitting dataset, modeling, and evaluation.

Loading the dataset

The Breast Cancer dataset from scikit-learn is used.
- X: tumor features (e.g., radius, texture, perimeter, etc.).
- y: class label (0 = malignant, 1 = benign).
- Train-test split

70% training and 30% testing.
- stratify=y ensures class proportions remain consistent in both sets.
- Training the model

### Logistic Regression is used.
- max_iter=5000 ensures convergence.
- Predictions

### Predictions are generated on the test set.
### Model evaluation

- Accuracy: percentage of correct predictions.
- Confusion Matrix: shows true positives, false positives, true negatives, and false negatives.
- Classification Report: precision, recall, and F1-score for each class.
- Confusion Matrix visualization

### A heatmap is used to display results graphically.
Coefficients analysis

Shows the most influential variables for model predictions.
Top 10 positive and negative coefficients are visualized in a bar plot.

### Summary
This notebook allows you to:

- Train and evaluate a Logistic Regression model for binary classification.
- Analyze model performance using standard metrics and visualizations.
- Interpret the influence of each feature on the predictions.
