# 📑 SyriaTel Customer Churn Analysis & Prediction  

## 📌 Project Overview  
This project analyzes **customer churn at SyriaTel**, a telecommunications company. The goal is to:  
- Identify **key drivers of churn**.  
- Build machine learning models to **predict churn risk**.  
- Provide **business recommendations** to reduce churn and protect revenue.  

---

## 📊 Dataset Overview  
- **Records**: 3,333 customer accounts  
- **Target Variable**: `churn` (1 = Churned, 0 = Stayed)  
- **Features**:  
  - Customer plans: *International plan, Voice mail plan*  
  - Usage metrics: *Day, Evening, Night, International minutes & calls*  
  - Charges: *Day, Evening, Night, International charges*  
  - Customer interactions: *Number of customer service calls*  
  - Account details: *Account length, State*  
- **Engineered Features**:  
  - Total charges  
  - Total minutes  
  - International usage ratio  
  - High customer service calls flag (>3 calls)  

---

## 🔍 Exploratory Data Analysis (EDA)  
Key findings:  
- **Churn Distribution**: ~14–15% customers churn.  
- **Customer Service Calls**: >3 calls strongly increases churn risk.  
- **International Plan**: Customers on this plan churn at much higher rates.  
- **Correlation Heatmap**: Minutes ↔ Charges highly correlated; churn driven more by service quality than usage.  

---

## 🤖 Modeling  
Four models were trained and evaluated:  
- Logistic Regression  
- Decision Tree  
- Random Forest  
- XGBoost  

**Best models**: Random Forest & XGBoost (Accuracy ≈ 97%, ROC AUC ≈ 0.98).  

---

## 📈 Model Insights  
- **Key Drivers of Churn**:  
  1. Customer Service Calls  
  2. International Plan  
  3. Daytime usage & charges  
  4. Total charges  
  5. International usage ratio  

- **Model Performance**: High recall ensures churners are captured effectively.  

---

## ✅ Business Recommendations  
1. **Improve Customer Support** – focus on first-call resolution.  
2. **Reassess International Plan** – pricing & quality improvements.  
3. **Loyalty Programs** – target high-value customers with offers.  
4. **Model Deployment** – integrate churn prediction into CRM for weekly risk scoring.  

---

## 🚀 Next Steps (Roadmap)  
- **Deploy** the churn model in production.  
- **Run retention campaigns** targeting high-risk customers.  
- **Monitor & measure** churn reduction ROI.  
- **Retrain models monthly** to handle data drift.  
- **Automate dashboards** for churn KPIs.  

---

## 📂 Project Deliverables  
- **Slide Deck (16 slides)** → Business understanding → EDA → Modeling → Recommendations → Next Steps  
- **Visuals**: Churn distribution, service calls vs churn, international plan vs churn, heatmap, confusion matrices, feature importance, ROC curve.  
- **Code**: Data preprocessing, EDA, model training, evaluation, feature importance extraction.  
