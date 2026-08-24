# Data Validation Rules

## 1. Identifier Rules

All primary keys must:

- Be unique
- Not be NULL
- Identify exactly one record

Examples:

customer_id
product_id
region_id
transaction_id
cost_id

---

# 2. Financial Rules

Financial amounts should use:

DECIMAL(15,2)

Examples:

- Revenue
- Salary
- Cost
- Refund
- Marketing spend
- Product cost

Financial amounts should not contain unexpected negative values unless the business process explicitly allows them.

---

# 3. Quantity Rules

Quantity should:

- Be greater than 0 for normal sales
- Be greater than 0 for normal returns
- Be stored as an integer

---

# 4. Percentage Rules

The following values should normally fall between 0 and 100:

- Discount percentage
- Utilization rate
- Productivity percentage
- Conversion rate

---

# 5. Date Rules

Dates must be valid dates.

Examples:

- Transaction date
- Registration date
- Launch date
- Cost date
- Return date
- Campaign start date
- Campaign end date

Business logic should prevent impossible sequences.

For example:

Return date should not normally occur before the original transaction date.

---

# 6. Foreign Key Rules

Foreign keys must reference valid parent records.

Examples:

sales_transactions.customer_id
→ customers.customer_id

sales_transactions.product_id
→ products.product_id

sales_transactions.region_id
→ regions.region_id

cost_transactions.region_id
→ regions.region_id

returns.transaction_id
→ sales_transactions.transaction_id

---

# 7. Revenue Validation

Revenue should be consistent with:

Quantity × Unit Price × (1 − Discount Percentage / 100)

Any difference should be documented.

---

# 8. Product Cost Validation

Total unit cost should approximately equal:

Material Cost
+ Production Cost
+ Supplier Cost

---

# 9. Return Validation

Return quantity should not exceed the quantity originally sold for the relevant transaction.

---

# 10. Campaign Validation

Campaign end date should be greater than or equal to campaign start date.

Conversions should not exceed leads generated.

---

# 11. Customer Status

Customer status should use controlled values such as:

- Active
- Inactive

---

# 12. Product Status

Product status should use controlled values such as:

- Active
- Discontinued

---

# 13. Data Quality Principle

Validation should occur at multiple stages:

Data Generation
↓
CSV Validation
↓
MySQL Import
↓
SQL Validation
↓
Python Data Quality Checks
↓
Power BI Model Validation

The objective is to identify errors as early as possible.