# Customer-Churn-Prediction
Customer Churn Prediction using Machine Learning.  




## Overview
Customer churn is an important business problem and very cost efficiant
In this project, we:
- Explored customer demographics and account features
- Applied feature engineering (age buckets, balance-to-salary ratio, one-hot encoding, etc.)
- Scaled nummerical features
- Compared different machine learning models
- Tuned Random Forest using GridSearchCV
- Evaluated performance with accuracy, confusion matrix, and classification report


## Dataset
The dataset contains customer banking information with the following columns:

- **RowNumber** – Index of the row (Dropped)  
- **CustomerId** – Unique customer ID  (Dropped)
- **Surname** – Customer surname  (Dropped)
- **CreditScore** – Customer credit score  
- **Geography** – Country (France, Spain, Germany)  
- **Gender** – Male/Female  
- **Age** – Customer age  
- **Tenure** – Years with the bank  
- **Balance** – Customer’s account balance  
- **NumOfProducts** – Number of bank products used  
- **HasCrCard** – Credit card ownership (1 = Yes, 0 = No)  
- **IsActiveMember** – Active membership status  
- **EstimatedSalary** – Annual estimated salary  
- **Exited** (churn) – Target variable (1 = Customer left, 0 = Customer stayed)  

---

## Used
- Python  
- Pandas, NumPy  
- Matplotlib
- Scikit-learn


## Data Exploring
- Distribution of Age.
- Churn rate by **Gender** and **Geography**.  
- Feature engineering:
  - Age bucketization (`AgeGroup`)
  - Balance-to-Salary ratio
  - Zero balance indicator (`isBalanceZero`)  
  - One-hot encoding of categorical features  


## Models Trained
- Logistic Regression  
- Decision Tree  
- Random Forest (tuned with GridSearchCV)  
- Gradient Boosting  
- Support Vector Machine (SVM)


## Results
- **Random Forest** achieved the highest accuracy (~87%).  
- Feature importance analysis showed that `Age`, `Balance` were strong predictors of churn.  


