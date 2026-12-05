# Titanic Disaster Prediction Using Gaussian Naive Bayes

## Project Overview
This project implements a **Gaussian Naive Bayes classification algorithm** to predict passenger survival during the Titanic disaster based on demographic and travel-related features.
The model uses selected passenger attributes to classify individuals into two categories: survived (1) and did not survive (0). The project demonstrates data preprocessing, categorical encoding, missing-value imputation, model training, and performance evaluation.

## Dataset Description
**Selected Input Features:**
- `Pclass` – Passenger class (1st, 2nd, 3rd)
- `Sex` – Passenger gender
- `Age` – Passenger age
- `Fare` – Ticket fare
- `Embarked` – Port of embarkation

**Target Variable:**
- `Survived` – 0 = Did not survive, 1 = Survived.

## Technologies & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Category Encoders

## Methodology
1. **Data Loading:** Imported the Titanic dataset using Pandas.
2. **Feature Selection:** Selected Pclass, Sex, Age, Fare, and Embarked as independent variables, with Survived as the target variable.
3. **Categorical Encoding:** Applied Ordinal Encoding to convert categorical and selected numerical features into numerical representations.
4. **Missing-Value Analysis:** Identified missing values in Age and Embarked columns.
5. **Data Imputation:** Applied mean-based imputation to handle missing values.
6. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data using stratified sampling.
7. **Model Development:** Implemented the Gaussian Naive Bayes classifier.
8. **Prediction:** Predicted passenger survival outcomes using the trained model.
9. **Model Evaluation:** Evaluated performance using accuracy, confusion matrix, precision, recall, and F1-score.

## Model Performance
The Gaussian Naive Bayes model achieved the following results:
| Evaluation Metric | Non-survived (0) | Survived (1) |
|---|---:|---:|
| Precision | 79% | 70% |
| Recall | 83% | 65% |
| F1-score | 81% | 68% |

**Overall Accuracy: 75.98%**
### Confusion Matrix
| Actual / Predicted | Non-survived (0) | Survived (1) |
|---|---:|---:|
| Non-survived (0) | 91 | 19 |
| Survived (1) | 24 | 45 |

**Conclusion**
The project demonstrates the application of Gaussian Naive Bayes for binary classification of Titanic passenger survival. The model achieved reasonable classification performance using demographic and passenger-related features.
It also provides practical experience in data preprocessing, categorical encoding, missing-value imputation, probabilistic classification, and model evaluation.
