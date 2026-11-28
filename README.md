# BlinkIT Grocery Sales Analysis

## Project Overview
This project analyzes BlinkIT grocery sales data across products, categories, outlets, and locations to identify sales drivers, assess data reliability, and provide actionable recommendations for management.

## Objectives Covered
- **Objective 1:** Understand the Business and Its Sales Performance (Tasks 1.1 – 1.4)
- **Objective 2:** Make Sure the Available Information Is Reliable (Tasks 2.1 – 2.4)
- **Objective 3:** Find Out What Is Driving Better Sales Performance (Tasks 3.1 – 3.4)
- **Objective 4:** Help Management Make Better Business Decisions (Tasks 4.1 – 4.4)

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## How to Run in Google Colab
1. Open a new notebook in **Google Colab**.
2. Add the Markdown sections into Text cells and the Python snippets into Code cells.
3. Run the upload cell and select `BlinkIT Grocery Data.xlsx` (or `BlinkIT Grocery Data (1).xlsx`).
4. Execute the cells sequentially from top to bottom.

## Key Findings Summary
- **Dataset Scope:** 8,523 records across 1,559 unique items, 16 product categories (`Item Type`), and 10 outlets (`Outlet Identifier`).
- **Overall Sales & Ratings:** Total sales are **$1,201,681.49** (mean **$140.99**, median **$143.01**), and the average customer rating is **3.97** out of 5.
- **Data Cleaning:** No exact duplicate rows were found; missing `Item Weight` values were imputed, `Item Fat Content` labels (`LF`, `low fat`, `Low Fat`, `reg`, `Regular`) were standardized, and zero `Item Visibility` entries were handled using category medians.
- **Top Drivers:** **Fruits and Vegetables** and **Snack Foods** lead category sales, while **Supermarket Type1** contributes the largest share of overall outlet revenue.
