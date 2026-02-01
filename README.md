# 📊 HR Analytics – Performance Segmentation Using Clustering

---

## 📌 Project Overview

This project focuses on analyzing employee data to uncover hidden patterns in workforce performance using **unsupervised machine learning** techniques. By applying clustering algorithms and interactive dashboards, the goal is to help HR teams understand employee segments, engagement levels, satisfaction drivers, and workforce composition — enabling **data-driven talent management decisions**.

The project simulates a real-world HR analytics use case where organizations aim to identify performance-based employee groups rather than relying only on traditional appraisal systems.

---

## 🎯 Business Objective

Human Resources departments often face challenges such as:

- Identifying high-performing vs. at-risk employee groups  
- Understanding engagement and satisfaction trends  
- Evaluating the impact of training programs  
- Designing retention strategies  
- Workforce planning across departments and roles  

This project answers:

> **Can we segment employees into meaningful performance-based clusters and explain what differentiates them?**

---

## 🧩 Key Problems Addressed

- Highly dimensional HR datasets with mixed categorical and numeric features  
- Duplicate employee records impacting modeling  
- Inconsistent performance labels  
- Lack of segmentation beyond basic KPIs  
- Difficulty translating ML output into business-friendly insights  

---

## 🛠️ Tech Stack

- **Python** – Data cleaning, preprocessing, modeling  
- **Pandas, NumPy** – Data manipulation  
- **Scikit-Learn** – Clustering (K-Means, Agglomerative, GMM), PCA  
- **Matplotlib & Seaborn** – Visual exploration  
- **Power BI / Tableau** – Interactive dashboards  
- **Jupyter Notebook** – Analysis workflow  

---

## 📂 Dataset Summary

The dataset contains employee-level information such as:

- Performance ratings  
- Engagement & satisfaction scores  
- Work-life balance  
- Training history  
- Job function groups  
- Employee type  
- Tenure and age  
- Employment status  

After preprocessing, a clean modeling dataset of **~3,000 employees** with carefully selected performance-related features was used.

---

## 🔍 Analytical & Modeling Approach

---

### 1️⃣ Data Cleaning & Preparation

- Removed duplicate employee records using **Employee ID**  
- Handled missing values and inconsistent labels  
- Converted categorical variables using label encoding  
- Engineered features such as:
  - Age  
  - TenureYears  
  - Job function grouping  
- Standardized numeric features for clustering  

---

### 2️⃣ Feature Selection

Focused only on variables relevant to performance-based segmentation:

- Engagement Score  
- Satisfaction Score  
- Work-Life Balance  
- Training Outcome  
- Performance Rating  
- Pay Zone  
- Job Function Group  
- Employee Type  
- Tenure  
- Age  

Irrelevant identifiers and personal columns were excluded from modeling.

---

### 3️⃣ Dimensionality Reduction

Applied **Principal Component Analysis (PCA)** to:

- Reduce noise  
- Visualize clusters in 3D  
- Understand variance contribution  
- Support stakeholder communication  

---

### 4️⃣ Clustering Experiments

Multiple clustering techniques were tested:

| Algorithm        | k | Silhouette |
|------------------|---|-----------|
| K-Means          | 3 | Moderate  |
| Agglomerative    | 3 | Best      |
| GMM              | 3 | Lower     |

For simplicity and business interpretability, **K-Means with k = 3** was selected for final reporting.

---

### 5️⃣ Cluster Profiling

Each cluster was profiled across:

- Performance distributions  
- Engagement and satisfaction averages  
- Tenure & age patterns  
- Job function representation  
- Employee types  

Clusters were converted into **business-friendly performance groups** for dashboard storytelling.

---

## 📊 Dashboard & Visualization

An interactive **Power BI dashboard** was built to:

- Explore cluster sizes  
- Compare performance KPIs  
- Analyze department-wise distribution  
- Study attrition risk  
- Drill into job functions and demographics  
- Track satisfaction vs. engagement patterns  

The dashboard transforms technical ML outputs into **HR-ready insights**.

---

## ⭐ Key Highlights

- ✔ End-to-end HR analytics pipeline  
- ✔ Unsupervised ML for workforce segmentation  
- ✔ Multiple clustering models benchmarked  
- ✔ PCA-based visualization  
- ✔ Business-oriented cluster labeling  
- ✔ Power BI storytelling dashboard  
- ✔ Export-ready dataset for BI tools  

---

## 📌 Final Outcome

The analysis successfully segmented employees into three distinct **performance-driven groups**, enabling HR teams to:

- Target retention strategies  
- Design personalized training programs  
- Identify high-potential talent  
- Monitor engagement risks  
- Support compensation planning  

This project demonstrates how machine learning can complement HR decision-making rather than replace human judgment.

---

## 🚀 Future Improvements

- Include promotion and salary growth data  
- Add time-series attrition prediction  
- Build predictive models on performance  
- Integrate live HR systems  
- Automate dashboard refresh  
- Add SHAP-based explainability  

---

## 👤 Author
**Vishal Rai**  
Data Analyst  
🔗 Portfolio: https://portfolio-2wff.onrender.com
