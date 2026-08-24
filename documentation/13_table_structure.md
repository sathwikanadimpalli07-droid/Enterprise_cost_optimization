# Table Structure

## 1. customers

| Column | Data Type | Description |
|---|---|---|
| customer_id | INT | Unique customer identifier |
| customer_name | VARCHAR | Customer name |
| customer_segment | VARCHAR | Customer classification |
| region_id | INT | Customer's region |
| acquisition_channel | VARCHAR | Customer acquisition source |
| registration_date | DATE | Registration date |
| customer_status | VARCHAR | Active/inactive status |

Primary Key: customer_id

Foreign Key: region_id → regions.region_id

---

## 2. products

| Column | Data Type | Description |
|---|---|---|
| product_id | INT | Unique product identifier |
| product_name | VARCHAR | Product name |
| category | VARCHAR | Product category |
| subcategory | VARCHAR | Product subcategory |
| supplier_id | INT | Supplier identifier |
| standard_cost | DECIMAL | Standard product cost |
| base_price | DECIMAL | Standard selling price |
| launch_date | DATE | Product launch date |
| product_status | VARCHAR | Product status |

Primary Key: product_id

---

## 3. regions

| Column | Data Type | Description |
|---|---|---|
| region_id | INT | Unique region identifier |
| region_name | VARCHAR | Region name |
| city | VARCHAR | Primary city |
| zone | VARCHAR | Geographic zone |
| market_type | VARCHAR | Market classification |

Primary Key: region_id

---

## 4. sales_transactions

| Column | Data Type | Description |
|---|---|---|
| transaction_id | BIGINT | Unique transaction identifier |
| order_id | VARCHAR | Order identifier |
| transaction_date | DATE | Sale date |
| customer_id | INT | Customer |
| product_id | INT | Product |
| region_id | INT | Region |
| channel | VARCHAR | Sales channel |
| quantity | INT | Units sold |
| unit_price | DECIMAL | Selling price per unit |
| discount_percentage | DECIMAL | Discount percentage |
| revenue | DECIMAL | Transaction revenue |

Primary Key: transaction_id

Foreign Keys:

customer_id → customers.customer_id

product_id → products.product_id

region_id → regions.region_id

---

## 5. cost_transactions

| Column | Data Type | Description |
|---|---|---|
| cost_id | BIGINT | Unique cost identifier |
| cost_date | DATE | Cost date |
| department | VARCHAR | Responsible department |
| region_id | INT | Region |
| cost_category | VARCHAR | Main cost category |
| cost_subcategory | VARCHAR | Detailed cost type |
| amount | DECIMAL | Cost amount |

Primary Key: cost_id

Foreign Key:

region_id → regions.region_id

---

## 6. product_cost_history

| Column | Data Type | Description |
|---|---|---|
| cost_record_id | BIGINT | Cost record identifier |
| product_id | INT | Product |
| effective_date | DATE | Date cost became effective |
| material_cost | DECIMAL | Material cost |
| production_cost | DECIMAL | Production cost |
| supplier_cost | DECIMAL | Supplier cost |
| total_unit_cost | DECIMAL | Total unit cost |

Primary Key: cost_record_id

Foreign Key:

product_id → products.product_id

---

## 7. returns

| Column | Data Type | Description |
|---|---|---|
| return_id | BIGINT | Return identifier |
| transaction_id | BIGINT | Original transaction |
| return_date | DATE | Return date |
| return_quantity | INT | Units returned |
| return_reason | VARCHAR | Reason for return |
| refund_amount | DECIMAL | Refund amount |
| processing_cost | DECIMAL | Return processing cost |

Primary Key: return_id

Foreign Key:

transaction_id → sales_transactions.transaction_id

---

## 8. marketing_campaigns

| Column | Data Type | Description |
|---|---|---|
| campaign_id | INT | Campaign identifier |
| campaign_name | VARCHAR | Campaign name |
| channel | VARCHAR | Marketing channel |
| region_id | INT | Target region |
| start_date | DATE | Campaign start |
| end_date | DATE | Campaign end |
| spend | DECIMAL | Campaign expenditure |
| leads_generated | INT | Leads generated |
| conversions | INT | Conversions |

Primary Key: campaign_id

Foreign Key:

region_id → regions.region_id

---

## 9. employees

| Column | Data Type | Description |
|---|---|---|
| employee_id | INT | Employee identifier |
| department | VARCHAR | Department |
| region_id | INT | Employee region |
| role | VARCHAR | Employee role |
| salary | DECIMAL | Salary |
| utilization_rate | DECIMAL | Utilization percentage |
| productivity_score | DECIMAL | Productivity measure |
| joining_date | DATE | Joining date |

Primary Key: employee_id

Foreign Key:

region_id → regions.region_id