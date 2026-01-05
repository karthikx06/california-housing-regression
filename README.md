# California Housing Price Prediction

This project explores supervised learning techniques for predicting median house values using the **California Housing dataset**.  
The goal is to compare a simple, interpretable baseline model with a more flexible, instance-based model using concepts introduced in **Data 8**.

---

## 📌 Project Overview

In this project, we:
- Built a **Multiple Linear Regression** model as a baseline
- Built a **k-Nearest Neighbors (kNN) Regression** model to capture nonlinear patterns
- Evaluated both models using **train/test split**, **RMSE**, and **visualization**
- Compared model performance quantitatively and qualitatively

The project emphasizes **understanding model behavior**, not advanced tuning or optimization.

---

## 📂 Dataset

- **Dataset:** California Housing Dataset  
- **Target variable:** `median_house_value`  
- **Features include:** median income, housing age, room counts, population statistics, and ocean proximity

Categorical data (`ocean_proximity`) was converted using **one-hot encoding**, and missing values were handled using **median imputation**.

---

## 🛠️ Tools & Libraries Used

- **Python**
- **pandas** – data manipulation and preprocessing
- **scikit-learn (sklearn)** – machine learning models, pipelines, and evaluation
- **matplotlib** – visualization
- **Jupyter Notebook** – experimentation and analysis

---

## 🧠 Models Implemented

### 1. Multiple Linear Regression
- Serves as a baseline model
- Fits a single global linear equation
- Interpretable but limited in modeling nonlinear relationships

### 2. k-Nearest Neighbors (kNN) Regression
- Non-parametric, instance-based model
- Predicts values using nearby data points in feature space
- Requires feature scaling to ensure meaningful distance calculations

Both models were implemented using **scikit-learn Pipelines** to ensure consistent preprocessing and avoid data leakage.

---

## 📊 Evaluation Metrics

Models were evaluated on a held-out test set using:
- **Mean Squared Error (MSE)**
- **Root Mean Squared Error (RMSE)**

Predicted vs. actual values were also visualized to better understand model behavior.

---

## 📈 Results Summary

| Model | RMSE (approx.) |
|------|----------------|
| Linear Regression | ~$70,000 |
| kNN Regression | ~$61,000 |

- Linear Regression captured overall trends but systematically underpredicted higher-priced houses.
- kNN Regression achieved lower error and showed tighter clustering around the ideal prediction line, especially for mid-range house values.

---

## 🧾 Conclusion

This project demonstrates the trade-off between **interpretability** and **model flexibility**.  
While Linear Regression provides a simple and transparent baseline, kNN Regression better captures complex, nonlinear patterns in the data.

The project establishes a strong foundation in supervised learning and model evaluation using concepts from Data 8.

---

## 🔮 Future Work (Optional)

Possible extensions include:
- Tuning the value of `k` in kNN
- Cross-validation
- Exploring tree-based models
- Applying similar techniques to finance-related datasets

---

## 📁 File Structure

- `california_housing_regression.ipynb` – main analysis notebook
- `README.md` – project overview (this file)

---

## 👤 Author

**Dhana Karthikeya Ventrapragada**  
UC Berkeley — Applied Mathematics  
