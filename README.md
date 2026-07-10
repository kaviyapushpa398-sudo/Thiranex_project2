# Thiranex_project2

# 📊 Predictive Analytics Using Historical Data

## 📌 Project Overview

This project demonstrates the complete Machine Learning pipeline for **Predictive Analytics Using Historical Data** using the **Superstore Dataset**. The project builds a Linear Regression model to predict future sales based on historical business data. It includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and visualization.

The primary objective is to transform historical sales data into meaningful business insights while developing an accurate predictive model for sales forecasting.

---

## 🎯 Project Objectives

- Analyze historical sales data.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Engineer meaningful features from the dataset.
- Build a Linear Regression model.
- Predict future sales.
- Evaluate model performance using multiple metrics.
- Visualize insights and prediction results.
- Provide business recommendations.

---

## 📂 Dataset

**Dataset:** Superstore Dataset (CSV)

**Target Variable:** Sales

### Dataset Features

- Row ID
- Order ID
- Order Date
- Ship Date
- Ship Mode
- Customer ID
- Customer Name
- Segment
- Country
- City
- State
- Postal Code
- Region
- Product ID
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 📚 Required Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error
from sklearn.metrics import mean_squared_error
from sklearn.metrics import r2_score
```

---

## 📈 Machine Learning Workflow

```
Dataset Collection
        │
        ▼
Data Loading
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Feature Selection
        │
        ▼
Train-Test Split
        │
        ▼
Linear Regression Model
        │
        ▼
Prediction
        │
        ▼
Model Evaluation
        │
        ▼
Visualization
        │
        ▼
Business Insights
```

---

## 🔍 Exploratory Data Analysis (EDA)

The project performs:

- Display first and last five records
- Dataset shape
- Column names
- Data types
- Summary statistics
- Missing value analysis
- Duplicate record detection
- Correlation analysis

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Handle missing values
- Remove duplicate records
- Convert Order Date and Ship Date into DateTime format
- Extract Year, Month, and Day
- Encode categorical variables
- Drop unnecessary columns
- Prepare data for Machine Learning

---

## 📊 Data Visualization

The notebook includes the following visualizations:

- Sales Distribution
- Profit Distribution
- Sales by Category
- Sales by Region
- Sales by Segment
- Monthly Sales Trend
- Top 10 States by Sales
- Correlation Heatmap
- Scatter Plot (Sales vs Profit)
- Actual vs Predicted Sales

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Linear Regression

The model is trained using historical sales records to predict future sales.

---

## 📏 Model Evaluation Metrics

The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📈 Results

The trained Linear Regression model successfully predicts sales using historical business data. The comparison between actual and predicted sales demonstrates the model's effectiveness in identifying sales trends.

---

## 💼 Business Applications

This project can be used for:

- Sales Forecasting
- Revenue Prediction
- Inventory Management
- Business Intelligence
- Demand Forecasting
- Financial Planning
- Decision Support Systems

---

## 📁 Project Structure

```
Predictive-Analytics-Using-Historical-Data/
│
├── Dataset/
│   └── Superstore.csv
│
├── Notebook/
│   └── Predictive_Analytics.ipynb
│
├── Images/
│   └── Charts/
│
├── README.md
│
└── requirements.txt
```

---

## ▶️ How to Run the Project

1. Clone this repository.
2. Download the Superstore Dataset.
3. Open the notebook in Jupyter Notebook.
4. Install the required Python libraries.
5. Run all notebook cells from top to bottom.
6. View the visualizations and prediction results.

---

## 🚀 Future Improvements

- Implement Random Forest Regression
- Compare multiple regression algorithms
- Hyperparameter tuning
- Interactive dashboard development
- Model deployment using Flask or Streamlit
- Real-time sales forecasting

---

## 📌 Conclusion

This project demonstrates an end-to-end Machine Learning workflow for predictive analytics using historical sales data. Through data preprocessing, visualization, feature engineering, and Linear Regression, meaningful sales predictions were generated. The project provides valuable business insights for decision-making and serves as a strong foundation for predictive analytics applications.

---

## 👨‍💻 Author

**Kaviya B**

**B.Sc. Computer Science**

**Machine Learning | Data Science | Python | Predictive Analytics**

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub!
