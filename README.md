# 🧠 Model Comparison & Optimization – UC Berkeley Module 17

## 📌 Overview
This notebook explores the performance of four classification models—**Logistic Regression**, **K-Nearest Neighbors (KNN)**, **Decision Tree**, and **Support Vector Machine (SVM)**—on a supervised learning task. The goal is to evaluate baseline performance and then improve model accuracy and generalization through feature engineering and hyperparameter tuning.

---

## ⚙️ Problem 10: Baseline Model Comparison

### ✅ Models Evaluated
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Support Vector Machine (SVM)

### 📊 Evaluation Metrics
Each model was assessed using:
- **Training Time**
- **Training Accuracy**
- **Test Accuracy**

### 🧾 Results Summary

| Model               | Train Time (s) | Train Accuracy | Test Accuracy |
|--------------------|----------------|----------------|----------------|
| Logistic Regression| 0.53           | 0.899          | 0.901          |
| KNN                | 0.01           | 0.912          | 0.890          |
| Decision Tree      | 0.57           | 0.988          | 0.848          |
| SVM                | 196.49         | 0.904          | 0.902          |

### 🔍 Observations
- **SVM** achieved the highest test accuracy but had a significantly longer training time.
- **Decision Tree** showed signs of overfitting.
- **Logistic Regression** offered a strong balance between performance and efficiency.
- **KNN** was extremely fast but slightly underperformed on test accuracy.

---

## 🚀 Problem 11: Model Improvement Strategies

### 🔧 Techniques Explored
- **Feature Engineering**: Evaluating the relevance of features like `gender`.
- **Hyperparameter Tuning**: Using `GridSearchCV` to optimize parameters such as:
  - `n_neighbors` for KNN
  - `max_depth` for Decision Tree
- **Metric Refinement**: Moving beyond accuracy to include:
  - Precision
  - Recall
  - F1 Score
  - ROC AUC

---

## 📈 ROC Curve Visualizations

### KNN Model
![ROC Curve](images/roc_curves_comparison.png)

### Decision Tree Model
![ROC Curve – Feature Engineered](images/roc_curves_comparison_feature_engineered.png)


## 📁 File Structure
baseline_modeling_and_improvement/ 
├── model_comparison_and_optimization.ipynb # Main notebook with model comparison and tuning 
├── data/ # Training and test datasets 
├── images/                # ROC curve images
│   ├── roc_curve_comparison.png
│   └── roc_curve_comparison_feature_engineered.png
└── README.md # Project overview and documentation

---

## 🧠 Author
**Harjap Singh**  
Data Science Enthusiast | Model Optimization Specialist  
Focused on interpretability, performance tuning, and aligning models with business impact.

---

## 📌 Notes
This notebook was developed as part of UC Berkeley’s Module 17 curriculum.  
For reproducibility, all models were run using default settings unless otherwise specified.

