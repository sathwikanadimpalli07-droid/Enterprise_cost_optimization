# Data Model Review

## 1. Purpose

The purpose of this review is to validate that the proposed data model can support the project's business questions, KPIs, profitability analysis, root cause analysis, and transformation opportunity analysis.

---

# 2. Business Area Coverage

| Business Area | Required Analysis | Supporting Entity | Status |
|---|---|---|---|
| Revenue | Revenue trends | Sales Transactions | Covered |
| Product Revenue | Product sales | Products + Sales | Covered |
| Product Profitability | Product margin | Products + Sales + Product Cost History | Covered |
| Cost Analysis | Cost trends | Cost Transactions | Covered |
| Regional Analysis | Regional revenue/cost/profit | Regions + Sales + Costs | Covered |
| Customer Profitability | Customer profit | Customers + Sales + Costs | Covered |
| Channel Analysis | Channel profitability | Sales Transactions | Covered |
| Return Analysis | Return rate and return costs | Returns + Sales | Covered |
| Discount Analysis | Discount impact | Sales Transactions | Covered |
| Marketing Analysis | Campaign effectiveness | Marketing Campaigns | Covered |
| Employee Analysis | Workforce cost/productivity | Employees | Covered |
| Time Analysis | Monthly/quarterly trends | Transaction dates | Covered |

---

# 3. Critical Data Validation

The model must support the following calculations:

### Revenue

Revenue can be calculated from:

Quantity × Unit Price × (1 − Discount)

### Gross Profit

Revenue − Product Cost

### Operating Profit

Revenue − Product Cost − Operating Costs

### Customer Profitability

Customer Revenue − Customer-Related Costs

### Return Rate

Returned Quantity / Sold Quantity

### Cost-to-Revenue Ratio

Total Cost / Revenue

---

# 4. Important Design Observation

A single sales transaction should not be treated as the source for all costs.

For example:

- Product cost belongs to the product/cost structure.
- Logistics costs belong to operational cost data.
- Marketing costs belong to marketing activity.
- Employee costs belong to workforce data.
- Return costs belong to returns.

These should be analyzed separately and combined at the appropriate business level.

This prevents incorrect double counting.

---

# 5. Final Core Entities

The project will use the following nine core entities:

1. Customers
2. Products
3. Regions
4. Sales Transactions
5. Cost Transactions
6. Product Cost History
7. Returns
8. Marketing Campaigns
9. Employees

---

# 6. Model Readiness

The proposed model is considered sufficient to proceed to detailed database design.

Before implementation, we still need to define:

- Primary keys
- Foreign keys
- Data types
- Constraints
- Indexes
- Nullability
- Naming conventions

These will be defined in the next stages.