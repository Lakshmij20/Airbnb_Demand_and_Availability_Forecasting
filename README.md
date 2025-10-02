# 🏠 Airbnb Demand & Availability Forecasting – Jersey City  

This project is a **data analysis and machine learning classification notebook** focused on predicting Airbnb demand and availability trends in **Jersey City**.  
It combines **exploratory data analysis (EDA)**, **feature engineering**, and **machine learning models** (Logistic Regression & Random Forest) to understand booking patterns and predict availability.  

---

## 🎯 Objective  
The goal of this project is to:  
- Predict **whether a property will be booked** on a given day.  
- Identify seasonal and neighborhood-level booking patterns.  
- Analyze pricing strategies and their impact on occupancy.  
- Provide insights that can help **hosts optimize listings** and **travelers plan better**.  

---

## 🗂️ Files in Repository  
- `Airbnb_Demand_&_Availability_Forecasting_–_Jersey_City.ipynb` → Jupyter Notebook with EDA, feature engineering, and prediction models.  
- *(Dataset Source: [InsideAirbnb](http://insideairbnb.com/) – Jersey City listings)*  

---

## 🔨 What I Did  
1. **Data Cleaning & Preparation**  
   - Cleaned missing values in pricing and availability columns.  
   - Engineered new features such as **day of week**, **seasonality**, and **average daily rate (ADR)**.  
   - Converted calendar availability into a **binary classification target variable** (booked vs not booked).  

2. **Exploratory Data Analysis (EDA)**  
   - Visualized booking trends over time.  
   - Compared weekday vs weekend demand.  
   - Analyzed pricing by neighborhood and room type.  
   - Studied host activity (reviews, minimum nights, cancellations).  

3. **Modeling**  
   - Implemented **Logistic Regression** and **Random Forest Classifier** to predict demand.  
   - Split dataset into **train/test sets** using `train_test_split`.  
   - Scaled numerical features with `StandardScaler`.  

4. **Evaluation**  
   - Compared models using **accuracy, precision, recall, F1-score, and confusion matrix**.  
   - Assessed trade-offs between interpretability (Logistic Regression) and performance (Random Forest).  

---

## 🔑 Findings & Insights  
- **Seasonality**: Demand peaks during summer and December holidays; dips in winter.  
- **Weekends vs Weekdays**: Weekends show significantly higher occupancy rates.  
- **Pricing**: Premium listings closer to NYC/Downtown remain in high demand even at higher rates.  
- **Model Results**:  
  - **Logistic Regression**: Provided baseline interpretability, showing which features most influenced demand.  
  - **Random Forest**: Outperformed Logistic Regression in predictive accuracy and recall, making it more effective for classification.  

---

## 📊 Notebook Workflow  
1. Data Acquisition & Cleaning  
2. Exploratory Data Analysis (EDA)  
3. Feature Engineering  
4. Model Building – Logistic Regression & Random Forest  
5. Model Evaluation (accuracy, precision, recall, F1-score)  
6. Insights & Recommendations  

---

## 🛠️ Tools & Technologies  
- **Python** – Data analysis & ML.  
- **Pandas, NumPy** – Data manipulation.  
- **Matplotlib, Seaborn** – Visualization.  
- **Scikit-learn** – Machine learning models & evaluation.  
- **Jupyter Notebook** – Interactive workflow.  

---


