Employee Attrition Prediction Using Machine Learning
====================================================

This project explores the application of machine learning to predict employee attrition and identify the major factors influencing it. Employee attrition, whether voluntary or involuntary, has a significant impact on organizations, which invest heavily in hiring and training. By leveraging predictive models, HR teams can gain insights into attrition patterns and improve retention strategies.

Introduction
------------

The goal of this project is to predict whether an employee will leave the company and to evaluate the effectiveness of various classification models. The models are assessed using **Accuracy, Precision, Recall, and F1 Score**, ensuring a balanced view of performance beyond accuracy alone.

Methodology
-----------

We trained and evaluated **nine supervised classification models**:

1.  Logistic Regression (LR)

2.  Naive Bayes (NB)

3.  Decision Tree (DT)

4.  Random Forest (RF)

5.  AdaBoost

6.  Support Vector Machine (SVM)

7.  Linear Discriminant Analysis (LDA)

8.  K-Nearest Neighbors (KNN)

9.  Multilayer Perceptron (MLP)

To improve results, we experimented with different dataset variations including undersampling, oversampling, and applying **Principal Component Analysis (PCA)**. Hyperparameter tuning was performed using **GridSearchCV** and **RandomizedSearchCV**, along with **5-fold cross-validation** to ensure robustness.

Dataset
-------

The dataset used is the **IBM HR Analytics Employee Attrition dataset** from Kaggle, containing 1,470 employee records with 35 features (numerical and categorical). This dataset captures demographic, workplace, and performance-related factors that can influence attrition.

Results
-------

The performance of the models under different dataset variations is summarized below.

### Table 2. Classification Scores for Imbalanced Data

<img src="Images/imbalanced_metrics.png" height="300">

### Table 3. Classification Scores for Undersampled Data with PCA

<img src="Images/pca_undersampled.png" height="300">

### Table 4. Classification Scores for Oversampled Data with PCA

<img src="Images/pca_oversampled.png" height="300">

#### Best Performing Model

The **Random Forest classifier with oversampling and PCA** achieved the best overall performance, with very high accuracy and balanced precision-recall tradeoff. This highlights the model's robustness and suitability for tackling the employee attrition prediction problem.

Instructions to Run
-------------------

You can run this project using **Google Colab** or locally with **Jupyter Notebook**.

**Steps (Google Colab):**

1.  Upload the dataset to the notebook environment.

2.  Navigate to *Runtime → Run all* or *Restart and run all*.

Libraries Used
--------------

-   [Numpy](https://numpy.org/)

-   [Pandas](https://pandas.pydata.org/)

-   [Matplotlib](https://matplotlib.org/)

-   [Seaborn](https://seaborn.pydata.org/)

-   [Scikit-learn](https://scikit-learn.org/stable/index.html)