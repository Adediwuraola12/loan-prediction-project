# loan-prediction-project
Loan Default Prediction Using Machine Learning

## LIST OF GROUP  MEMBERS 
1.  Idoko Jubilee Enewa
2.  Muftau Zulkarnain
3.  Ikechukwu Linus	
4.  Aroke Sultan abdulazeez
5.  Bashir Ikimot Adebola	
6.  Merua Goodluck Ozoemela
7.  Akinmaye P. Dan		
8.  Mercy Ikubor
9.  DIKE CHIKAODILI PETER	
10.  Charles Ifeanyi Mbah
11.  Jenrade Seidah Adediwuraola
12.  Adelakun Oluwaseyi Daniel	
13.  Olaniyan Temitope Daniel-oluwasegun		
14.  Ogbonda Chibuoso Divine
15.  Jamiu Omotola Ibrahim
16.  Daniel Emmanuel Ameh		
17.  RACHAEL OMOLE MUSA

## Project Overview
This project focuses on analysing customer credit-card information to identify patterns and factors that contribute to loan repayment defaults and developing a machine learning model that can predict whether a customer is likely to default on their payment in the following month.
The project uses historical customer data, including demographic information, credit limits, repayment history, bill statements, and previous payment amounts.

The goal is to build a predictive model that can help financial institutions improve credit risk assessment, make better lending decisions, and identify customers who may be at risk of defaulting.

## Problem Statement

Loan and credit-card defaults pose financial risks to banks and other financial institutions. When customers fail to meet their repayment obligations, financial institutions experience losses.
Traditional credit assessment methods may not always identify customers who are likely to default.

This project explores how data analysis and machine learning can be used to identify important factors associated with customer defaults and predict potential defaults using historical financial data.

## Dataset Description

**Dataset:** Default of Credit Card Clients 
**Download Link**
https://archive.ics.uci.edu/static/public/350/default+of+credit+card+clients.zip

**Source:** UCI Machine Learning Repository

**Country:** Taiwan

**Dataset Size:** 30,000 customer records and 25 columns.

The dataset contains customer demographic information, credit limits, repayment status over six months, bill statement amounts, payment amounts, and the target variable.

### Main Dataset Features

- Customer information: ID, gender, education, marital status, and age.
- Credit information: Credit limit.
- Repayment history: Repayment status from April to September.
- Bill statements: Monthly bill amounts.
- Previous payments: Monthly payment amounts.
- Target variable: Whether the customer defaults on payment in the following month.

**Target Variable:** `DEFAULT_NEXT_MONTH`

- 0 = No default
- 1 = Default
## Tools and Technologies

The following tools and libraries were used throughout this project:

- **Python:** Programming language.
- **Jupyter Notebook:** Development environment.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib and Seaborn:** Data visualization.
- **Scikit-learn:** Data preprocessing, model building and evaluation.
- **Git and GitHub:** Version control and project documentation.

## Project Workflow

The project followed these major steps:

1. **Data Loading:** Imported the dataset into a Pandas DataFrame.
2. **Data Inspection:** Examined the dataset structure, data types, missing values and duplicate records.
3. **Data Cleaning:** Renamed column headings for better readability and handled uncommon categorical values.
4. **Exploratory Data Analysis (EDA):** Explored customer demographics, repayment history, credit limits, bill amounts and payment amounts.
5. **Data Preprocessing:** Applied One-Hot Encoding to categorical variables and Standard Scaling to numerical variables.
6. **Model Development:** Built and trained Logistic Regression and Random Forest classification models.
7. **Model Evaluation:** Evaluated both models using accuracy, precision, recall, F1-score, ROC-AUC and confusion matrices.
8. **Feature Importance:** Identified the variables that contributed most to the Random Forest model's predictions.

## Exploratory Data Analysis (EDA)

EDA was performed to understand customer characteristics and identify patterns associated with payment default.

Some key observations include:

- Male customers recorded a higher default rate than female customers.
- Customers with high school education recorded a higher default rate than the other major education groups.
- Customers with more serious repayment delays generally had higher default rates.
- Customers who did not default generally made higher average payments than customers who defaulted.
- Non-defaulters had a higher average credit limit than defaulters.
- Age distributions were relatively similar across both groups.

These observations helped provide a better understanding of the factors associated with credit card payment default.

## Model Development

Two classification algorithms were developed:

### 1. Logistic Regression

Logistic Regression was used as the first classification model to predict whether a customer would default or not.

### 2. Random Forest Classifier

Random Forest was developed as the second model to capture patterns and relationships in the dataset and compare its predictive performance with Logistic Regression.

Class weighting (`class_weight="balanced"`) was applied to both models to account for the imbalance between default and non-default customers.

## Model Evaluation and Results

The dataset was divided into training and testing sets using a 70:30 stratified split. The training portion was further divided to create a validation set for threshold selection. The test set was kept separate for final evaluation.

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

### Final Model Performance

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 78.84% | 79.34% |
| Precision | 52.39% | 53.47% |
| Recall | 47.87% | 51.13% |
| F1-score | 50.03% | 52.27% |
| ROC-AUC | 71.81% | 75.99% |

Based on the final evaluation, Random Forest performed better than Logistic Regression across all five evaluation metrics.

Random Forest was therefore selected as the preferred model for this project.

The selected classification threshold for Random Forest was **0.33**, based on validation performance.

## Feature Importance

Feature importance was examined using the final Random Forest model to identify the variables that contributed most to its predictions.

The top five features were:

1. September Repayment Status
2. Credit Limit
3. Age
4. September Bill Amount
5. September Payment Amount

September repayment status was the most important feature, indicating that recent repayment behaviour played a significant role in the model's predictions.

Feature importance describes the model's use of these variables; it does not establish that they cause payment default.

## Conclusion

This project demonstrated how data analysis and machine learning can be applied to credit card payment default prediction.

Through data cleaning, exploratory data analysis and model development, useful patterns associated with customer payment behaviour were identified.

Two classification models were developed and evaluated. Random Forest achieved the better overall performance, with an accuracy of 79.34%, F1-score of 52.27% and ROC-AUC of 75.99%.

The results show the potential of machine learning for identifying customers who may be at risk of payment default. However, the model's performance is still moderate and requires further improvement before any real-world application.

## Limitations and Future Improvements

Some limitations and possible areas for improvement include:

- Exploring additional machine learning algorithms.
- Improving the model's ability to identify customers who default.
- Applying feature selection and hyperparameter tuning.
- Using additional evaluation techniques such as permutation importance or SHAP.
- Testing the model on external datasets to assess how well it generalises.

## Project Status

**Current Status: Model Development and Evaluation Completed.**

Future updates may include model improvement, further validation and possible deployment.



