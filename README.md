# 🚢 Titanic Survival Prediction

Predicting whether a passenger survived the Titanic disaster using supervised machine learning.

## Project steps
1. Exploratory Data Analysis: survival by sex, class, age, family size and port
2. Preprocessing: title extraction, age imputation by title, family features, one-hot encoding
3. Models: Logistic Regression, Random Forest, XGBoost (5-fold cross-validation)
4. Evaluation: accuracy, precision, recall, confusion matrix
5. Hyperparameter tuning with GridSearchCV

## Results
| Model               | CV Accuracy |
|---------------------|-------------|
| Logistic Regression | 0.829       |
| Random Forest       | 0.802       |
| Tuned Random Forest | 0.833       |
| **XGBoost**         | **0.845**   |

Most important features: title, sex, ticket class and fare.

## How to run
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
jupyter notebook titanic.ipynb

## Dataset
[Kaggle – Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)
