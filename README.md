# Heart Disease Prediction using Machine Learning

## Project Overview
This project implements a **Random Forest Classifier** to predict the likelihood of heart disease based on clinical data. 
The workflow includes data preprocessing, exploratory analysis, model comparison, hyperparameter tuning, and final evaluation. The model emphasizes **recall**, prioritizing the identification of at-risk patients while maintaining high overall accuracy.

---

## Dataset
- Contains 13 clinical features such as cp (chest pain type), thalach (maximum heart rate), oldpeak (ST depression), and others. 
- Target: presence (1) or absence (0) of heart disease.  
- Split: **80% training / 20% testing**.
- The dataset is balanced, ensuring reliable evaluation across both classes.

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/Batouls1/Heart_Disease_Classifier
cd Heart_Disease_Classifier
```
2. Install dependencies:
```bash
pip install -r requirements.txt
```
3. Open the notebook (in Jupyter Notebook or VS Code):
```bash
heart_disease_classifier.ipynb
```
4. Run all cells to reproduce data preprocessing, model training, and evaluation.

---

## Key Metrics (Test Set)

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 0.89  |
| Precision | 0.879 |
| Recall    | 0.906 |
| F1-score  | 0.892 |
| AUC       | 0.93  |


---

## Final Summary

The tuned Random Forest Classifier achieved strong and balanced performance in predicting heart disease.
It successfully identified most at-risk patients while minimizing false positives.
Although tree-based models are less interpretable than linear ones, feature importance scores highlight key predictors (e.g., chest pain, max heart rate, and ST depression), providing valuable clinical insights.
