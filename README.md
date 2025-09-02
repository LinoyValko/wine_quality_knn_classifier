# Wine Quality Classification – KNN Model & Data Exploration  
Introduction to Machine Learning | Assignment 1  

## Project Description

This assignment explores the **Wine Quality Dataset** using exploratory data analysis, feature engineering, and K-Nearest Neighbors (KNN) classification.  
It was submitted as part of the "Introduction to Machine Learning" course.

I applied preprocessing, built a binary classification model using KNN, and optimized hyperparameters based on accuracy.

---

## Dataset: Wine Quality Dataset

- Source: [Kaggle](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset)
- Contains physicochemical properties of red and white wines (we used one file).
- Key Features:  
  `fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `alcohol`, etc.
- Target:  
  `quality` (originally a multi-class score, later converted to binary classification)

---

## Tasks Completed

### 1. Data Loading & Initial Exploration
- Loaded `.csv` into pandas DataFrame
- Displayed head, shape, basic statistics
- Checked for missing values (none found)

### 2. Feature Engineering
- Created `Total_Acidity` = `fixed acidity` + `volatile acidity`
- Converted `quality` into binary target:
  - "Good wine" if quality ≥ 6
  - "Bad wine" if quality < 6

### 3. Data Visualization
- Barplot of wine quality distribution
- Histogram of alcohol content
- Scatter plot of `volatile acidity` vs. `citric acid`
- Heatmap of correlation matrix

### 4. Model Building – KNN
- Split the dataset into train/test
- Built and evaluated a KNN model
- Used accuracy as the main metric

### 5. Hyperparameter Tuning
- Ran loop over different `k` values (1–30)
- Plotted accuracy vs. `k`
- Selected optimal `k` based on best accuracy

### 6. Final Prediction
- Used the model to predict wine quality for a **new sample row**.

---

## Libraries Used

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

Install them using:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn




