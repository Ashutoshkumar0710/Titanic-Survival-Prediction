# 🛳 Titanic Survival Prediction - Minor Project 1

## 🎯 Objective
The goal of this project is to predict whether a passenger survived the Titanic disaster using classical Machine Learning algorithms on structured (tabular) data.

---

## 📊 Dataset
- *Source:* [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)  
- *Data Type:* CSV (Tabular)  
- *Total Rows:* 891  
- *Key Features:*
  - Passenger Class (Pclass)
  - Gender (Sex)
  - Age
  - Fare
  - Siblings/Spouses (SibSp)
  - Parents/Children (Parch)
  - Embarked (Port of Embarkation)
  - Survived (Target Variable)

---

## 🧠 Machine Learning Pipeline

### *1️⃣ Data Preprocessing*
- Handled missing values in Age and Embarked
- Converted categorical columns using LabelEncoder
- Selected key features for model training

### *2️⃣ Model Used*
- *Algorithm:* Logistic Regression  
- *Libraries:* Pandas, NumPy, Seaborn, Matplotlib, Scikit-Learn

### *3️⃣ Model Evaluation*
| Metric | Score |
|--------|--------|
| Accuracy | 81% |
| Precision | 0.81 |
| Recall | 0.80 |
| F1-Score | 0.80 |

---

## 📈 Visualization
- Confusion Matrix (heatmap)
- Survival count by gender and class
- Correlation between numerical features

---

## 🧩 Results
The Logistic Regression model achieved around *81% accuracy*, showing good performance for a baseline model.  
It demonstrates understanding of:
- Data Cleaning  
- Feature Engineering  
- Model Training & Evaluation  

---

## 🚀 Future Scope
- Use advanced algorithms (Random Forest, XGBoost, SVM)
- Perform hyperparameter tuning
- Deploy the model using Flask or Streamlit

---

## 👨‍💻 Author
*Name:* Ashutosh Kumar  
*University:* CSVTU  
*Course:* B.Tech – AIML Engineering  
*Minor Project 1 (2025)*  

---

⭐ If you like this project, give it a star on GitHub!
