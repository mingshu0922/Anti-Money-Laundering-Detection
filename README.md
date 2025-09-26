# Anti-Money Laundering Detection

## 📌 Project Overview
This project aims to **detect and classify potential money laundering activities** using IBM’s synthetic transaction dataset.  
By leveraging machine learning and anomaly detection, we uncover suspicious transaction patterns and build robust models to support financial compliance efforts.

## 📝 Executive Summary
Exploratory data analysis revealed patterns such as:
- Dominance of **ACH transactions** in laundering.
- Most laundering amounts fall in the **$1K–$10K** range, with high-value laundering averaging **$42M USD**.
- A few key banks and account pairs emerged as **major transaction hubs**, indicating risk areas.
- Severe **class imbalance**, with laundering transactions accounting for **<0.1%** of the total.

To address these challenges, the project applies **feature engineering, class imbalance handling, and machine learning models** to ensure accurate and reliable detection.

## 🎯 Problem Definition
Money laundering disguises illicit funds (e.g., drug trafficking, terrorism, corruption) as legitimate, destabilizing financial systems and incurring massive economic costs.  

- **Scale of the issue**: Global flows are estimated at **2–5% of global GDP ($800B–$2T annually)**.  
- **Regulatory impact**: AML failures led to **$5B+ fines in 2023 alone**.  

Our approach:
1. **Analyze transaction data** to identify laundering patterns.  
2. **Apply ML & anomaly detection models** to classify transactions as suspicious or non-suspicious.  
3. **Investigate transaction attributes** (amount, frequency, relationships) that indicate laundering likelihood.  
4. **Evaluate financial regulations’ impact** on detection effectiveness.  

## 🛠️ Tech Stack
- **Languages**: Python (pandas, NumPy, PySpark, scikit-learn)  
- **Frameworks**: Spark MLlib, Jupyter Notebook  
- **Techniques**: Class imbalance handling, anomaly detection, supervised/unsupervised ML  
- **Visualization**: Matplotlib, Seaborn  

## 📊 Results & Insights
- Built ML models (Logistic Regression, Random Forest, Gradient Boosting) achieving **~90% accuracy and F1-score** on detecting rare laundering cases.  
- Identified **ACH transactions** and **mid-sized transfers ($1K–$10K)** as high-risk patterns.  
- Revealed concentration of laundering in **a few key banks and account pairs**, indicating systemic vulnerabilities.  
- Demonstrated effective **class imbalance handling** through downsampling and feature engineering.  

## 🚀 Future Work
- Expand feature engineering to include **temporal and relational transaction patterns**.  
- Explore **deep learning (RNNs, Graph Neural Networks)** for complex dependency modeling.  
- Develop a **real-time detection pipeline** using streaming data (e.g., Spark Streaming, Kafka).  
- Integrate explainability methods (**SHAP, LIME**) to enhance model interpretability for compliance teams.  
