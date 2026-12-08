# Customer Churn Prediction

### Project Overview

This project focuses on predicting customer churn using machine learning classification algorithms. The goal is to identify customers who are likely to leave a service and understand the factors associated with churn.

### Dataset

https://drive.google.com/file/d/1cT17OYP0RGRZgViBUKS5IBEG4atoeu7I/view?usp=sharing

The dataset contains 7,043 customer records and 21 features, including customer details, services, contract information, and churn status.

### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Decision Tree

### Project Workflow

1. Data loading and exploration.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Building a Logistic Regression baseline model.
5. Evaluating model performance using accuracy and ROC-AUC.
6. Hyperparameter tuning and class balancing.
7. Building and evaluating a Decision Tree model.

### Model Results

**Model                         |      Accuracy**
Logistic Regression (Baseline)  |       82.31%
Tuned Decision Tree             |       82.66%

The baseline Logistic Regression model achieved an ROC-AUC score of 85.17%. The tuned Logistic Regression model achieved 0.81 recall for the churn (Yes) class.

### Conclusion

This project demonstrates how machine learning classification algorithms can help identify customers who are likely to churn. Model evaluation also highlights the importance of recall when identifying customers at risk of leaving.
