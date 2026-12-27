# YuvaIntern-ML-Internship
Machine Learning Internship Assignments
# Titanic Survival Prediction – Machine Learning

## Project Overview
This project focuses on predicting whether a passenger survived the Titanic disaster using machine learning classification algorithms. It covers the complete ML workflow, including data preprocessing, exploratory data analysis, model building, hyperparameter tuning, and model evaluation.

## Dataset
The project uses the Titanic dataset from the Seaborn library.

**Features used:**
- `pclass` – Passenger class
- `age` – Passenger age
- `fare` – Ticket fare
- `adult_male` – Whether the passenger was an adult male
- `trave_with` – Travel companion information
- `embarked_Q`, `embarked_S` – Encoded embarkation port

**Target Variable:** `survived`
- 0 – Did not survive
- 1 – Survived

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. **Data Exploration:** Explored the dataset and analyzed passenger information using visualizations.
2. **Data Preprocessing:** Handled missing values, encoded categorical variables, and selected relevant features.
3. **Data Splitting:** Divided the dataset into training and testing sets.
4. **Model Building:** Implemented Logistic Regression and Decision Tree classifiers.
5. **Model Evaluation:** Evaluated models using accuracy, precision, recall, and confusion matrix.
6. **Hyperparameter Tuning:** Applied GridSearchCV to both models to find suitable hyperparameters.
7. **Feature Importance:** Visualized the importance of different features using the tuned Decision Tree model.

## Model Performance

### Baseline Models

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Logistic Regression | 80.89% | 80.95% | 73.91% |
| Decision Tree | 75.16% | 73.44% | 68.12% |

### After Hyperparameter Tuning

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Logistic Regression | 80.89% | 80.95% | 73.91% |
| Decision Tree | 75.16% | 76.79% | 62.32% |

Hyperparameter tuning did not improve test accuracy. However, the tuned Decision Tree showed an improvement in precision, while its recall decreased.

## Feature Importance

The tuned Decision Tree model identified the following important features:

- `adult_male` – 0.3424
- `pclass` – 0.2261
- `fare` – 0.2069
- `age` – 0.1373
- `trave_with` – 0.0699
- `embarked_S` – 0.0173
- `embarked_Q` – 0.0000

The results indicate that `adult_male`, passenger class, and fare were among the most influential features in the trained Decision Tree model.

## Key Learnings
- Understanding the machine learning workflow.
- Handling missing values and encoding categorical data.
- Building and evaluating classification models.
- Applying GridSearchCV for hyperparameter tuning.
- Comparing model performance before and after tuning.
- Understanding feature importance and model limitations.

## Conclusion
This project provided practical experience in building and evaluating machine learning classification models. It also demonstrated that hyperparameter tuning does not always improve every evaluation metric and that model performance should be assessed using multiple metrics rather than accuracy alone.

## Google Colab Notebook
[NOtebook-1 WEEK-1](https://colab.research.google.com/drive/1i1IsujxllzsoRyHeKaGdZStdOwe4B1f_?usp=drive_link)
[Notebook-2 WEEK-2](https://colab.research.google.com/drive/1uVnLkN_I9tmrg77YDQFWf2W4cmrYrFto?usp=drive_link)
[Notebook-3 WEEK-3&4](https://colab.research.google.com/drive/1zM6NiibMGQMODWhqbrwhi6fiABeMXGGr?usp=drive_link)

---

**Project Type:** Machine Learning – Classification  
**Internship:** Machine Learning Winter Internship at YuvaIntern
