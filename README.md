🦟 Dengue Disease Prediction Using Machine Learning

A comprehensive machine learning pipeline for early dengue disease prediction using data preprocessing, feature engineering, ensemble learning, resampling techniques, and stacking models.

The project follows a complete end-to-end machine learning workflow, from data collection to model evaluation, with extensive exploratory data analysis and feature engineering.

📌 Project Overview

Early detection of dengue fever is essential for timely medical intervention and reducing mortality. This project develops and evaluates multiple machine learning models to classify whether a patient is Dengue Positive or Negative using clinical features.

The workflow includes:

Data preprocessing
Exploratory Data Analysis (EDA)
Feature Engineering
Feature Selection
Model Training
Hyperparameter Optimization
Cross Validation
Data Resampling
Ensemble Learning
Model Evaluation
Workflow

The project follows the above machine learning pipeline.

Project Pipeline
1. Data Collection
Import dataset
Data inspection
Data understanding
2. Data Processing

Performed preprocessing including

Handling missing values
Categorical Encoding
Numerical Encoding
Data Cleaning
3. Exploratory Data Analysis (EDA)

Performed several analyses including

Summary Statistics
Correlation Heatmap
Univariate Analysis
Bivariate Analysis
Pair Plot
Class Distribution Visualization
4. Outlier Detection

Outliers were detected using

Box Plot
Interquartile Range (IQR)

and removed before model training.

5. Feature Engineering

Feature engineering includes

Skewness Analysis
Kurtosis Analysis
Log Transformation
Feature Scaling
Feature Selection

Feature selection is performed using

Lasso (L1 Regularization)
6. Dataset Splitting

The processed dataset is divided into

80% Training Data
20% Testing Data
7. Model Development

Multiple machine learning algorithms are trained and compared.

The pipeline includes

Model Definition
Ensemble Learning
Stacking Models
Performance Comparison
8. Model Optimization

Optimization techniques include

K-Fold Cross Validation
Hyperparameter Tuning
9. Handling Class Imbalance

Several sampling techniques are applied.

Oversampling
Random Oversampling
SMOTE
Undersampling
Random Undersampling
NearMiss
10. Model Evaluation

Performance is evaluated using

Accuracy
Precision
Recall
F1 Score
ROC-AUC Curve
Confusion Matrix
11. Prediction

The trained model predicts whether a patient is

✅ Dengue Positive
❌ Dengue Negative
Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
imbalanced-learn
XGBoost
LightGBM
CatBoost
Repository Structure
├── Dataset/
├── notebooks/
├── preprocessing/
├── feature_engineering/
├── models/
├── evaluation/
├── results/
├── workflow.png
├── requirements.txt
└── README.md
Model Evaluation Metrics

The models are compared using

Accuracy
Precision
Recall
F1-score
ROC-AUC Score
Confusion Matrix

The best-performing stacking ensemble model is selected based on overall predictive performance.

Features

✔ Data Cleaning

✔ Missing Value Handling

✔ Categorical Encoding

✔ Exploratory Data Analysis

✔ Correlation Analysis

✔ Outlier Detection

✔ Feature Engineering

✔ Feature Selection using Lasso

✔ Class Imbalance Handling

✔ Hyperparameter Optimization

✔ K-Fold Cross Validation

✔ Ensemble Learning

✔ Stacking Classifier

✔ ROC-AUC Evaluation

✔ Confusion Matrix Visualization

Installation
git clone https://github.com/<username>/<repository>.git

cd <repository>

pip install -r requirements.txt
Run
python main.py

or execute the Jupyter notebook:

jupyter notebook
Future Improvements
Deep Learning-based prediction models
Explainable AI using SHAP and LIME
Real-time web application deployment
Integration with hospital information systems
Automatic feature selection pipeline
License

This project is intended for academic and research purposes.

Author

Shakera Jannat Ema

GitHub: https://github.com/shakeraema
LinkedIn: https://linkedin.com/in/shakera-jannat-ema-994932238
