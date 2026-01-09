# Complex Computing Problem 

## Multi-Model Ensemble for Noisy Data Classification



**Course:** Machine Learning 

**Student Name:** Muhammad Sohaib 

**Roll No:** 22F-BSAI-40 

**Instructor:** Sir Hamza Farooqui 

**University:** Dawood University of Engineering & Technology 

---

## 📌 Project Overview

This assignment, titled **"Complex Computing Problem: Multi-Model Ensemble for Noisy Data Classification,"** focuses on designing a robust machine learning pipeline using the **Titanic Survival dataset**. The primary goal is to handle real-world data challenges—such as missing values, noise, and irrelevant features—to build a model that generalizes well and avoids overfitting.

## 🛠️ Project Workflow

### 1. Data Preprocessing

To clean the noisy Titanic dataset, the following steps were implemented:

* **Handling Missing Values:** The `Cabin` feature was removed due to excessive missing data. `Age` was imputed using the **median**, and `Embarked` was filled using the **mode**.


* **Feature Selection:** Irrelevant attributes like `Name` and `Ticket` were dropped to reduce noise.


* **Encoding & Scaling:** Categorical variables were converted via **One-Hot Encoding**. Features were scaled using **Standardization** to ensure compatibility with distance-based models like SVM.



### 2. Model Development

Three base supervised learning models were trained and evaluated using **5-fold cross-validation**:

* **Decision Tree:** Highly interpretable but prone to overfitting.


* **Naive Bayes:** Efficient but often underfits due to strong independence assumptions.


* **Support Vector Machine (SVM):** Effective in high-dimensional spaces and resistant to overfitting via regularization.



### 3. Ensemble Techniques

To improve performance over individual models, ensemble methods were applied:

* **Bagging (Bootstrap Aggregating):** Used with Decision Trees to reduce variance and improve stability.


* **Boosting (AdaBoost):** Iteratively focused on misclassified samples to reduce bias.



### 4. Performance Analysis

Models were evaluated based on **Accuracy, Precision, Recall, and F1-score**.

| Model | Accuracy | Precision | Recall | F1-Score |
| --- | --- | --- | --- | --- |
| **Decision Tree** | 0.720670 | 0.657895 | 0.675676 | 0.666667 |
| **Naive Bayes** | 0.770950 | 0.720000 | 0.729730 | 0.724832 |
| **SVM** | 0.810056 | 0.812500 | 0.702703 | 0.753623 |
| **Bagging** | 0.815642 | 0.815385 | 0.716216 | 0.762590 |
| **Boosting** | 0.798883 | 0.787879 | 0.702703 | 0.742857 |



A **Confusion Matrix** was also generated for the Boosting model to visualize specific classification errors.

## 💡 Key Conclusions

* **Preprocessing is Critical:** Handling noise and missing data is essential for model stability.


* **Ensembles Win:** Bagging and Boosting consistently outperformed individual models by improving the bias-variance trade-off.


* **Mitigating Overfitting:** While Decision Trees overfit the training data, ensemble methods and SVM regularization successfully improved generalization on the test set.



---
