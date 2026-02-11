# Supervised Learning: Mobile Price Classification Study

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

This repository contains a comprehensive comparative study of multiple **Supervised Learning** algorithms. The project was originally developed as part of the **Machine Learning I** coursework at **Universidad Politécnica de Madrid (UPM)** and has been refactored for this portfolio.

## Project overview

The objective of this project is to build and optimize a predictive model capable of classifying mobile phones into price ranges based on their internal specifications (RAM, Battery Power, Pixel Quality, etc.).

The analysis emphasizes **statistical rigor** over simple accuracy, employing extensive data preprocessing, feature engineering, and hyperparameter tuning using **Cross-Validation**.

## Methodologies & Models

The following algorithms were implemented, tuned, and compared:

1.  **Logistic Regression** (Baseline model for linearity check).
2.  **Support Vector Machines (SVM)** (Testing RBF and Linear kernels).
3.  **K-Nearest Neighbors (KNN)** (Distance-based classification).
4.  **Decision Trees** (Rule-based interpretability).

### Key techniques:
* **Data Preprocessing:** Missing value imputation, standard scaling, and categorical encoding.
* **Model Selection:** **10-Fold Cross-Validation** to ensure model robustness and avoid overfitting.
* **Hyperparameter Tuning:** Grid Search strategies to optimize regularization (C), kernel coefficients (gamma), and neighbors (k).

---

## Visual analysis & Results

Below are the key visualizations generated during the analysis.

### 1. Decision Boundaries (Linear vs Non-Linear)
Visualizing how the Logistic Regression separates classes based on the two most important features (RAM vs Battery Power). This highlights the linearity assumption of the baseline model.

![Decision Boundaries](images/decision_boundaries_2d.png)

### 2. Feature Importance (Logistic Regression)
Identifying the most influential drivers for price prediction. As shown, **RAM** and **Battery Power** are the dominant factors.

![Feature Importance](images/feature_importance_logreg.png)

### 3. Hyperparameter Optimization (KNN)
Using the "Elbow Method" to find the optimal number of neighbors (`k`). We minimize the error rate without increasing model complexity unnecessarily.

![KNN Optimization](images/knn_optimization_k_value.png)

### 4. Model Evaluation (Confusion Matrix)
Final performance of the best-selected model (Logistic Regression) on the test set. The diagonal elements represent correct predictions across all price classes.

![Confusion Matrix](images/confusion_matrix_logreg.png)

---

## Project structure

```text
supervised-learning-classification/
│
├── notebooks/
│   └── analysis_report.ipynb        # Main Jupyter Notebook with code and commentary
│
├── docs/
│   └── Report_Spanish.pdf           # Original academic report (in Spanish)
│
├── data/
│   └── train.csv                    # Dataset file
│
├── images/                          # Generated visualizations
│   ├── confusion_matrix_logreg.png
│   ├── decision_boundaries_2d.png
│   ├── feature_importance_logreg.png
│   └── knn_optimization_k_value.png
│
├── requirements.txt                 # Dependencies to run the project
└── README.md                        # Project documentation

```

## Installation & Usage

To run this analysis locally:

1. **Clone the repository:**
```bash
git clone [https://github.com/abdel-aarourou/supervised-learning-study.git](https://github.com/abdel-aarourou/supervised-learning-study.git)

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Run the Notebook:**
```bash
jupyter notebook notebooks/analysis_report.ipynb

```



## Author

**Abdelaziz Aarourou Uarda**

* **Institution:** Universidad Politécnica de Madrid (UPM)
* **Contact:** [LinkedIn](https://www.linkedin.com/in/abdelaziz-aarourou-uarda-15051527b/)

## Additional documentation

For a deep dive into the theoretical framework and mathematical justifications (in Spanish), you can verify the original academic report:

* [Download Project Report (Spanish)](docs/Report_Spanish.pdf)

> *Note: Originally developed as academic coursework. This repository represents the author's refactored and documented version of the study.*