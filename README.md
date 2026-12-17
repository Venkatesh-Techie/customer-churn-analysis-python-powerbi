# 📉 Customer Churn Analysis & Prediction (SQL, Power BI & Python)

## 📌 Project Overview
An end-to-end customer retention analytics project examining **7,000+ Telco customer records** to uncover key churn drivers, calculate Customer Lifetime Value (LTV), and predict high-risk accounts using machine learning.

---

## 🛠️ Tools & Technologies
* **Database & Querying:** SQL (Data Cleaning, Type Casting, Customer Segmentation)
* **Data Visualization:** Microsoft Power BI (Interactive Dashboard, DAX Metrics)
* **Programming & Machine Learning:** Python (Pandas, NumPy, Scikit-Learn, Jupyter Notebook)

---

## 🔍 Key Workflow & Methodology
1. **Data Cleaning & Transformation (SQL):** Handled blank values in `TotalCharges`, standardized data types, and segmented customers by tenure, contract type, and internet service.
2. **Interactive Dashboarding (Power BI):** Built an interactive Power BI dashboard tracking overall churn rate, Customer Lifetime Value (LTV), revenue at risk, and service-level churn patterns.
3. **Predictive Modeling (Python):** Trained and evaluated a **Random Forest classification model** (~80% accuracy) in Jupyter Notebook to identify key churn predictors and flag at-risk subscribers.

---

## 📈 Key Business Insights
* **Contract Type Impact:** Customers on month-to-month contracts exhibited a significantly higher churn rate (~45%) compared to one-year and two-year contract holders.
* **Early Tenure Vulnerability:** Subscribers within their first 18 months showed the highest risk of turnover, highlighting the need for early onboarding engagement.
* **Service & Billing Drivers:** Fiber optic internet users and customers without bundled tech support or online security demonstrated elevated churn rates.

---

## 🚀 How to Run This Project
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Explore SQL Scripts:** Review the `.sql` files to see the data cleaning queries and customer segmentation views.
3. **View Power BI Dashboard:** Open the `.pbix` file in **Microsoft Power BI Desktop** to interact with the KPI cards and filters.
4. **Run Machine Learning Notebook:** Open the Jupyter Notebook (`.ipynb`) with `pandas` and `scikit-learn` installed to reproduce the Random Forest churn predictions.

---

## 👤 Author

**Venkatesh Gollapelly**<br>
**LinkedIn:** https://www.linkedin.com/in/venkatesh22-/<br>
**GitHub:** https://github.com/Venkatesh-Techie<br>
**Portfolio:** https://venkatesh-techie.github.io/
