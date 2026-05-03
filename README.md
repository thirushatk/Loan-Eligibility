🏦 Loan Eligibility Prediction System

🚀 Machine Learning for Automated Loan Approval Decisioning

📌 Overview

This project builds a Loan Eligibility Prediction System using machine learning to automate loan approval decisions. It analyzes applicant data and predicts whether a loan should be approved, improving consistency and efficiency in financial decision-making.

The system demonstrates an end-to-end ML pipeline, including data preprocessing, imbalance handling, model training, and evaluation.

🎯 Key Highlights
End-to-end ML pipeline implementation
Real-world data preprocessing & feature engineering
Class imbalance handling using oversampling
Comparison of traditional ML (SVM) vs boosting (XGBoost)
Performance evaluation using multiple metrics
🧠 Problem Statement

Manual loan approval is:

time-consuming
inconsistent
prone to bias

This system uses ML models to:

standardize decision-making
improve processing speed
support data-driven lending
📊 Dataset

Features used:

Gender
Marital Status
Applicant Income
Loan Amount
Loan Status (Target Variable)

🔧 Data Preprocessing Pipeline
Dropped irrelevant features
Handled missing values
Removed extreme outliers
Applied Label Encoding
Balanced dataset using RandomOverSampler
Normalized features using StandardScaler

📈 Exploratory Data Analysis (EDA)
Distribution plots (income & loan amount)
Categorical analysis (Gender, Marital Status)
Box plots for outlier detection
Correlation heatmap

⚙️ Model Architecture
🔹 1. Support Vector Machine (SVM)
Kernel: RBF
Used as baseline model
🔹 2. XGBoost Classifier
Gradient boosting approach
Handles non-linearity and feature importance

📊 Model Performance
Model	Metric	Score
SVM	Training ROC-AUC	~0.63
SVM	Validation ROC-AUC	~0.48
XGBoost	Accuracy	~68%

📌 Observation:

XGBoost performs better than SVM
Dataset imbalance affects prediction quality
Model shows bias toward majority class

🛠️ Tech Stack
Language: Python
Data Processing: Pandas, NumPy
ML Models: Scikit-learn, XGBoost
Visualization: Matplotlib, Seaborn
Imbalance Handling: Imbalanced-learn

▶️ How to Run
git clone https://github.com/yourusername/loan-eligibility.git
cd loan-eligibility
pip install -r requirements.txt
python main.py

🔍 Workflow
Data → Preprocessing → Feature Engineering → Model Training → Evaluation → Prediction
⚠️ Limitations
Dataset imbalance impacts fairness
Limited features reduce predictive power
Model bias toward majority class

🔮 Future Improvements
Hyperparameter tuning (GridSearchCV)
Add advanced models (LightGBM, Neural Networks)
Feature engineering improvements
Model explainability (SHAP / LIME)
Deploy as API (FastAPI / Flask)
Build UI dashboard

📌 Impact

This project demonstrates:

practical ML system design
handling real-world data issues
model comparison & evaluation
production-ready thinking
👤 Author

Thirusha TK
AI Engineer | Machine Learning | Generative AI
📍 Dubai, UAE
