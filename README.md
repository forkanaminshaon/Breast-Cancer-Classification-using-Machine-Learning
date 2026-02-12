# Breast Cancer Classification using Machine Learning 🧠 

## 📌 Project Overview

This project builds a machine learning classification model to predict whether a tumor is **Malignant (M)** or **Benign (B)** using the Breast Cancer Wisconsin Diagnostic dataset.

The objective was to develop a model achieving **≥ 85% accuracy**.  
The final tuned model achieved **97.36% accuracy** on unseen test data.

---

## 📂 Project Structure

```
breast-cancer-classification/
│
├── data/
│   ├── raw/
│   │   └── data.csv
│
├── notebooks/
│   └── 01_exploratory_data_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   ├── evaluate.py
│
├── models/
│   └── best_model.pkl
│
├── reports/
│   └── figures/
│
├── requirements.txt
├── main.py
└── README.md
```

---

## 📊 Dataset Information

- Total Samples: 569  
- Features: 30 numerical features  
- Target Variable: `diagnosis`  
  - M = Malignant  
  - B = Benign  
- Source: Breast Cancer Wisconsin Diagnostic Dataset

---

## 🔍 Workflow

1. Data Preprocessing  
2. Exploratory Data Analysis  
3. Feature Scaling  
4. Model Training (Logistic Regression & Random Forest)  
5. Hyperparameter Tuning with GridSearchCV  
6. Model Evaluation

---

## 🏆 Final Results

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 96.49% |
| Random Forest | 97.36% |
| Tuned Random Forest | **97.36%** |

✅ **Target Achieved: ≥ 85% Accuracy**

---

## 📈 Classification Report (Best Model)

- Precision: up to 1.00  
- Recall: up to 1.00  
- F1-score: 0.97  
- Overall Accuracy: **97%**

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/forkanaminshaon/breast-cancer-classification.git
cd breast-cancer-classification
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🚀 Run the Project

```bash
python main.py
```

---

## 🧪 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn

---

## 📌 Key Learning Outcomes

- End-to-end ML pipeline development  
- Data cleaning and preprocessing  
- Model comparison and tuning  
- Performance evaluation using classification metrics

---

## 📎 Future Improvements

- Add SHAP explainability  
- Deploy using Streamlit  
- Add cross-validation performance curves  
- Dockerize the project  
- Model versioning and CI/CD

---

## 👤 Author

**Forkan Amin (forkanaminshaon)**  

Data Science & Machine Learning Enthusiast

---

## ⭐ If you found this project useful, please give it a star!
