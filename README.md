# Car-Price-Estimator-Engine
Machine learning-based system to predict used car prices using regression models and real-world vehicle features.

# 🚗 Car Price Estimation Engine

## 📌 Overview

This project analyzes and predicts used car prices using machine learning. It focuses on understanding real-world messy data and building regression models to estimate car prices based on multiple features.

---

## 📊 Dataset

This project uses the **Craigslist Cars & Trucks Dataset**:

👉 https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data

### ⚠️ Note

The dataset (~1.5GB) is not included due to size.

### 📥 How to Use

1. Download `vehicles.csv` from the link
2. Create a folder:

```bash
data/
```

3. Place file here:

```bash
data/vehicles.csv
```

---

## 🔍 Exploratory Data Analysis (EDA)

Performed detailed EDA to understand:

* Price distribution (highly skewed)
* Effect of mileage on price
* Impact of car age
* Brand-wise price variation
* Presence of extreme outliers

---

## 🧹 Data Preprocessing

Key steps:

* Removed unrealistic values (outliers)
* Handled missing values
* Filtered inconsistent entries
* Converted categorical variables (encoding)
* Selected relevant features for modeling

---

## 🤖 Model Building

Trained multiple regression models:

* Linear Regression (baseline)
* Random Forest Regressor
* XGBoost Regressor

---

## 📈 Evaluation Metrics

Used:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## 💡 Key Insights

* Price is **not linearly related** to features → linear models struggle
* Mileage has a strong negative correlation with price
* Newer cars retain significantly higher value
* Dataset contains heavy noise and unrealistic entries
* Tree-based models perform better due to handling non-linearity

---

## ▶️ How to Run

```bash
git clone (https://github.com/Bhargav-bit567/Car-Price-Estimator-Engine.git)
cd Car Price Estimation Engine

pip install -r requirements.txt
```

Run notebook:

```bash
notebooks/eda.ipynb
```

---

## 📁 Project Structure

```bash
Car-Price-Estimation/
│
├── data/              # dataset (ignored)
├── notebooks/
│   └── eda.ipynb
├── README.md
├── requirements.txt
├── .gitignore
```

---

## 🚀 Future Improvements

* Build full training pipeline (`train.py`)
* Add model saving and loading
* Hyperparameter tuning
* Deploy as web app (Streamlit/Flask)

---

## 📜 License

MIT License

---

## 👨‍💻 Author

Bhargav
CSE AI Student

