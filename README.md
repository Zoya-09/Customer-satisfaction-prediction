# ✈️ Airline Customer Satisfaction Prediction
# 📌 Overview
- This project was developed as part of a case study to predict airline customer satisfaction.
- Using machine learning models, the project explores how flight details, and service ratings influence customer satisfaction levels.
- Two models were trained and compared:
- Logistic Regression – interpretable baseline model (~90% accuracy).
- Random Forest – higher performance (~99% accuracy) but with possible overfitting.

# 📊 Dataset
- The dataset was provided as part of a case study and is not included in this repository.
- Features: passenger demographics, flight details, and service ratings.
- Target variable: Customer Satisfaction (Satisfied / Neutral or Dissatisfied).
- A small sample_data is included in this repository for demonstration purposes only.

# 🛠️ Methodology
- Data preprocessing (handling missing values & encoding categorical variables).
- Exploratory Data Analysis (EDA) to understand key patterns and correlations.
- Model training using Logistic Regression and Random Forest.
- Evaluation with accuracy, confusion matrix, and classification report.

# 📈 Results
🔹 Logistic Regression
- Accuracy: 89.9%
- Precision/Recall (Satisfied class): 0.93 / 0.95
- Strong generalization but weaker performance on “Dissatisfied” class.

🔹 Random Forest
- Accuracy: 98.9%
- Precision/Recall (Satisfied class): 0.99 / 1.00
- Excellent performance but may indicate overfitting.


# 📌 Observations
- Random Forest outperformed Logistic Regression significantly.
- Logistic Regression is interpretable and provides a reliable baseline.

# Future improvements:
- Validate with unseen real-world data
- Apply regularization and feature selection
- Experiment with additional algorithms

# 🧰 Tech Stack
- Python (pandas, numpy, scikit-learn)
- Matplotlib & Seaborn
- Jupyter Notebook
