# Entity Relationships

## 1. Customer → Sales

One customer can have many sales transactions.

**Relationship:**

Customer `1 : Many` Sales Transactions

**Reason:**

A customer can place multiple orders over time.

---

## 2. Product → Sales

One product can appear in many sales transactions.

**Relationship:**

Product `1 : Many` Sales Transactions

**Reason:**

A product can be sold many times.

---

## 3. Region → Customers

One region can contain many customers.

**Relationship:**

Region `1 : Many` Customers

---

## 4. Region → Sales

One region can have many sales transactions.

**Relationship:**

Region `1 : Many` Sales Transactions

---

## 5. Region → Costs

One region can have many cost transactions.

**Relationship:**

Region `1 : Many` Cost Transactions

---

## 6. Product → Product Cost History

One product can have multiple cost records over time.

**Relationship:**

Product `1 : Many` Product Cost History

**Reason:**

Product costs can change due to supplier pricing, material costs, production costs, or other factors.

---

## 7. Sales Transaction → Returns

One sales transaction may have zero or more return records.

**Relationship:**

Sales Transaction `1 : Many` Returns

**Reason:**

A transaction may be partially or completely returned, depending on the business process.

---

## 8. Region → Marketing Campaigns

One region can have multiple marketing campaigns.

**Relationship:**

Region `1 : Many` Marketing Campaigns

---

## 9. Region → Employees

One region can have many employees.

**Relationship:**

Region `1 : Many` Employees

---

# Relationship Summary

| Parent Entity | Child Entity         | Relationship |
| ------------- | -------------------- | ------------ |
| Customer      | Sales                | 1 : Many     |
| Product       | Sales                | 1 : Many     |
| Region        | Customers            | 1 : Many     |
| Region        | Sales                | 1 : Many     |
| Region        | Costs                | 1 : Many     |
| Product       | Product Cost History | 1 : Many     |
| Sales         | Returns              | 1 : Many     |
| Region        | Marketing            | 1 : Many     |
| Region        | Employees            | 1 : Many     |

# Important Design Principle

Sales transactions will act as a major transactional entity because they connect:

Customer + Product + Region + Channel + Time + Revenue.

Other business processes such as returns, costs, marketing, and employee operations will be analyzed alongside sales to understand their effect on profitability.

The exact database relationships, keys, normalization, and indexing strategy will be finalized during the database design phase.
