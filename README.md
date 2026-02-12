# Telco Customer Churn Prediction using Random Forest

## Overview
This project predicts customer churn for a telecom company using machine learning. Customer churn occurs when a customer stops using a company's service, which can lead to revenue loss. By analyzing churn patterns, businesses can understand why customers leave and take proactive steps to retain them.

This project uses the **Telco Customer Churn dataset** and applies a **Random Forest classifier** to predict which customers are likely to leave. It includes data cleaning, preprocessing, feature encoding, model training, evaluation, and visualization.

---

## Dataset
The dataset used is sourced from **Telco Customer Churn** (Kaggle).  
It contains customer details such as:
- Demographics (gender, age, etc.)
- Services subscribed (Internet, Voice, Streaming, etc.)
- Account information (tenure, contract type, charges)
- Churn label (0 = No, 1 = Yes)

---

## Features / Steps
1. **Data Cleaning**
   - Handle missing or incorrect values (`TotalCharges` conversion)
   - Fill missing values with median

2. **Feature Encoding**
   - Convert categorical variables to numeric using `LabelEncoder`

3. **Feature Selection**
   - Remove irrelevant columns like `customerID`
   - Separate features (`X`) and target (`y`)

4. **Train-Test Split**
   - Split data into 80% training and 20% testing

5. **Feature Scaling**
   - Standardize numerical features using `StandardScaler`

6. **Model Training**
   - Train a **Random Forest Classifier** on the training data

7. **Evaluation**
   - Accuracy score
   - Confusion matrix
   - Classification report
   - Visualizations of churn distribution and confusion matrix

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Ad-Abhishek/churn-prediction-random-forest.git
cd churn-prediction-random-forest