## 1. Project Overview
This project analyzes E-Commerce sales data using PostgreSQL / SQL and 8 related tables.
The main focus is on Revenue, Profit, Growth, Category, Region, Customer Behaviour,
Payment Method, Discount Impact and Delivery Performance.

Analysis is done on **Delivered orders only** for Revenue / Profit / Category / Region / Payment / Discount,
so that Cancelled, Returned and Shipped orders do not inflate sales.

## 2. Dataset — 8 Tables

| # | Table | Rows | Key Columns | Role |
| --- | --- | --- | --- | --- |
| 1 | orders | 120,000 | order_id, customer_id, order_date, order_status, shipped_date, delivered_date, promised_date | Main order header |
| 2 | order_items | 192,445 | order_item_id, order_id, product_id, quantity, discount_pct, unit_price, item_total, shipping_fee | Line-level sales |
| 3 | payments | 120,000 | payment_id, order_id, payment_method, payment_amount, payment_status, payment_date | Payment info |
| 4 | customers | 50,000 | customer_id, customer_name, gender, city, state, region, signup_date, email | Customer master |
| 5 | products | 5,000 | product_id, product_name, category_id, seller_id, price, cost_price | Product master |
| 6 | categories | 12 | category_id, category_name, parent_group | Category master |
| 7 | sellers | 500 | seller_id, seller_name, city, state, joined_date | Seller master |
| 8 | reviews | 72,304 | review_id, order_id, customer_id, rating, review_date, review_comment | Ratings |

## 3. How Tables Are Joined (ERD in words)
- `orders.order_id` → `order_items.order_id` (1 order = many items)
- `orders.order_id` → `payments.order_id` (1 order = 1 payment)
- `orders.order_id` → `reviews.order_id` (1 order = 0/1 review)
- `orders.customer_id` → `customers.customer_id`
- `order_items.product_id` → `products.product_id`
- `products.category_id` → `categories.category_id`
- `products.seller_id` → `sellers.seller_id`

Profit formula used:
`Profit = item_total - (cost_price * quantity)`

## 4. Key Findings

### 4.1 KPI Summary (Delivered Orders Only)
- Total Revenue: 690,462,853
- Total Profit: 164,341,959
- Profit Margin: 23.8%
- Total Delivered Orders: 103,291
- Average Order Value: 6,684.64
- Customers Who Ordered: 41,077 (out of 50,000 customers in master)
- Period: Jan 2023 - Dec 2024

> The business is profitable, with a profit of 23.80 on every 100 of sales.

### 4.2 Monthly Revenue, Profit & Orders
- Monthly revenue ranged between 26,808,637 and 30,786,888.
- Highest Revenue: Jan 2024 — Revenue 30,786,888, Profit 7,149,544, Orders 4,535
- Lowest Revenue: Feb 2023 — Revenue 26,808,637, Profit 6,488,910, Orders 4,002
- Lowest Profit: Dec 2024 — Profit 6,348,915, Revenue 27,315,564, Orders 4,123
- Overall, revenue is stable with no major crash.

### 4.3 Month-over-Month Revenue Growth
- Growth is volatile and not stable.
- Best Growth: May 2023 — +10.7%
- Worst Drop: Feb 2024 — -10.7%
- Other major moves: Feb 2023: -9.3%, Mar 2023: +9.1%, Apr 2023: -6.6%, Mar 2024: +7.9%, Jan 2024: +6.5%, Aug 2024: +7.6%, Oct 2024: +5.4%
- Jul-Dec 2024: Jul -4.3%, Aug +7.6%, Sep -5.2%, Oct +5.4%, Nov -4.4%, Dec -3.5%

### 4.4 Category-wise Performance (Delivered)
| Category | Revenue | Profit | Margin % |
| --- | --- | --- | --- |
| Mobiles | 266,601,875 | 63,945,486 | 24.0% |
| Appliances | 131,692,191 | 30,684,083 | 23.3% |
| Furniture | 108,661,275 | 26,181,698 | 24.1% |
| Electronics | 71,942,930 | 17,170,204 | 23.9% |
| Sports | 25,797,150 | 6,020,786 | 23.3% |
| Fashion - Women | 20,746,069 | 4,903,138 | 23.6% |
| Home & Kitchen | 20,449,595 | 4,816,059 | 23.6% |
| Fashion - Men | 15,685,585 | 3,784,544 | 24.1% |
| Toys | 10,789,601 | 2,671,395 | 24.8% |
| Beauty | 8,248,645 | 1,867,861 | 22.6% |
| Books | 5,463,234 | 1,252,769 | 22.9% |
| Grocery | 4,384,703 | 1,043,936 | 23.8% |

> Insight: Mobiles alone contribute ~38.6% of total revenue and is the biggest driver.
> Toys has the highest margin (24.8%) and Beauty has the lowest (22.6%). No category is in loss.

