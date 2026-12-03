# PacificCart - case brief and data dictionary

Teaching case for the Frontline course, Block 1 "From Question to Evidence". All PacificCart figures are synthetic and exist for teaching only.

## 1. The case

PacificCart is a fictional cross-border e-commerce company selling home & beauty products, electronics accessories, fashion and grocery items in four Southeast Asian markets: Indonesia, Thailand, Vietnam and Malaysia.

The board has approved **$250,000 of new investment for next quarter (Q4 2026)**. The CEO must decide where to put it. Three market managers each make a strong case:

| Option | Market | The manager's argument |
| --- | --- | --- |
| A | Indonesia | "We are the largest market: $255k revenue in Q3 2026." |
| B | Thailand | "We are the fastest-growing market: +51% year on year." |
| C | Vietnam | "We have the highest contribution margin: 16.4%." |

Malaysia is the smallest market and is not asking for funds, but its data is in the files.

**Decision charter (model answer):**

| Element | PacificCart |
| --- | --- |
| Owner | CEO / investment committee |
| Decision | Allocate $250k next quarter |
| Objective | Incremental contribution after costs |
| Constraints | Risk limits, operational capacity, budget |

**What the data can and cannot answer.** The files show historical revenue, costs and contribution by market and month. They do not show how a market responds to *additional* spend (incremental return). That gap is the point of the case: the defensible recommendation is a bounded test, not "put everything in Vietnam".

## 2. Files

| File | Grain (one row = ...) | Rows | Use in the course |
| --- | --- | --- | --- |
| `pacificcart_monthly_clean.csv` | one market in one month | 96 (24 months x 4 markets) | KPI tree, contribution waterfall, evidence map, boss case |
| `pacificcart_monthly_raw.csv` | one market in one month (as exported, with defects) | 97 | Defect hunt, quality log, validation pipeline |
| `pacificcart_order_lines_sample.csv` | one product line inside one order | 27 lines, 12 orders | Grain trainer: why summing `order_total_usd` double-counts |

Period: October 2024 - September 2026. Currency: USD for all markets (already converted; the conversion method is not documented - this is a deliberate "Currency?" gap for the evidence map).

## 3. Data dictionary - monthly files

| Field | Type | Definition | Rule |
| --- | --- | --- | --- |
| `record_id` | text | Unique ID of the row, `PC-0001` ... `PC-0096` | Must be unique |
| `month` | YYYY-MM | Calendar month of the transactions | 2024-10 to 2026-09 |
| `market` | text | Country of the customer | Indonesia, Thailand, Vietnam, Malaysia |
| `currency` | text | Currency of all money fields | Always `USD` |
| `orders` | integer | Number of completed orders in the month | Must be > 0 |
| `revenue_usd` | integer | Gross revenue of completed orders, before refunds | Must be > 0; month-on-month jumps above 3x need verification |
| `product_delivery_cost_usd` | integer | Cost of goods sold plus last-mile delivery | Must be >= 0 |
| `marketing_usd` | integer | Paid marketing spend attributed to the market | Must be >= 0 |
| `refunds_usd` | integer | Value of refunds issued in the month | Must be present and >= 0 |

**Derived KPIs (not stored in the files - the learner calculates them):**

- Revenue per order = `revenue_usd / orders`
- Contribution = `revenue_usd - product_delivery_cost_usd - marketing_usd - refunds_usd`
- Contribution margin = `Contribution / revenue_usd`

Contribution excludes overhead, tax and financing. Never relabel it "net profit".

## 4. Data dictionary - order-line sample

| Field | Definition |
| --- | --- |
| `order_id` | Order identifier; repeats once per product line |
| `line_no` | Line number inside the order |
| `order_date` | Date of the order |
| `market` | Customer country |
| `product_sku`, `category` | Product sold on this line |
| `qty` | Units on this line |
| `line_value_usd` | Value of this line |
| `order_total_usd` | Total of the whole order, repeated on every line of that order |

Correct order revenue = sum of `line_value_usd`, or `order_total_usd` counted once per `order_id`. Summing `order_total_usd` across all rows double-counts.

## 5. Key figures for Q3 2026 (answer key)

| Market | Revenue | Product + delivery | Marketing | Refunds | Contribution | Margin | Revenue YoY (Q3 2026 vs Q3 2025) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Indonesia | 255,000 | 166,000 | 44,000 | 15,000 | 30,000 | 11.8% | +11.6% |
| Thailand | 200,000 | 124,000 | 40,000 | 11,000 | 25,000 | 12.5% | +50.8% |
| Vietnam | 195,000 | 117,000 | 34,000 | 12,000 | 32,000 | 16.4% | +20.3% |
| Malaysia | 154,000 | 102,000 | 26,000 | 12,000 | 14,000 | 9.1% | +24.2% |

## 6. Defects planted in the raw file (answer key - do not show to learners)

| Record | Field | Raw value | Check that catches it | Consequence if missed | Correct handling |
| --- | --- | --- | --- | --- | --- |
| PC-0021 (2025-03, Indonesia) | `refunds_usd` | blank | Missing value | Contribution unknown | Ask finance for the figure; never fill it with an AI estimate |
| PC-0073 (2026-04, Indonesia) | `orders` | -15 | Domain rule (orders > 0) | Impossible orders, wrong revenue per order | Trace to source; correct to the ledger value (2,615 in the clean file) |
| PC-0080 (2026-05, Malaysia) | `revenue_usd` | 429,000 | Scale check (about 10x neighbours) | False outlier, false "growth" | Verify against the ledger; verified value is 42,900 (extra zero) |
| PC-0054 (2025-11, Thailand) | `record_id` | row appears twice | Key uniqueness | Double counting | Keep one row, log the removal |

Every correction goes into the quality log: suspicious row, rule, evidence used to resolve it, resulting decision.
