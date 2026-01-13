# Customer Sales & Churn Analysis

## Project Overview
This project focuses on advanced data manipulation using **Python Pandas**.  
The objective is to analyze customer sales data along with customer churn information by cleaning, merging, and aggregating multiple datasets.

This project is submitted for **Task 5 – Week 5: Advanced Data Manipulation with Pandas**.

---

## Objectives
- Load and explore multiple CSV datasets
- Clean and preprocess data using Pandas
- Merge customer and sales datasets using a common key
- Perform multiple aggregations to extract insights

---

## Tools & Technologies
- Python 3
- Pandas
- Jupyter Notebook

---

## Project Structure
customer-analysis/
│
├── customer_analysis.ipynb
├── sales_data.csv
├── customer_churn.csv
└── README.md

---

## Setup Instructions
1. Install Python (3.x recommended)
2. Install required library:
3. Open Jupyter Notebook
4. Place all CSV files in the same directory as the notebook
5. Run `customer_analysis.ipynb`

---

## Dataset Description
### sales_data.csv
Contains sales-related information including:
- Date
- Product
- Quantity
- Price
- Customer_ID
- Region
- Total_Sales

### customer_churn.csv
Contains customer-related information including:
- Customer_ID
- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- PaymentMethod
- PaperlessBilling
- SeniorCitizen

---

## Data Processing Steps
1. Loaded both CSV files using Pandas
2. Checked and handled missing values
3. Merged datasets using `Customer_ID` as the common key
4. Created a final merged dataframe for analysis

---

## Aggregations Performed
1. **Total Sales per Customer**
2. **Average Sales by Region**
3. **Total Quantity Sold per Product**

Additional aggregations were performed for deeper analysis.

---

## Screenshots
The notebook includes screenshots showing:
- Loaded datasets
- Merged dataframe
- Aggregation results

---

## Technical Requirements Fulfilled
- Pandas used for all data manipulation
- Multiple CSV files processed
- Data merging/joining implemented
- At least three different aggregations created
- Clean and well-structured Jupyter Notebook

---

## Conclusion
This project demonstrates effective use of Pandas for real-world data analysis tasks such as data cleaning, merging, and aggregation, fulfilling all the requirements of the assignment.
