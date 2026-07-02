# Network Anomaly Detection - Machine Learning Baseline Evaluation

This repository features a standalone comparative evaluation of traditional machine learning classifiers on a specific subset of network traffic data to identify intrusion signatures and anomalies.

---

## 📊 Evaluation Overview
A comprehensive side-by-side analysis was executed across multiple classification architectures evaluating the performance trade-offs between standard train/test configurations:
* **80/20 Train/Test Split Configuration**
* **90/10 Train/Test Split Configuration**

### Evaluated Frameworks
* **Linear Classifiers:** Logistic Regression, Linear Support Vector Machine (SVM)
* **Probabilistic Models:** Gaussian Naive Bayes
* **Instance-Based Models:** K-Nearest Neighbors (KNN)
* **Ensemble Learning Frameworks:** Decision Tree, Random Forest Classifier, Extra Trees Classifier

---

## 📈 Performance Summary

The metrics below highlight the cross-validation accuracies and final testing results achieved across both distribution splits:

| Model | 80/20 Test Accuracy | 90/10 Test Accuracy | 10-Fold CV Accuracy |
| :--- | :---: | :---: | :---: |
| **Extra Trees Classifier** | **95.87%** | **95.91%** | 92.78% |
| **Random Forest Classifier** | **95.87%** | **95.83%** | **92.93%** |
| **Decision Tree Classifier** | 94.96% | 94.93% | 92.30% |
| **K-Nearest Neighbors (KNN)** | 93.89% | 93.99% | 91.96% |
| **Linear SVM** | 93.12% | 93.03% | 93.03% |
| **Logistic Regression** | 93.02% | 92.96% | 92.79% |
| **Gaussian Naive Bayes** | 86.09% | 86.00% | 84.64% |

### Key Takeaways
* **Top Performers:** The ensemble learning methods (**Random Forest** and **Extra Trees**) yielded optimal testing accuracies (~95.9%) alongside balanced confusion matrices, proving highly effective at capturing sophisticated traffic anomalies.
* **Consistency:** The cross-validation (CV) scores remain remarkably tight with test sets, ensuring the preprocessing pipeline effectively mitigated overfitting.

---

## 🛠️ Environment & Implementation Details
* **Development Platform:** Visual Studio Code on Ubuntu Linux
* **Core Libraries:** `scikit-learn`, `pandas`, `numpy`, `seaborn`, `matplotlib`
* **Data Processing:** Categorical feature scaling managed via `LabelEncoder` pipelines; feature standardization optimized using `MinMaxScaler`.
