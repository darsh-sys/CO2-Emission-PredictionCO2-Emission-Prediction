# CO₂ Emissions Prediction Using Regression Models

## Project Overview

This project focuses on predicting vehicle CO₂ emissions using Machine Learning regression techniques. The dataset contains information about vehicle characteristics, fuel consumption, and corresponding CO₂ emissions.

Three regression models were developed and compared:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

The models were evaluated using Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R² Score.

---

## Problem Statement

CO₂ emissions from vehicles have significant environmental impacts. The accumulation of carbon dioxide in the atmosphere contributes to the greenhouse effect, leading to global warming, changes in weather patterns, sea-level rise, and ecosystem disruption.

This project aims to develop regression models that predict vehicle CO₂ emissions in grams per kilometre based on vehicle characteristics and fuel-consumption-related features.

---

## Dataset

The dataset was obtained from Kaggle and contains vehicle specifications, fuel consumption information, and CO₂ emission values.

### Original Dataset

- Rows: 7,385
- Columns: 12

### Final Dataset After Preprocessing

- Rows: 6,281
- Input Features: 10
- Target Variable: `CO2 Emissions(g/km)`

### Features Used

- Make
- Vehicle Class
- Engine Size(L)
- Cylinders
- Transmission
- Fuel Type
- Fuel Consumption City (L/100 km)
- Fuel Consumption Hwy (L/100 km)
- Fuel Consumption Comb (L/100 km)
- Fuel Consumption Comb (mpg)

### Target Variable

`CO2 Emissions(g/km)`

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Duplicate records were identified and removed.
2. The `Model` feature was removed because it contained a high number of unique categories.
3. The extremely rare `Fuel Type = N` observation was removed.
4. Missing values were checked.
5. Features and target variable were separated.
6. The dataset was divided into training and testing sets using an 80:20 split.
7. Categorical features were converted into numerical features using One-Hot Encoding.

### Dataset Split

- Training data: 5,024 rows
- Testing data: 1,257 rows

After encoding:

- Encoded training data: 5,024 × 95
- Encoded testing data: 1,257 × 95

---

## Exploratory Data Analysis

The project includes exploratory data analysis to understand the distribution of CO₂ emissions and relationships between the variables.

The analysis includes:

- CO₂ emissions distribution
- CO₂ emissions boxplot
- Engine Size vs CO₂ Emissions
- Cylinders vs CO₂ Emissions
- Fuel Consumption City vs CO₂ Emissions
- Fuel Consumption Hwy vs CO₂ Emissions
- Combined Fuel Consumption vs CO₂ Emissions
- Combined MPG vs CO₂ Emissions
- Correlation heatmap

The analysis showed strong relationships between fuel consumption and CO₂ emissions.

---

## Machine Learning Models

### 1. Linear Regression

Linear Regression was used as the baseline model to establish a linear relationship between the input features and CO₂ emissions.

### 2. Decision Tree Regression

Decision Tree Regression was used to capture non-linear relationships between vehicle characteristics and CO₂ emissions.

### 3. Random Forest Regression

Random Forest Regression combines multiple decision trees and was used to capture complex relationships and improve prediction performance.

---

## Model Evaluation

The models were evaluated using MAE, MSE, RMSE, and R² Score.

| Model | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Linear Regression | 3.096 | 24.863 | 4.986 | 0.993207 |
| Decision Tree Regression | 2.059 | 15.594 | 3.949 | 0.995739 |
| Random Forest Regression | 2.014 | 13.308 | 3.648 | 0.996364 |

---

## Best Performing Model

**Random Forest Regression** achieved the best overall performance.

### Performance

- MAE: **2.014 g/km**
- MSE: **13.308**
- RMSE: **3.648 g/km**
- R² Score: **0.996364**

The model explains approximately **99.64% of the variation in CO₂ emissions** in the test dataset.

---

## Feature Importance

The Random Forest feature-importance analysis identified the following important features:

| Feature | Importance |
|---|---:|
| Fuel Consumption Comb (L/100 km) | 77.52% |
| Fuel Consumption Comb (mpg) | 14.54% |
| Fuel Type E | 5.14% |
| Fuel Consumption City (L/100 km) | 1.40% |
| Engine Size(L) | 0.54% |

Combined fuel consumption was the most influential feature for predicting CO₂ emissions.

---

## Results and Discussion

The results show that all three regression models achieved high predictive performance.

Random Forest Regression performed better than Linear Regression and Decision Tree Regression, achieving the lowest MAE, MSE, and RMSE and the highest R² Score.

The Actual vs Predicted analysis showed that most predictions were close to the actual CO₂ emission values. The residual analysis also showed that most errors were distributed around zero.

The feature-importance analysis indicated that fuel consumption characteristics have the greatest influence on CO₂ emission predictions.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Google Colab




## Conclusion

This project successfully developed regression models for predicting vehicle CO₂ emissions. Among the three models evaluated, Random Forest Regression achieved the best performance with an R² Score of 0.996364, MAE of 2.014 g/km, and RMSE of 3.648 g/km.

The results demonstrate that machine learning can effectively predict vehicle CO₂ emissions using vehicle characteristics and fuel consumption information.

---

## Author

**Darshini**

Machine Learning Project – CO₂ Emissions Prediction
