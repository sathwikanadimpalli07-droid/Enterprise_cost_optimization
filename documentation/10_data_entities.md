# Data Entities

## 1. Customers

Represents customers who purchase NovaRetail products.

### Key information

* Customer identity
* Customer segment
* Region
* Acquisition channel
* Registration date
* Customer status

---

## 2. Products

Represents products sold by NovaRetail.

### Key information

* Product identity
* Product category
* Subcategory
* Supplier
* Standard cost
* Base price
* Launch date
* Product status

---

## 3. Regions

Represents NovaRetail's geographic operating areas.

### Key information

* Region
* City
* Zone
* Market type

---

## 4. Sales Transactions

Represents individual sales transactions.

### Key information

* Transaction date
* Customer
* Product
* Region
* Channel
* Quantity
* Price
* Discount
* Revenue

---

## 5. Cost Transactions

Represents business operating costs.

### Key information

* Cost date
* Department
* Region
* Cost category
* Cost subcategory
* Amount

---

## 6. Product Cost History

Represents changes in product costs over time.

### Key information

* Product
* Effective date
* Material cost
* Production cost
* Supplier cost
* Total unit cost

---

## 7. Returns

Represents products returned by customers.

### Key information

* Transaction
* Return date
* Return quantity
* Return reason
* Refund amount
* Processing cost

---

## 8. Marketing Campaigns

Represents marketing campaigns conducted by NovaRetail.

### Key information

* Campaign
* Marketing channel
* Region
* Campaign period
* Marketing spend
* Leads
* Conversions

---

## 9. Employees

Represents NovaRetail's workforce.

### Key information

* Department
* Region
* Role
* Salary
* Utilization
* Productivity
* Joining date

---

# Entity Summary

| Entity               | Main Purpose                       |
| -------------------- | ---------------------------------- |
| Customers            | Customer analysis                  |
| Products             | Product and margin analysis        |
| Regions              | Geographic analysis                |
| Sales Transactions   | Revenue analysis                   |
| Cost Transactions    | Cost analysis                      |
| Product Cost History | Product cost trends                |
| Returns              | Return analysis                    |
| Marketing Campaigns  | Marketing effectiveness            |
| Employees            | Workforce and operational analysis |

These entities provide the foundational business data required to answer the project's defined business questions.
