# Diabetes Disease Risk Prediction

### Using Machine Learning

*Machine Learning – Project Based Learning (PBL)*

A Machine Learning project focused on predicting the likelihood of diabetes using patient health parameters and multiple classification algorithms.

## Academic Information

|Field|Details|
|-|-|
|University|Brainware University|
|Course|BCA MAWT|
|Student Name|Aditya Patra|
|Student Code|BWU/BCM/24/028|
|Subject|Machine Learning|
|Project Type|Project Based Learning (PBL)|
|Project Topic|Diabetes Disease Risk Prediction|

## Project Overview

Diabetes is a chronic health condition that affects how the body regulates blood glucose levels.

This project uses Machine Learning techniques to analyze patient health data and predict the likelihood of diabetes based on various medical parameters.

The project trains and compares multiple classification algorithms to evaluate their performance.

## Objectives

* Analyze patient health data related to diabetes.
* Perform data cleaning and preprocessing.
* Handle missing and invalid measurement values.
* Train multiple Machine Learning classification models.
* Compare model performance using evaluation metrics.
* Identify the best-performing model.
* Generate sample diabetes predictions.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Joblib
* Google Colab / Jupyter Notebook

## Dataset

**Pima Indians Diabetes Dataset**

The dataset contains 768 patient records and 9 columns, including 8 input features and one target column (Outcome).

Source: [Kaggle – Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)

### Dataset Features

1. Pregnancies
2. Glucose
3. Blood Pressure
4. Skin Thickness
5. Insulin
6. BMI
7. Diabetes Pedigree Function
8. Age
9. Outcome (Target Variable)

## Machine Learning Algorithms

### 1\. Logistic Regression

* Median-based missing-value imputation.
* StandardScaler for feature scaling.

### 2\. Random Forest Classifier

* Ensemble-based classification.
* Missing-value imputation.

### 3\. Decision Tree Classifier

* Tree-based classification.
* Missing-value imputation.

## Project Workflow

1. Dataset loading
2. Data exploration and visualization
3. Data cleaning and preprocessing
4. Handling missing values
5. Training and testing split (80:20)
6. Training multiple classification models
7. Model performance comparison
8. Best model selection
9. Confusion matrix visualization
10. ROC curve analysis
11. Sample diabetes prediction
12. Saving the trained model

## Model Evaluation

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Confusion Matrix
* ROC Curve

Actual model performance results are generated when the notebook is executed.

## Model Saving

The selected model is saved using Joblib.

**Saved Model:** `diabetes\_prediction\_model.pkl`

## How to Run

1. Download or clone this repository.
2. Open `Diabetes\_Prediction\_ML\_Project.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the `diabetes.csv` dataset.
4. Run all notebook cells sequentially.
5. View model comparison, evaluation graphs and sample predictions.

## Repository Structure

```text
diabetes-prediction-ml/
│
├── pbl.ipynb
├── README.md
├── diabetes.csv
└── diabetes\_prediction\_model (1).pkl
```

## Disclaimer

This project is developed for educational purposes only. It is not a substitute for professional medical diagnosis.

\---

**Developed by:** Smriti Jana
**Student Code:** BWU/BCM/24/007
**Course:** BCA MAWT
**Brainware University**

*Machine Learning – Project Based Learning (PBL)*

