<div align="center">
  
# 🍷 White Wine Quality Prediction
  
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E.svg?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-178A9C.svg?style=flat-square)](https://xgboost.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://opensource.org/licenses/MIT)

*A machine learning project dedicated to predicting the quality of white wine based on physicochemical tests.*

</div>

---

## 📖 Overview
This repository explores multiple classification algorithms to determine which model yields the highest accuracy in predicting white wine quality ratings. From K-Nearest Neighbors to advanced Gradient Boosting algorithms, this project serves as a comprehensive guide to modeling structured tabular data.

---

## 📊 Dataset Description
The models are trained and evaluated on the **`Training_set_whitewine.csv`** dataset. It consists of **3,428 instances** and **12 variables** (11 features and 1 target label) with absolutely no missing values.

### 🧪 Physicochemical Features

| Feature | Description |
| :--- | :--- |
| **`fixed acidity`** | Nonvolatile acids involved with wine. |
| **`volatile acidity`** | Amount of acetic acid in wine (too high can lead to an unpleasant vinegar taste). |
| **`citric acid`** | Adds 'freshness' and flavor to wines. |
| **`residual sugar`** | Amount of sugar remaining after fermentation stops. |
| **`chlorides`** | Amount of salt in the wine. |
| **`free sulfur dioxide`** | Free form of SO2 that prevents microbial growth and oxidation. |
| **`total sulfur dioxide`** | Amount of free and bound forms of SO2. |
| **`density`** | Density of the wine, depending on percent alcohol and sugar content. |
| **`pH`** | Describes how acidic or basic a wine is (most wines are between 3-4). |
| **`sulphates`** | A wine additive which can contribute to sulfur dioxide gas levels. |
| **`alcohol`** | Percent alcohol content of the wine. |

### 🎯 Target Label
> **`quality`**: A score representing the quality of the white wine (ranging from **3 to 9**).

---

## 📂 Project Structure
The repository is structured around several Jupyter Notebooks, each focusing on a different modeling approach:

- 🌟 **`improvedaccuracy.ipynb`** <br/> A comprehensive notebook that conducts Exploratory Data Analysis (EDA) and applies multiple machine learning algorithms including Random Forest, Gradient Boosting, XGBoost, Logistic Regression, KNN, and SVM. It utilizes **SMOTE** (Synthetic Minority Over-sampling Technique) to handle class imbalances and improve overall predictive accuracy.
- 📉 **`KNN.ipynb`** <br/> Focused implementation and evaluation of the K-Nearest Neighbors (KNN) classifier.
- 📈 **`LR.ipynb`** <br/> Focused implementation and evaluation of the Logistic Regression model.
- 🔮 **`SVM.ipynb`** <br/> Focused implementation and evaluation of the Support Vector Machine (SVM) classifier.
- 📄 **`vertopal.com_improvedaccuracy (1).pdf`** <br/> A PDF export containing the findings and visualizations from the improved accuracy notebook.

---

## 🛠️ Technologies Used
- **Data Manipulation**: Pandas, NumPy
- **Data Visualization**: Matplotlib, Seaborn
- **Machine Learning**: Scikit-Learn (Logistic Regression, KNN, SVM, Random Forest, Gradient Boosting)
- **Advanced Boosting**: XGBoost
- **Imbalance Handling**: Imbalanced-Learn (`imblearn`)

---

## 🚀 How to Run

**1. Clone the repository**
```bash
git clone https://github.com/your-username/white-wine-testing.git
cd white-wine-testing
```

**2. Install required dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn
```

**3. Launch Jupyter Notebook**
```bash
jupyter notebook
```

**4. Explore**
> Open any of the `.ipynb` files (e.g., `improvedaccuracy.ipynb`) and run the cells sequentially to see the data analysis and model training in action!

---
<div align="center">
  <i>Happy Modeling! 🍷✨</i>
</div>
