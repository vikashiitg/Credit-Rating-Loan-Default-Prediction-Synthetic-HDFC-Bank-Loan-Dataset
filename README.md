# Credit Rating & Loan Default Prediction — Synthetic HDFC Bank Dataset
# Project Overview
This project simulates HDFC Bank’s retail loan portfolio and builds a Credit Rating & Loan Default Prediction model using machine learning.
A fully synthetic dataset is generated to resemble real-world banking data (loan types, credit scores, income levels, etc.), followed by logistic regression modeling to estimate the probability of default (PD) and derive credit rating bands (A–E).


# Key Steps
1. Data Generation
A synthetic dataset of 10,000 loan records was created to mimic HDFC Bank’s retail exposure.
Loan types: Home, Vehicle, Personal, Business, Credit Card, Education, Agriculture
Borrower features: Income, Credit Score, Tenure, Loan Amount
Default probabilities adjusted for income and credit score risk

2. Feature Engineering & Modeling
One-hot encoding for categorical variables
Standardization of numerical features
Train/Test split (80:20) using stratified sampling
Logistic Regression used to estimate Probability of Default (PD)

3. Credit Rating Assignment
PDs are converted into Rating Bands (A–E) using defined cut-offs.

Band	   PD Range      	 Risk Level
A	       0–2%	            Excellent
B	       2–5%	             Good
C	       5–15%	          Moderate
D	       15–50%	           High
E	       50–100%      	Very High


4. Model Evaluation
ROC–AUC Score for model discrimination power
Classification Report (Precision, Recall, F1)
Rating Band Summary showing:
Count of loans per band
Actual vs predicted default rate consistency


5 Visualizations
Default Rate by Loan Type – identifies high-risk products (e.g., Agriculture, Credit Card).
Credit Score Distribution – assesses borrower quality mix.
Predicted Default Probability Distribution – shows model’s PD spread across the portfolio.
