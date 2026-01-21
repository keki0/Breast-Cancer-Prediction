# __Predict Breast Cancer Diagnosis__ (Classification Pipeline + Generalization Error) 

### __Objective:__ Build a supervised machine learning model to classify a tumor as Malignant (M) or Benign (B) and demonstrate the complete ML workflow (problem framing → data prep → model training → evaluation → error analysis). 

### __Dataset (link):__ 

https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic  


### __Tasks Performed__

__1. Problem Definition__

Formulated the problem as a binary classification task

Objective: Predict whether a tumor is Malignant (M) or Benign (B) based on diagnostic features

__2. Dataset Preparation__

Downloaded the raw dataset (wdbc.data) from the UCI Machine Learning Repository

Added appropriate column headers to the dataset

Converted the raw .data file into a structured data.csv file

Removed non-informative columns (ID)

Encoded target labels:

Malignant → 1

Benign → 0

__3. Exploratory Data Checks__

Checked dataset dimensions and verified absence of missing values

Examined class distribution to understand label balance

__4. Train–Test Split__

Split the dataset into training and testing sets using an 80:20 ratio

Used stratified sampling to preserve class distribution across splits

Fixed a random seed to ensure reproducibility

__5. Feature Scaling__

Applied Standardization (Z-score normalization) to input features

Fitted the scaler only on the training data to avoid data leakage

Used scaled features for models sensitive to feature magnitude

__6. Model Training__

Trained two supervised learning models for comparison:

Logistic Regression as a baseline linear classifier

Decision Tree Classifier as a non-linear, high-capacity model

__7. Model Evaluation__

Generated predictions on both training and test datasets

Computed performance metrics on the test set:

Accuracy

Precision

Recall

F1-score

Displayed the confusion matrix to analyze classification errors

__8. Generalization Error Analysis__

Calculated training error and test error for each model

Computed the generalization gap to evaluate overfitting or underfitting

Compared model performance across training and testing data

__9. Model Comparison__

Created a summary table comparing:

Training error

Test error

Generalization gap

Analyzed differences between linear and non-linear models

__10. Error Analysis & Conclusion__

Identified overfitting in the Decision Tree model

Observed good generalization in Logistic Regression

Discussed the bias–variance tradeoff and its impact on model performance

__11. Machine Learning Issues Addressed__

Feature scaling and its importance for linear models

Overfitting in high-variance models

Class imbalance considerations

Feature correlation in medical datasets

Prevention of data leakage