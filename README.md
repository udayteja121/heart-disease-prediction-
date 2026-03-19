### ❤️ Project Overview

* Built a **Heart Disease Prediction system** using multiple Machine Learning algorithms.
* Used the **Cleveland Heart Disease dataset** for training and evaluation.
* Compared performance of different models to identify the best one.

---

### 📊 Dataset & Features

* Dataset loaded using **Pandas** (`cleveland.csv`).
* Features include:

  * Age
  * Sex
  * Chest Pain Type (cp)
  * Resting Blood Pressure (trestbps)
  * Cholesterol (chol)
  * Fasting Blood Sugar (fbs)
  * Rest ECG (restecg)
  * Max Heart Rate (thalach)
  * Exercise Induced Angina (exang)
  * Oldpeak
  * Slope
  * Number of Major Vessels (ca)
  * Thalassemia (thal)

---

### 🧹 Data Preprocessing

* Renamed dataset columns for better readability.
* Converted target variable into **binary classification (0 = No disease, 1 = Disease)**.
* Encoded categorical variables:

  * Sex → male (1), female (0)
* Handled missing values:

  * Filled `thal` and `ca` using mean values.
* Applied **Standard Scaling** for feature normalization (for SVM).

---

### 📈 Data Visualization

* Used **Seaborn & Matplotlib** for exploratory analysis:

  * Distribution of age vs target class.
  * Relationship between age, sex, and heart disease.

---

### 🤖 Machine Learning Models Used

Implemented and compared multiple algorithms:

* Support Vector Machine (SVM)
* Naive Bayes (GaussianNB)
* Logistic Regression
* Decision Tree
* Random Forest
* LightGBM
* XGBoost

---

### 📊 Model Evaluation

* Used **train-test split (80:20)**.
* Evaluated models using:

  * Confusion Matrix
  * Accuracy (Train & Test)

---

### 📌 Key Highlights

* Compared multiple ML models in one pipeline.
* Applied both **traditional ML models and boosting techniques**.
* Implemented threshold-based classification for LightGBM.
* Demonstrated overfitting/underfitting by comparing train vs test accuracy.

---

### 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* LightGBM
* XGBoost

---

### 🚀 How to Run

* Install dependencies:

  ```bash
  pip install pandas numpy scikit-learn matplotlib seaborn lightgbm xgboost
  ```
* Place `cleveland.csv` in the project directory.
* Run the script:

  ```bash
  python your_script_name.py
  ```
