# 🎮 GamePulse AI — Video Game Sales Prediction & Market Intelligence

**Predicting video game sales through Artificial Intelligence, Machine Learning, and Data Analytics.**

## 📌 Project Overview

GamePulse AI is a machine learning project designed to analyze historical video game sales, identify gaming market trends, and predict global sales based on platform, genre, release year, and publisher.

## 🚨 Problem Statement

Predicting video game sales is challenging due to changing consumer preferences, market competition, and gaming industry trends. This project uses historical data and machine learning to identify sales patterns and estimate commercial performance.

## 🎯 Project Objectives

- Analyze video game sales and market trends.
- Perform data preprocessing and exploratory data analysis.
- Predict global video game sales.
- Compare and optimize machine learning models.
- Categorize games into high-sales and low-sales categories.
- Evaluate and export the best-performing model.

## 📊 Dataset Description

**Dataset:** `vgsales.csv`

| Property | Value |
|---|---|
| Total records | 16,598 |
| Total attributes | 11 |
| Target variable | Global_Sales |
| Problem type | Regression |
| Sales unit | Millions |

**Key Features:** Platform, genre, release year, publisher, and regional sales information.

## ⚙️ System Architecture

```mermaid
flowchart TD
    A[Video Game Dataset] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Engineering]
    D --> E[Train-Test Split]
    E --> F[Machine Learning Models]
    F --> G[Cross-Validation]
    G --> H[Hyperparameter Tuning]
    H --> I[Model Evaluation]
    I --> J[Best Model Selection]
    J --> K[Sales Prediction]
    J --> L[Model Export]
```

## 🧠 How the System Works

1. **Data Collection:** Load and inspect historical video game sales data.
2. **Data Preprocessing:** Handle missing values, duplicates, and categorical attributes.
3. **Exploratory Data Analysis:** Analyze genre, platform, year, and sales trends.
4. **Feature Engineering:** Select predictive features and apply one-hot encoding.
5. **Model Training:** Train regression models using an 80:20 train-test split.
6. **Model Optimization:** Apply GridSearchCV and 5-Fold Cross-Validation.
7. **Model Evaluation:** Compare model performance and select the best model.
8. **Prediction & Export:** Predict global sales, categorize results, and export the trained model.

## 🤖 Machine Learning Algorithms

| Algorithm | Purpose |
|---|---|
| Linear Regression | Baseline sales prediction |
| Decision Tree | Nonlinear pattern identification |
| Random Forest | Ensemble-based sales prediction |

## 🚀 Key Features

- Global video game sales prediction
- Gaming market intelligence
- Automated data preprocessing
- Statistical data visualization
- High and low sales categorization
- Hyperparameter optimization
- Machine learning model comparison
- Model and evaluation report export

## 🛠️ Technology Stack

- **Programming:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Optimization:** GridSearchCV, KFold
- **Visualization:** Matplotlib, Seaborn
- **Model Serialization:** Joblib
- **Development:** Google Colab, Jupyter Notebook
- **Version Control:** GitHub

## 📈 Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Precision, Recall and F1-Score
- Confusion Matrix

## 🏆 Model Performance

| Model | MAE | R² Score |
|---|---:|---:|
| Linear Regression | 0.5590 | 0.0895 |
| Tuned Decision Tree | 0.5464 | 0.0598 |
| Tuned Random Forest | 0.5183 | 0.1120 |

**Best Model:** Tuned Random Forest Regressor.

## 🌍 Real-World Applications

- Gaming industry analytics
- Video game publisher decision support
- Commercial sales estimation
- Gaming market trend analysis
- Platform and genre performance
