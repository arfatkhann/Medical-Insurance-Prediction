# Medical Insurance Cost Prediction

## Project Overview
This project focuses on predicting individual medical insurance charges using Machine Learning.

A Linear Regression model is developed to estimate insurance costs based on demographic, health-related, and lifestyle factors.

## Dataset
The dataset contains 1,338 records with the following original columns:

- Age
- Sex
- BMI
- Children
- Smoker
- Region
- Charges (Target Variable)

## Features Used for Prediction

The following 8 features were selected and engineered for the machine learning model:

1. `age` – Age of the individual.
2. `is_female` – Gender encoded as binary values.
3. `bmi` – Body Mass Index.
4. `children` – Number of children.
5. `is_smoker` – Smoking status encoded as binary values.
6. `region_southeast` – Indicates whether the individual belongs to the southeast region.
7. `bmi_category_Obese` – Indicates whether the individual falls into the obese BMI category.
8. `smoker_bmi` – Interaction feature created by multiplying smoking status and BMI.

**Target Variable:** `charges`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Data Preprocessing

- Checked and handled missing values.
- Encoded categorical variables.
- Converted gender and smoking status into binary features.
- Applied one-hot encoding to categorical variables.
- Created BMI categories.
- Performed feature selection.
- Created an interaction feature (`smoker_bmi`).
- Split the dataset into training and testing sets.

## Machine Learning Algorithm

**Algorithm:** Linear Regression

Linear Regression is used to predict continuous numerical values, such as medical insurance charges.

## Model Evaluation

The model was evaluated using the following regression metrics:

| Evaluation Metric | Score |
|---|---:|
| R-squared (R²) | 88.46% |
| Adjusted R-squared | 88.11% |
| 5-Fold Cross-Validation Average R² | 84.20% |

Additional evaluation metrics:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Project Structure

```text
Medical-Insurance-Prediction/
│
├── insurance_prediction.ipynb
├── insurance_model.pkl
├── insurance.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

3. Open the Jupyter Notebook.
4. Run the notebook cells.
5. Load the saved model using Joblib.
6. Enter new customer information to predict medical insurance charges.

## Future Improvements

- Build an interactive web application using Streamlit.
- Experiment with other regression algorithms.
- Improve prediction performance through feature engineering.
- Deploy the model as a web application.

## Author

**Arfat Khan**

## Project Category

Machine Learning | Data Science | Regression | Predictive Analytics