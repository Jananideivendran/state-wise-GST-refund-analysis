# State-wise GST Refund Analysis

## 1. Project Overview
This project focuses on analyzing state-wise GST refund data across India using Power BI. The analysis helps understand the distribution of CGST, SGST, IGST, and Compensation Cess refunds across different states and over time.

## 2. Dataset Description
The dataset contains state-wise GST refund information collected from the Indian Data Portal in the year of 2020-25.

**Dataset columns:**

| Column Name | Description |
|---|---|
| GST ID | Unique identification number for each record |
| Date | Date of GST refund data |
| State_name | Name of the Indian state or union territory |
| State_code | Unique GST state code |
| CGST | Central Goods and Services Tax refund   (in crores) |
| SGST | State Goods and Services Tax refund    (in crores)|
| IGST | Integrated Goods and Services Tax refund   (in crores)|
| Cess | Compensation Cess refund    (in crores)|

## 3. Project Objectives
- Analyze total GST refunds across Indian states.
- Compare CGST, SGST, IGST, and Cess contributions.
- Identify the states with the highest and lowest GST refunds.
- Analyze  yearly GST refund trends.
- Understand the distribution of GST refunds across states.
- Identify changes in GST refunds over time.

## 4. Tools and Technologies
- Microsoft Excel – Data inspection and initial cleaning.
- Power BI – Data transformation, calculations, and visualization.
- Power Query – Data cleaning and preparation.
- DAX – Calculated columns and measures.

## 5. Data Preparation
- Checked and corrected column data types.
- Converted the Date column into the appropriate date format.
- Checked missing and zero values which is not depend on GST values.
- Identified and handled inconsistent data types.
- Prepared the dataset for analysis in Power BI.

  
## 6. Data Transformation
-This data set is transformed using calculates columns like total refund value, GST contribution Percentage among all GST values and calculated measures.

## 7. Analysis and Visualizations
The Power BI dashboard includes:
- Total GST Refund.
- Total CGST, SGST, IGST, and Cess.
- State-wise GST refund comparison.
- Financial year wise GST refund trends.
- Tax component contribution analysis.
- Top-performing states based on GST refunds.

  ## Data modelling
  -The dataset is provided in a single, denormalized table containing state-wise GST 
components and refund details. 
-Created a calendar table for yearly and monthly refund analysis.
-Data modelling is **star schema** with one to many relationship using date is a key
<img width="791" height="478" alt="Screenshot 2026-12-14 224931" src="https://github.com/user-attachments/assets/ed24827f-cbd1-4a10-ad67-6cedf406bc47" />


## 8. Key Insights
The analysis identifies,
- Maharashtra is the highest contributing state of GST refund values.
- Meghalaya and Tripura has lowest Refund values states.
- in union territory, Delhi contributes more than other union territories.
- Among four GST components IGST contributes more than CGST, SGST and CESS.
- 2024-25 financial year has reported high GST refund values. it is gradually increases over the year. 
- Trends and variations in state-wise GST refunds.

## 9. Conclusion
This state wise GST refund distribution project shows that, how the 
GST values like CGST, SGST, IGST, compensation CESS spread among the states of 
India over the time period

## 10. Dash board
<img width="1425" height="739" alt="Screenshot 2026-12-15 115545" src="https://github.com/user-attachments/assets/6128998e-70f3-495d-bf99-02ff0c349295" />

.
