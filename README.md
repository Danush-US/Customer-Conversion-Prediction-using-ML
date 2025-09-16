# Customer Conversion Prediction – Insurance Sales Optimization  

## Problem Statement  
Telemarketing campaigns for insurance companies are costly and time-consuming.  
The company wants to identify which customers are most likely to purchase insurance when contacted.  
The goal of this project is to build a machine learning system that predicts customer conversion probability,  
so the sales team can focus on high-potential leads, reduce wasted calls, and improve conversion rates.  

---

## Why This Project?  
- Saves telemarketing costs by targeting only promising customers  
- Increases conversion rate and overall sales performance  
- Demonstrates practical application of machine learning on real-world imbalanced data  
- Provides business insights into the factors that drive customer purchase decisions  

---

## Dataset  
- Records: ~45,000 customers  
- Features: demographic and campaign-related information such as age, job, marital status, education, call type, last contact duration, number of calls, and previous campaign outcomes  
- Target: Subscription outcome (`yes` = customer subscribed insurance, `no` = did not subscribe)  

---

## Methodology  
1. **Exploratory Data Analysis (EDA)** – Identified data patterns, class imbalance, and feature distributions  
2. **Preprocessing** – Handled missing values, categorical encoding, feature scaling, and train-test split  
3. **Modeling** – Trained and compared 10 ML models  
4. **Evaluation** – Used classification metrics: ROC AUC, Precision, Recall, and F1-score  
5. **Feature Importance** – Analyzed which factors influenced conversion the most  

---

## Models Implemented  
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- XGBoost  
- LightGBM  
- CatBoost  
- Support Vector Machine (SVM with calibration)  
- Artificial Neural Network (ANN)  

---

## Evaluation Metrics  
To evaluate models on imbalanced data, the following metrics were used:  
- **ROC AUC** – Overall model discrimination power  
- **Precision** – Accuracy of positive predictions (subscribers identified correctly)  
- **Recall** – Ability to capture actual subscribers (minimizing false negatives)  
- **F1 Score** – Balance between precision and recall  

---

## Results Summary  

| Model              | Test ROC AUC | Precision | Recall | F1 Score |
|--------------------|--------------|-----------|--------|----------|
| Logistic Regression| 0.884        | 0.35      | 0.79   | 0.49     |
| KNN                | 0.850        | 0.39      | 0.70   | 0.50     |
| Decision Tree      | 0.865        | 0.49      | 0.59   | 0.53     |
| Random Forest      | 0.920        | 0.58      | 0.49   | 0.53     |
| XGBoost            | **0.927**    | 0.58      | 0.49   | 0.53     |
| ANN                | 0.902–0.911  | 0.44–0.45 | 0.72–0.77 | 0.56   |

**Best Model:** XGBoost with ROC AUC = 0.927  

---

## Feature Importance  
- **Last call duration** was the most influential factor  
- **Previous campaign outcome** strongly indicated conversion likelihood  
- **Number of calls** contributed significantly  
- Demographic features (job, education, marital status) provided secondary influence  

---


