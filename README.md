# AI-ML-Assignment-2-Linear-Regression

# Predicting House Prices with Simple Linear Regression

**Author:** Denniz Garza

---

## Dataset Description
For this project, I used a simplified version of the **California Housing Dataset**.  
- **Target Variable:** `PRICE` (Median value of owner-occupied homes in $1000s)  
- **Selected Feature(s):**  
  - `RM` – Average number of rooms per dwelling  
  - `AGE_YEARS` – Age of house (renamed from `AGE` in dataset)

---

## Data Cleaning Steps
- **Missing Values:** Checked all columns for missing data; the dataset contained none.  
- **Outliers:** Filtered extreme values in `RM` (rooms) to remove unrealistic data points (kept RM between 3 and 9).

---

## Feature Engineering Steps
- **Original Feature:** `RM` (average number of rooms)  
- **Engineered Feature:** `AGE_YEARS` – directly renamed from `AGE` to represent house age in years.  
- **Rationale:** Houses with more rooms and newer construction typically command higher prices. Including `AGE_YEARS` improves model predictive power by accounting for age-related depreciation.

---

## Model Training
- **Algorithm Used:** Simple Linear Regression (`sklearn.linear_model.LinearRegression`)  
- **Data Split:** 80% training, 20% testing  
- **Features Used:** `RM`, `AGE_YEARS`  
- **Target:** `PRICE`

---

## Model Evaluation
The model performance was evaluated using:  
- **Mean Squared Error (MSE):** [Insert MSE value here]  
- **R-squared (R²):** [Insert R² value here]  

**Interpretation:**  
The R² score indicates the proportion of variance in house prices explained by the model. The MSE provides a measure of the average squared difference between predicted and actual prices.

---

## Custom Test Case Predictions
Example predictions for two custom inputs:  
| RM | AGE_YEARS | Predicted Price ($1000s) |
|----|-----------|--------------------------|
| 6  | 50        | [Insert prediction]      |
| 7  | 30        | [Insert prediction]      |

---

## Youtube Link
https://youtu.be/biiun5D6UJU

---

## How to Run
1. Clone the repository:  
```bash
git clone https://github.com/Denniz_Garza/AI-ML-Assignment-2-Linear-Regression.git
