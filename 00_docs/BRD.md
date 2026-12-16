# Bazaarly Data Lakehouse: Business Requirements Document

## 1. Problem
Bazaarly's raw exports (customers, sellers, products, orders, order items, payments, returns, reviews, marketing spend) are not trusted. They contain duplicates, inconsistent formats, test accounts and changed status values, so dashboards and AI answers built on them can be wrong.

## 2. Goal
Build a Bronze -> Silver -> Gold pipeline so every later dashboard and question runs on clean, consistent data.

- **Bronze:** raw CSVs loaded unchanged
- **Silver:** typed, deduplicated, standardised data
- **Gold:** star schema (fact_orders, dim_customer, dim_product, dim_seller, dim_date)

## 3. Stakeholders
- Leadership (consumers of dashboards)
- Vikram Sethi (status value changes, July migration)
- Data Engineering (source data, payments load issue)

## 4. Scope
- 10 tables, orders from 2024-25, 32 cities
- Tools: Databricks Free Edition (SQL/Python), Power BI, GitHub
- Out of scope: real-time pipelines, predictive models

## 5. Success Criteria
- Row counts reconcile across Bronze, Silver and Gold
- No duplicate orders in the fact table
- Revenue in Gold ties back to Silver
- Every cleaning rule and rejected row is documented
- Star schema and data-quality report delivered

## 6. Business Questions
1. What is monthly GMV and how is it trending?
2. Which cities and categories earn the most revenue?
3. What is the return rate, and which reasons and categories drive it?
4. What % of orders are delivered late?
5. Do late deliveries receive lower ratings?
6. How do Gold, Silver and Bronze tier sellers perform?
7. Which payment methods are most used? How common are split payments and EMI?
8. Which marketing channel gives the best return on spend?
9. How many customers are repeat buyers vs one-time buyers?
10. Which products have the highest returns or lowest ratings?

## 7. KPI Definitions

| KPI | Formula |
|---|---|
| GMV | Sum of (selling price x quantity) across all order items |
| Net revenue | GMV minus completed refunds |
| AOV | GMV / number of orders |
| Return rate | Orders with a return / delivered orders |
| On-time % | Orders delivered on or before promised date / delivered orders |
| Avg rating | Average of review star ratings |
| Marketing ROI | Revenue attributed to channel / spend on channel |

**Decision:** GMV is counted before returns. Net revenue is after completed refunds only (pending and rejected refunds are not deducted).

## 8. Assumptions (to update as I work)
- QA/test customer accounts are excluded from analysis but kept in a quarantine table.
- Order timestamps before and after 1 Jul 2025 are converted to one standard format.
- Payment method for post-July orders is derived from the payments table.
