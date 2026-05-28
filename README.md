# 🏥 ICU Patient Discharge Destination Predictor

Predicts where ICU patients will be discharged using ML — 
achieved **85% accuracy** on 1,000+ real clinical records.

## 📊 Results
| Model | Accuracy |
|---|---|
| Logistic Regression | ~78% |
| Random Forest | ~82% |
| XGBoost | ~85% ✅ Best |

## 🛠 Tech Stack
Python · Pandas · Scikit-learn · XGBoost · Matplotlib · Seaborn

## 📁 Files
- `project.py` — Main training script
- `Traning_the_model-checkpoint.ipynb` — EDA & model notebook
- `final_cleaned_patient_data.csv` — Cleaned dataset
- `xgboost_patient_model.json` — Saved trained model

## 🚀 How to Run
pip install pandas scikit-learn xgboost matplotlib
python project.py
