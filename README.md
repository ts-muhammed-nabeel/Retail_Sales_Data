# Retail_Sales_Data
### A Comparative Analysis of Orders, Categories & Regions

**Sales Performance | Profitability | Customer Insights**

## 📌 Project Overview

This project focuses on cleaning and analyzing a realistic retail sales dataset containing approximately 4,300 e-commerce orders from across India, covering the period 2020–2024.

The primary objective is to transform raw, inconsistent retail data into a structured dataset using Python. The project involves handling missing values, removing duplicates, correcting data types, creating derived columns, and performing filtering and aggregation to evaluate retail sales performance.

## 🎯 Project Objectives

- Clean and preprocess raw retail sales data.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Correct inconsistent data types and formats.
- Create new analytical features.
- Analyze sales and profit across product categories.
- Filter and aggregate sales records based on business conditions.
- Export the cleaned dataset for further analysis.

## 🗂️ Dataset Description

The dataset contains approximately 4,300 retail orders and 21 original columns, along with 2 additional derived columns.

| Column                | Description                |
| --------------------- | -------------------------- |
| order_id              | Unique order identifier    |
| order_date            | Date of order placement    |
| customer_id           | Unique customer identifier |
| customer_name         | Customer name              |
| age                   | Customer age               |
| gender                | Customer gender            |
| region                | Region of India            |
| city                  | Order location             |
| product_category      | Product category           |
| product_name          | Product name               |
| quantity              | Units ordered              |
| unit_price            | Price per unit             |
| discount_pct          | Discount applied           |
| sales_amount          | Total order value          |
| profit                | Profit generated           |
| shipping_cost         | Shipping cost              |
| payment_method        | Payment method             |
| customer_satisfaction | Customer rating            |
| return_flag           | Return indicator           |
| order_status          | Current order status       |
| days_to_ship          | Shipping duration          |

### Additional Features Created

- **profit_margin:** Calculated by dividing profit by sales amount.
- **order_year:** Extracted from the order_date column.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## 🧹 Data Cleaning & Preprocessing

The following data-cleaning techniques were implemented:

### 1. Handling Missing Values

- Removed rows where all columns were missing.
- Identified invalid age values (below 0 or above 100).
- Replaced invalid quantity values (less than or equal to 0).
- Filled missing age values using the median.
- Filled missing quantity values using the median.
- Replaced missing discount percentages with 0.
- Filled missing customer satisfaction ratings using the median.
- Filled missing shipping days using the median.

### 2. Removing Duplicates

- Identified duplicate records.
- Removed duplicate rows using Pandas `drop_duplicates()`.

### 3. Correcting Data Types

- Converted `order_date` into datetime format.
- Converted `return_flag` into Boolean format.
- Removed unnecessary spaces and standardized capitalization in gender and order status columns.

### 4. Feature Engineering

Created two additional columns:

- `profit_margin = profit / sales_amount`
- `order_year = Year extracted from order_date`

## 📊 Data Filtering & Aggregation

Applied business conditions to identify high-value delivered orders.

**Filtering Conditions:**

- Order status must be Delivered.
- Sales amount must be greater than ₹5,000.

Grouped the filtered records by `product_category` and calculated:

- Total sales amount.
- Total profit.

## 📁 Project Structure

```text
Retail-Sales-Data-Analysis/
│
├── Retail_Sales_Data.ipynb
├── retail_sales_dataset.csv
├── retail_sales_cleaned.csv
└── README.md
```

*Note: The cleaned CSV file is generated after running the notebook.*

## ⚙️ How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/Retail-Sales-Data-Analysis.git
```

**Step 2: Navigate to the project folder**

```bash
cd Retail-Sales-Data-Analysis
```

**Step 3: Install the required libraries**

```bash
pip install pandas numpy jupyter
```

**Step 4: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `Retail_Sales_Data.ipynb` and run all cells.

Make sure the dataset CSV is available in the project directory and update the dataset file path in the notebook if necessary.

## 📤 Output

The project generates a cleaned dataset:

`retail_sales_cleaned.csv`

This file can be used for further analysis and visualization using tools such as Excel, Power BI, or Python.

## 💡 Key Learnings

- Practical experience with Pandas and NumPy.
- Handling real-world missing and inconsistent data.
- Data type conversion and standardization.
- Feature engineering using Python.
- Data filtering and grouping.
- Preparing datasets for business intelligence and visualization.

## 👨‍💻 Author

**T.S Muhammed Nabeel**

B.Com Taxation | Data Analytics

GitHub: [Your GitHub Profile](https://github.com/your-username)

---

⭐ If you find this project useful, feel free to star the repository!
