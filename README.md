# Sampling Techniques and Model Evaluation

## Overview
This project demonstrates the implementation of various **sampling techniques** and **machine learning models** to address class imbalance and evaluate model performance. The primary objective is to analyze how different sampling strategies influence model accuracy and to determine the most effective sampling–model combination.

---

## Steps Implemented

### 1️. Dataset Balancing
- **Minority Class Upsampling** was performed using `sklearn.utils.resample`.
- This step balances the dataset by increasing the number of minority class samples, reducing bias in model predictions.

---

### 2️. Sampling Techniques
Five different sampling techniques were applied to create multiple subsets of the balanced dataset:

- **Random Sampling**  
  Randomly selects 20% of the dataset.

- **Stratified Sampling**  
  Uses `train_test_split` with the `stratify` parameter to preserve class distribution.

- **Systematic Sampling**  
  Selects every 5th record from the dataset.

- **Cluster Sampling**  
  Groups data based on the `Time` feature and selects one sample from each cluster.

- **Bootstrap Sampling**  
  Samples data **with replacement** from the balanced dataset to assess model stability and variance.

---

### 3️. Machine Learning Models
The following classification models were trained and evaluated on each sampled dataset:

- Random Forest Classifier  
- Logistic Regression  
- Support Vector Machine (SVM)  
- Decision Tree Classifier  
- K-Nearest Neighbors (KNN)

---

### 4️. Model Evaluation
- Models were evaluated using **Accuracy**, which served as the primary metric for comparing performance across different sampling techniques.

---

## Results

### Accuracy Comparison Across Sampling Techniques

| Sample   | RandomForest | LogisticRegression | SVM      | DecisionTree | KNN      |
|---------|--------------|--------------------|----------|--------------|----------|
| Sample1 | 1.000000     | 0.950820           | 0.622951 | 0.983607     | 0.901639 |
| Sample2 | 1.000000     | 0.885246           | 0.754098 | 0.983607     | 0.918033 |
| Sample3 | 0.983871     | 0.887097           | 0.758065 | 0.935484     | 0.919355 |
| Sample4 | 0.951807     | 0.951807           | 0.951807 | 0.939759     | 0.951807 |
| Sample5 | 1.000000     | 0.941176           | 0.722222 | 0.996732     | 0.983660 |

---

##  Best Model and Sampling Technique
- **Best Sampling Technique:** Sample1 (Random Sampling)
- **Best Model:** Random Forest Classifier
- **Best Accuracy Achieved:** **1.00**

---

##  Conclusion
This project highlights the importance of dataset balancing and the impact of different sampling techniques on model performance. Among all evaluated combinations, **Random Sampling combined with the Random Forest classifier** achieved the highest accuracy. The results demonstrate that selecting an appropriate sampling strategy plays a crucial role in building effective machine learning models for imbalanced datasets.

---

