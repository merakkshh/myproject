# 🚗 Car Price Prediction Project

## 📌 Project Overview
The **Car Price Prediction** project is a machine learning application designed to predict the selling price of a used car based on various features such as brand, year of manufacture, fuel type, transmission, mileage, and engine capacity.  
This project helps understand how different factors influence car pricing and demonstrates an end-to-end data science workflow.

---

## 🎯 Objectives
- Analyze factors affecting used car prices  
- Build and evaluate regression-based machine learning models  
- Predict car prices with optimal accuracy  
- Gain hands-on experience in data preprocessing, feature engineering, and model evaluation  

---

## 🧠 Machine Learning Workflow
1. Data Collection  
2. Data Cleaning & Preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Feature Engineering  
5. Model Training  
6. Model Evaluation  
7. Price Prediction  

---

## 🛠️ Technologies & Tools Used
- **Programming Language:** Python  
- **Libraries:**  
  - NumPy  
  - Pandas  
  - Matplotlib  
  - Seaborn  
  - Scikit-learn  
- **Environment:** Jupyter Notebook  

---

## 📊 Dataset Description
The dataset contains information related to used cars, including:

- Car Name / Brand  
- Year  
- Selling Price (Target Variable)  
- Present Price  
- Kilometers Driven  
- Fuel Type (Petrol / Diesel / CNG)  
- Seller Type  
- Transmission Type  
- Number of Owners  

---

## 🔍 Exploratory Data Analysis (EDA)
- Identified correlations between features and selling price  
- Visualized price distribution across fuel type and transmission  
- Detected and handled outliers  
- Converted categorical variables using encoding techniques  

---

## 🤖 Models Implemented
- Linear Regression  
- Random Forest Regressor  

> The Random Forest model provided better performance due to its ability to handle non-linearity and feature interactions.

---

## 📈 Model Evaluation Metrics
- R² Score  
- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  

---

## ✅ Results
- Achieved accurate predictions for car selling prices  
- Random Forest model showed higher accuracy compared to linear regression  
- The model generalizes well on unseen data  

---

## 🚀 How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/merakkshh/myproject.git
   
2. Navigate to the project directory:
   ```bash
   cd Car-Price-Prediction-Project-main
   
4. Install required libraries:
   ```bash
   pip install -r requirements.txt
   
6. Open Jupyter Notebook:
   ```bash
   jupyter notebook

7. Run the notebook step by step.



📌 Future Improvements

Deploy the model using Flask or Streamlit

Add more advanced models (XGBoost, LightGBM)

Improve feature selection

Use real-time data integration
