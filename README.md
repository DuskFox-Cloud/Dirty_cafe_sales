# Dirty Cafe Sales - Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project involves analyzing a raw, unstructured sales dataset from a US-based cafe. The objective was to perform extensive Exploratory Data Analysis (EDA) to uncover operational and financial trends. By executing rigorous data cleaning, outlier detection, and time-series analysis, this project transforms messy data into a reliable source of truth. The analysis culminates in an operational dashboard and data-driven recommendations for marketing, inventory, and optimal maintenance budget allocation.

## 🛠️ Tools & Technologies Used
* **Programming Language:** Python
* **Data Manipulation & Cleaning:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Reporting:** Operational Dashboard (PDF) & Jupyter Notebook

## 🔄 Project Workflow & Methodology

### 1. Data Cleaning & Preprocessing
* **Handling Missing Data:** Identified significant data gaps, including missing Items (9.7%), Payment Methods (31.8%), and Locations (39.6%).
* **Formatting & Transformation:** Cleaned anomalous text values (e.g., `ERROR`, `UNKNOWN`), converted numeric strings to floats, and transformed date columns into `datetime64` objects for accurate time-series tracking.
* **Feature Engineering:** Extracted temporal components (Year, Month, Day of Week, Is_Weekend) to facilitate granular trend analysis.

### 2. Exploratory Data Analysis (EDA)
* **Univariate Analysis:** Analyzed distributions, skewness, and kurtosis for numerical columns (Quantity, Price Per Unit, Total Spent).
* **Bivariate Analysis:** Generated correlation matrices and scatter plots, revealing the strong linear relationship between Quantity, Price, and Total Spent.
* **Outlier Detection:** Implemented the Interquartile Range (IQR) method to detect anomalies, successfully isolating 259 outlier transactions in the `Total Spent` category for specialized review.
* **Time Series Analysis:** Resampled data on daily, weekly, and monthly frequencies to track seasonality, traffic spikes, and baseline transaction metrics.

## 💡 Key Findings & Insights

* **Financial Overview:** The cafe generated a total revenue of **$84,763.50** over the year, with an average transaction value of **$8.92**.
* **Product Performance:** **Juice** is the most popular item (1,171 orders), closely followed by Coffee and Salad.
* **Payment Preferences:** **Digital Wallet** is the most dominant payment method (2,291 transactions), outpacing Cash and Credit Cards.
* **Traffic & Seasonality:** * The busiest day of the week is **Friday**, and the busiest month of the year is **October**.
  * The **Takeaway** location generates significantly more foot traffic and sales volume compared to In-Store dining.

## 🚀 Strategic Recommendations

Based on the data analysis, the following actions are recommended to cafe leadership:

1. **Address Data Quality at the Source:**
   * Implement mandatory field validation at the Point of Sale (POS) system. With ~30% of transactions missing payment and location data, enforcing data entry rules will drastically improve future reporting accuracy.
2. **Optimize Maintenance & Operational Budgets:**
   * Allocate a larger portion of the maintenance and staffing budget toward the **Takeaway** operations, as it is the primary driver of traffic. Ensure equipment serving top items (Juice blenders, Coffee machines) receives priority preventative maintenance before the busy October season.
3. **Targeted Marketing & Promotions:**
   * Capitalize on peak traffic periods by running targeted promotions on **Fridays**. Bundle high-volume items (Juice/Coffee) with lower-performing food items to increase the average transaction value.

## 📂 Repository Structure
* `dirty_cafe_sales.ipynb` : The main Jupyter Notebook containing the full Python code for data cleaning, EDA, outlier detection, and visualization.
* `transactions_cleaned.csv` : The final, cleaned dataset ready for downstream business modeling and machine learning.
* `Dirty_cafe_sales.pdf` : The exported presentation/dashboard summarizing the final operational metrics.

## ⚙️ How to Run
1. Clone the repository to your local machine.
2. Ensure you have Python installed along with the `pandas`, `matplotlib`, and `seaborn` libraries.
3. Open `dirty_cafe_sales.ipynb` in Jupyter Notebook or JupyterLab to view the step-by-step data cleaning and analysis process.