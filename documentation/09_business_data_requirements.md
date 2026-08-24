# Business Data Requirements

## 1. Purpose

The purpose of this document is to identify the data required to answer NovaRetail's business questions and support the project's financial, operational, profitability, and transformation analysis.

The data requirements will be used to design the database in the next phase.

---

# 2. Revenue Analysis

## Business Questions

* Is revenue growing over time?
* Which products generate the most revenue?
* Which regions generate the most revenue?
* Which channels generate the most revenue?
* Which customer segments generate the most revenue?

## Required Data

* Transaction ID
* Order ID
* Transaction date
* Customer ID
* Product ID
* Region ID
* Sales channel
* Quantity
* Unit price
* Discount percentage
* Revenue

---

# 3. Product Profitability

## Business Questions

* Which products generate the highest profit?
* Which products have low margins?
* Which products are loss-making?
* Which products are becoming less profitable?

## Required Data

* Product ID
* Product name
* Category
* Subcategory
* Supplier ID
* Standard cost
* Base price
* Product cost
* Product cost history
* Sales quantity
* Selling price
* Discount
* Revenue
* Transaction date

---

# 4. Cost Analysis

## Business Questions

* Which cost categories are largest?
* Which costs are increasing fastest?
* Which departments have the highest costs?
* Which regions have high operating costs?

## Required Data

* Cost ID
* Cost date
* Department
* Region ID
* Cost category
* Cost subcategory
* Cost amount

---

# 5. Regional Profitability

## Business Questions

* Which regions generate the most revenue?
* Which regions generate the most profit?
* Which regions have poor margins?
* Which regions have rapidly increasing costs?

## Required Data

* Region ID
* Region name
* City
* Zone
* Market type
* Sales revenue
* Product costs
* Operating costs
* Logistics costs
* Return costs
* Marketing spend
* Transaction date

---

# 6. Customer Profitability

## Business Questions

* Which customers generate the most revenue?
* Which customers generate the most profit?
* Which customers have high cost-to-serve?
* Which customer segments are most profitable?

## Required Data

* Customer ID
* Customer name
* Customer segment
* Region ID
* Acquisition channel
* Registration date
* Customer status
* Sales revenue
* Product costs
* Delivery costs
* Service costs
* Return costs
* Marketing costs

---

# 7. Channel Profitability

## Business Questions

* Which channel has the highest revenue?
* Which channel has the highest margin?
* Which channels have high discounts?
* Which channels have high return rates?

## Required Data

* Sales channel
* Revenue
* Quantity
* Discount
* Product cost
* Return quantity
* Refund amount
* Processing cost
* Logistics cost

---

# 8. Return Analysis

## Business Questions

* Which products have high return rates?
* Which channels have high return rates?
* What are the major return reasons?
* What is the financial impact of returns?

## Required Data

* Return ID
* Transaction ID
* Return date
* Product ID
* Return quantity
* Return reason
* Refund amount
* Processing cost

---

# 9. Discount Analysis

## Business Questions

* Which products receive the highest discounts?
* Which channels use aggressive discounting?
* Is discounting reducing profitability?

## Required Data

* Transaction ID
* Product ID
* Customer ID
* Channel
* Transaction date
* Quantity
* Unit price
* Discount percentage
* Revenue
* Product cost

---

# 10. Marketing Analysis

## Business Questions

* Which campaigns generate the most conversions?
* Which campaigns provide the best marketing ROI?
* Which regions have high marketing spend but weak performance?

## Required Data

* Campaign ID
* Campaign name
* Marketing channel
* Region ID
* Start date
* End date
* Spend
* Leads generated
* Conversions

---

# 11. Employee and Operational Analysis

## Business Questions

* Which departments have high employee costs?
* Which regions have low employee utilization?
* Are high employee costs associated with low productivity?

## Required Data

* Employee ID
* Department
* Region ID
* Role
* Salary
* Utilization rate
* Productivity score
* Joining date

---

# 12. Time-Based Analysis

All major business areas should support time-based analysis.

Required time attributes include:

* Date
* Year
* Quarter
* Month
* Month number

These will allow analysis of:

* Revenue growth
* Cost growth
* Profit growth
* Margin trends
* Seasonal patterns
* Cost changes over time
