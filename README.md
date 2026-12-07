# 🏠 Dragon Real Estates – House Price Prediction

A Machine Learning regression project that predicts house prices using housing-related features. The project explores multiple regression algorithms, compares their performance, and selects the best-performing model using evaluation metrics.

## 📌 Project Overview

Dragon Real Estates is a house price prediction project developed using Python and Scikit-learn.

The objective is to build a machine learning model that estimates house prices based on factors such as crime rate, number of rooms, property tax, pupil-teacher ratio, and other neighborhood characteristics.

Three regression algorithms were implemented and evaluated to identify the best-performing model.

## 🎯 Objectives

- Analyze and understand the housing dataset.
- Perform data cleaning and exploratory data analysis (EDA).
- Prepare features using a preprocessing pipeline.
- Train and compare multiple regression algorithms.
- Evaluate model performance using RMSE, MAE, and R².
- Save the trained model using Joblib.
- Make predictions on unseen test data.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib
- **Machine Learning:** Scikit-learn
- **Model Persistence:** Joblib
- **Development Environment:** Jupyter Notebook

## 📂 Dataset Information

The project uses a housing dataset containing property and neighborhood-related attributes.

### Input Features

| Feature | Description |
|---|---|
| CRIM | Per capita crime rate |
| ZN | Residential land zoned for large lots |
| INDUS | Non-retail business acres |
| CHAS | Charles River dummy variable |
| NOX | Nitric oxide concentration |
| RM | Average number of rooms |
| AGE | Proportion of older owner-occupied units |
| DIS | Distance to employment centers |
| RAD | Accessibility to radial highways |
| TAX | Property tax rate |
| PTRATIO | Pupil-teacher ratio |
| B | Dataset-specific demographic feature |
| LSTAT | Lower-status population percentage |

**Target Variable:** `MEDV` – Median owner-occupied home value in the dataset.

## ⚙️ Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Train-Test Splitting
6. Feature Scaling and Missing Value Handling
7. Model Training
8. Model Evaluation and Comparison
9. Hyperparameter Tuning using GridSearchCV
10. Model Saving and Testing

## 🤖 Machine Learning Algorithms

Three regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## 📊 Model Evaluation Results

The models were evaluated using the test dataset.

| Model | RMSE ↓ | MAE ↓ | R² Score ↑ |
|---|---:|---:|---:|
| Linear Regression | 4.1438 | — | 0.7573 |
| Decision Tree | 4.1202 | — | 0.7600 |
| Random Forest | **2.9482** | **2.1145** | **0.8771** |

### 🏆 Best Performing Model: Random Forest Regressor

The Random Forest Regressor achieved the best test performance among the three algorithms.

- **RMSE:** 2.9482
- **MAE:** 2.1145
- **R² Score:** 0.8771

The model explains approximately 87.71% of the variation in the target variable on the test dataset.

Hyperparameter tuning was also explored using GridSearchCV. The initial tuned model did not outperform the original Random Forest model, so the original model was retained as the preferred model.

## 💾 Model Saving

The trained model and preprocessing pipeline were saved using Joblib.

```python
import joblib

joblib.dump(model, 'random_forest.pkl')
joblib.dump(my_pipeline, 'preprocessing_pipeline.pkl')
```

A complete prediction pipeline was also created:

```python
joblib.dump(
    final_pipeline,
    'dragon_real_estates_model.pkl'
)
```

This combines preprocessing and prediction into a single pipeline.

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
```

### 2. Navigate to the project directory

```bash
cd Dragon-Real-Estates
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn joblib jupyter
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the notebooks

- `Dragon Real Estates.ipynb` – Data analysis, preprocessing and model training.
- `Model Testing.ipynb` – Model loading, prediction and evaluation.

## 🔮 Making Predictions

Load the complete saved pipeline and provide raw input features:

```python
import joblib
import pandas as pd

model = joblib.load(
    'dragon_real_estates_model.pkl'
)

prediction = model.predict(new_house_data)

print("Predicted House Price:", prediction[0])
```

Here, `new_house_data` must be a Pandas DataFrame containing the same feature columns and order used during model training.

## 📁 Project Structure

```text
Dragon-Real-Estates/
│
├── data.csv
├── test_set.csv
│
├── Dragon Real Estates.ipynb
├── Model Testing.ipynb
│
├── linear_regression.pkl
├── decision_tree.pkl
├── random_forest.pkl
├── preprocessing_pipeline.pkl
├── dragon_real_estates_model.pkl
│
├── README.md
└── requirements.txt
```

## 📚 Key Learnings

- Practical understanding of supervised machine learning.
- Data preprocessing and feature engineering.
- Regression model implementation and comparison.
- Model evaluation using regression metrics.
- Hyperparameter tuning with GridSearchCV.
- Saving and loading trained ML models.
- Building reusable Scikit-learn prediction pipelines.

## ⚠️ Dataset Limitation

If using the original Boston Housing dataset, its target values are historical and have known limitations, including an upper cap on `MEDV`. Predictions should be treated as estimates within the dataset's context, not as current real-estate market valuations.

## 👨‍💻 Author

**Suvajit De**

- GitHub: [Add your GitHub profile link]
- LinkedIn: [Add your LinkedIn profile link]

---

⭐ If you find this project useful, consider giving the repository a star.