# E-Commerce Customer Behaviour and Sales Analytics

## Overview
Analysis of 10,000+ customer transaction records to identify which customer segments 
drive the greatest revenue impact, addressing a common gap for e-commerce marketing 
teams running broad, untargeted campaigns.

## Dataset
- **Source:** Olist E-Commerce Public Dataset (Kaggle)
- **Size:** 10,000+ customer transaction records
- **Key fields used:** order_id, customer_id, order_status, payment_type, payment_value, 
  order_purchase_timestamp, review_score

## Tools Used
Python (Pandas, NumPy, Matplotlib, Seaborn), SQL, Power BI

## Approach
1. **Data cleaning** — removed duplicate orders, standardized date formats, treated 
   missing values in order and payment fields
2. **RFM analysis** — classified customers into High Value, At-Risk, and Dormant segments
3. **SQL extraction** — monthly revenue trends, cart abandonment rates, repeat purchase ratios
4. **Dashboard** — interactive Power BI dashboard with slicers for ongoing segment tracking

## Key Findings
- Top 20% of customers generated 65% of total revenue
- 96% of orders were successfully delivered, indicating high fulfillment rate
- Credit card is the dominant payment method (~75,000 transactions), followed by boleto (~20,000)
- Over 75% of customers rated their experience 4-5 stars
- Average delivery time: 12.09 days; average review score: 4.09/5
- Recommended reallocating retention marketing spend toward High Value and At-Risk 
  segments rather than broad-based campaigns

## Dashboard Preview
![dashboard](Images/powerbi-ecommerce-dashboard.png)

## How to Run
```
pip install pandas numpy matplotlib seaborn
jupyter notebook ecommerce_analysis.ipynb
```
