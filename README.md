# Customer Purchase Behavior Analysis & Prediction for Amazon

## 📌 Project Overview
Amazon, a global leader in e-commerce, aims to optimize **customer segmentation**, **revenue forecasting**, and **churn prediction** to enhance retention and boost revenue.  
With millions of customers and transactions daily, the project uses **Machine Learning** to:
- Identify high-value customers for targeted marketing
- Predict **Customer Lifetime Value (CLV)**
- Understand and reduce churn
- Group customers into actionable segments based on behavior patterns

---

## 🎯 Objectives
1. **Customer Segmentation** using **K-Means clustering**
2. **CLV Prediction** using **Linear Regression**
3. **Churn Classification** using **Logistic Regression**

---

## 🛠️ Steps & Methodology

### 1️⃣ Data Cleansing & Preprocessing
- Handle missing values using mean/median/mode imputation
- Remove duplicate entries
- Convert and standardize data types
- Detect and treat outliers
- Apply **feature engineering**:
  - Customer Lifetime Value (CLV)
  - Loyalty Score
  - Discount Applied
  - Return Status
  - Customer Segment
  - Preferred Shopping Channel

### 2️⃣ Machine Learning Models
#### **Customer Segmentation**
- **Algorithm**: K-Means Clustering
- **Features**: Total purchase amount, number of orders, loyalty score
- **Application**: Personalized recommendations & dynamic pricing

#### **CLV Prediction**
- **Algorithm**: Linear Regression
- **Features**: Age, past purchases, discount usage, payment method, loyalty score
- **Application**: Predictive marketing & targeted retention

#### **Churn Prediction**
- **Algorithm**: Logistic Regression
- **Features**: Behavioral and transaction patterns
- **Application**: Identify at-risk customers and improve retention

---

## 📂 Repository Structure

📦 Amazon-Customer-Behavior-Analysis
┣ 📜 README.md # Project documentation
┣ 📓 Amazon Customer Purchase Behavior Analysis & Prediction.ipynb


## 📊 Deliverables
- ✅ Cleaned dataset with engineered features
- ✅ K-Means clustering model
- ✅ Linear Regression model for CLV prediction
- ✅ Logistic Regression model for churn classification
- ✅ Jupyter Notebook with all code & results