### 4.5 Region-wise Sales (Delivered)
| Region | Revenue | Ordering Customers |
| --- | --- | --- |
| West | 153,665,678 | 9,180 |
| South | 153,597,936 | 9,008 |
| North | 153,047,685 | 9,180 |
| East | 115,871,361 | 6,887 |
| Central | 114,280,191 | 6,822 |

> Insight: West, South and North are almost equal at around 153M.
> East and Central are behind at 114-115M, which is where growth opportunity exists.

### 4.6 Top 10 Customers by Spend (Delivered)
| Customer ID | Orders | Total Spent |
| --- | --- | --- |
| 4500 | 103 | 646,627 |
| 18853 | 68 | 507,453 |
| 12066 | 63 | 466,761 |
| 21706 | 49 | 446,730 |
| 49886 | 42 | 399,071 |
| 31984 | 50 | 396,506 |
| 41486 | 32 | 374,754 |
| 36841 | 43 | 369,289 |
| 37302 | 28 | 364,451 |
| 41122 | 39 | 362,038 |

> Insight: Top 10 customers together spent 4,333,680.
> Top customer 4500 spent 646,627 in 103 orders.

### 4.7 New vs Repeat Customers (Based on Delivered Orders)
| Customer Type | Customers | % |
| --- | --- | --- |
| Repeat (2+ orders) | 27,053 | 65.9% |
| New (1 order) | 14,024 | 34.1% |
| Total Ordering Customers | 41,077 | 100% |

> Insight: 65.9% ordering customers are repeat customers, which shows very strong retention.
> The business is not dependent only on new customers.

### 4.8 Payment Method Share (Delivered)
| Payment Method | Orders | % |
| --- | --- | --- |
| UPI | 43,383 | 42.0% |
| Credit Card | 18,600 | 18.0% |
| Debit Card | 15,395 | 14.9% |
| Cash on Delivery | 12,382 | 12.0% |
| Net Banking | 8,303 | 8.0% |
| Wallet | 5,228 | 5.1% |

> Insight: UPI alone is 42%, the biggest payment mode.
> UPI + Cards together make 74.9% digital payments. COD is only 12%, which shows good customer trust.

### 4.9 Effect of Discount on Profit Margin (Delivered)
| Discount % | Revenue | Margin % |
| --- | --- | --- |
| 0% | 262,453,878 | 29.9% |
| 5% | 145,146,854 | 26.1% |
| 10% | 133,261,864 | 22.1% |
| 15% | 62,886,991 | 17.6% |
| 20% | 60,776,185 | 12.1% |
| 30% | 25,937,080 | 0.2% |

> Insight: As discount increases, margin directly falls.
> At 0% discount, margin is 29.9%, but at 30% discount, margin is only 0.2%, which means almost zero profit.
> The highest revenue (38%) comes from 0% discount orders, which is a good sign.

### 4.10 Delivery Performance (Delivered)
- Average Delivery Days: 6.5 days
- Late Delivery %: 49.8% (delivered_date > promised_date)

> Insight: Almost half (49.8%) of orders are late. This is the biggest problem in the project.
> Average delivery time of 6.5 days is also quite high.

### 4.11 Effect of Late Delivery on Rating
| Delivery | Reviews | Avg Rating |
| --- | --- | --- |
| On Time | 36,314 | 4.10 |
| Late | 35,990 | 2.81 |

> Insight: On-time delivery rating is 4.10, while late delivery rating falls to 2.81,
> a drop of 1.29 points. Late delivery directly damages customer satisfaction.

### 4.12 Order Status Share (All 120,000 Orders)
| Order Status | Orders | % |
| --- | --- | --- |
| Delivered | 103,291 | 86.1% |
| Cancelled | 8,295 | 6.9% |
| Returned | 4,746 | 4.0% |
| Shipped | 3,668 | 3.1% |

> Insight: 86.1% of orders were delivered. Cancellations (6.9%) and returns (4.0%)
> together make up about 10.9% of orders, so roughly 1 in 9 orders does not end in a sale.
> Another 3.1% were still in transit (Shipped).

## 5. Final Conclusion
1. The business is profitable and stable, with a 23.8% margin.
2. Mobiles, UPI, Repeat Customers (65.9%) and West/South/North are the main strengths.
3. The 3 biggest problems are: Late Delivery 49.8%, Margin crash on discount (0.2% at 30% discount), and Cancel + Return 10.9%.
4. Late delivery drops rating from 4.10 to 2.81.

## 6. Recommendations
- Reduce delivery time from 6.5 days and bring late delivery down from 49.8%. This is the first priority.
- Reduce or stop 30% discount, as profit is almost zero on it.
- Focus on growth in East and Central regions.
- Give loyalty offers to top and repeat customers.
- Analyse the reasons for Cancellation and Return separately.

## 7. Files in this Repo
- `README.md` - This report
- `analysis.sql` - Full SQL code with cleaning + analysis + insights
- `customers.csv`, `sellers.csv`, `categories.csv`, `products.csv`, `orders.csv`, `order_items.csv`, `payments.csv`, `reviews.csv` - 8 tables dataset
