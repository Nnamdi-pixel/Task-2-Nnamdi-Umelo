# 🛒 E-Commerce Sales — Exploratory Data Analysis (EDA)
### DecodeLabs Industrial Training · Project 2 · Data Analytics Internship

---

## 📌 Project Overview

This project presents a structured Exploratory Data Analysis (EDA) of a 1,200-record e-commerce sales dataset. The objective was to move beyond surface-level reporting and apply the **IPO Framework** (Input → Process → Output) to uncover the underlying patterns, distributions, and business signals hidden within the raw transactional data.

The analysis was conducted entirely in **Microsoft Excel**, using pivot tables, descriptive statistics, IQR-based outlier detection, and a consolidated executive summary — demonstrating the ability to transform a static table of numbers into actionable business intelligence.

---

## 🗂️ Dataset Overview

| Attribute | Detail |
|---|---|
| **Source** | DecodeLabs Industrial Training Dataset |
| **Records** | 1,200 orders |
| **Time Scope** | Multi-month transactional period |
| **Tool Used** | Microsoft Excel (Pivot Tables, Statistical Functions) |

**Key Columns:**

`OrderID` · `Date` · `Customer_ID` · `Product` · `Quantity` · `Unit_Price($)` · `Shipping_Address` · `Payment_Method` · `Order_Status` · `TrackingNumber` · `ItemsInCart` · `CouponCode` · `ReferralSource` · `TotalPrice`

---

## 🔬 Analytical Methodology

The project was structured into five sequential analytical stages, each housed in a dedicated worksheet:

### Step 1 — Data Inspection & Cleaning (`Clean_Dataset`)

- Reviewed all 14 columns for data types, completeness, and structural consistency
- Confirmed no missing values or duplicate OrderIDs in the 1,200-row dataset
- Validated that `TotalPrice` = `Quantity × Unit_Price($)` across all records
- Standardised date formatting and confirmed categorical fields (Product, Order_Status, Payment_Method, ReferralSource, CouponCode) were clean and consistently labelled

---

### Step 2 — Descriptive Statistics (`Descriptive_Statistics`)

Computed the five-number summary and key central tendency metrics for all four numerical variables:

| Metric | Quantity | Unit Price ($) | Items in Cart | Total Price ($) |
|---|---|---|---|---|
| **Mean** | 2.95 | 356.41 | 5.49 | 1,053.97 |
| **Median** | 3 | 364.21 | 5 | 823.62 |
| **Mode** | 1 | 629.34 | 5 | 2,517.36 |
| **Minimum** | 1 | 11.39 | 1 | 11.39 |
| **Maximum** | 5 | 699.93 | 10 | 3,456.40 |
| **Sum** | 3,535 | 427,695.30 | 6,582 | 1,264,761.96 |
| **Skewness** | 0.028 | -0.027 | 0.001 | 0.891 |

**Key Observation:** Total Price has a positive skew of 0.891, indicating a right-skewed distribution driven by a small number of high-value orders. This divergence between the mean ($1,053.97) and the median ($823.62) signals that the **median is the more reliable central tendency measure** for pricing analysis — consistent with the principle that the mean is sensitive to outliers.

---

### Step 3 — Product & Revenue Analysis (`Product_Analysis`)

Aggregated total and average metrics by product category using pivot tables:

**Total Revenue by Product:**

| Product | Total Revenue ($) | Total Quantity | Avg Unit Price ($) |
|---|---|---|---|
| Chair | 195,620.11 | 562 | 355.66 |
| Printer | 195,612.61 | 542 | 351.71 |
| Laptop | 192,126.56 | 535 | 357.71 |
| Tablet | 186,568.95 | 497 | 367.68 |
| Monitor | 175,651.41 | 480 | 358.66 |
| Desk | 167,459.93 | 508 | 329.61 |
| Phone | 151,722.39 | 411 | 375.22 |
| **Total** | **1,264,761.96** | **3,535** | **356.41** |

**Key Observation:** Revenue is broadly distributed across all seven product categories, suggesting no single product is disproportionately driving business performance. However, Chair and Printer lead on total revenue while Phone generates the lowest revenue despite having the highest average unit price — a signal that Phone has the lowest order volume in the dataset.

---

### Step 4 — Order Status & Channel Analysis (`Order_and_Channel_Analysis`)

**Referral Source Performance:**

| Channel | Total Revenue ($) | Orders |
|---|---|---|
| Instagram | 275,285.45 | 259 |
| Email | 261,808.55 | 250 |
| Google | 250,441.48 | 241 |
| Facebook | 250,410.90 | 228 |
| Referral | 226,815.58 | 222 |

**Payment Method Distribution:**

| Method | Count | Rate (%) |
|---|---|---|
| Online | 258 | 21.5% |
| Cash | 246 | 20.5% |
| Credit Card | 234 | 19.5% |
| Debit Card | 232 | 19.3% |
| Gift Card | 230 | 19.2% |

**Order Status Breakdown:**

| Status | Count | Rate (%) |
|---|---|---|
| Cancelled | 250 | 20.8% |
| Returned | 247 | 20.6% |
| Pending | 237 | 19.8% |
| Shipped | 235 | 19.6% |
| Delivered | 231 | 19.3% |

**Key Observation:** Payment method and order status distributions are strikingly uniform — all five payment methods sit within a 2-percentage-point range of each other, and all five order statuses fall within a 1.5-point range. This near-perfect uniformity is atypical of real-world e-commerce and may indicate a synthetically generated or stratified dataset. From a business standpoint, the **20.8% cancellation rate is a critical red flag** requiring operational investigation.

---

### Step 5 — Outlier Detection (`Outlier_Analysis`)

Applied the **IQR Method** to `TotalPrice` to identify statistically extreme orders:

| IQR Metric | Value ($) |
|---|---|
| Q1 (25th Percentile) | 410.52 |
| Median (50th Percentile) | 823.62 |
| Q3 (75th Percentile) | 1,578.48 |
| IQR (Q3 − Q1) | 1,167.96 |
| Lower Fence (Q1 − 1.5×IQR) | -1,341.41 |
| Upper Fence (Q3 + 1.5×IQR) | 3,330.41 |
| **Outliers Detected** | **8** |

**Identified Outlier Orders:**

| OrderID | Product | Qty | Unit Price ($) | Total Price ($) | Status |
|---|---|---|---|---|---|
| ORD200789 | Tablet | 5 | 691.28 | 3,456.40 | Delivered |
| ORD201122 | Monitor | 5 | 678.19 | 3,390.95 | Returned |
| ORD200632 | Laptop | 5 | 678.16 | 3,390.80 | Delivered |
| ORD200469 | Chair | 5 | 676.98 | 3,384.90 | Cancelled |
| ORD200328 | Tablet | 5 | 674.04 | 3,370.20 | Cancelled |
| ORD200107 | Printer | 5 | 670.75 | 3,353.75 | Shipped |
| ORD200326 | Laptop | 5 | 670.48 | 3,352.40 | Returned |
| ORD201065 | Printer | 5 | 666.80 | 3,334.00 | Delivered |

**Key Observation:** All 8 outliers share a consistent profile — maximum quantity (5 units) combined with premium unit prices. These are **signal outliers, not noise** (data entry errors). They represent legitimate high-value purchases and should be investigated as potential VIP customer transactions rather than removed from the dataset.

---

## 📊 Executive Summary

| KPI | Value |
|---|---|
| Total Orders | 1,200 |
| Total Revenue | $1,264,762 |
| Cancellation Rate | 20.8% |
| Top Product (Revenue) | Chair |
| Top Acquisition Channel | Instagram |
| Outliers Detected | 8 |

### Key Findings

**F1 — Revenue is concentrated at the top:** Chair and Printer each generated approximately $195,600 in total revenue, leading all product categories.

**F2 — Instagram is the dominant acquisition channel:** Instagram drove the highest revenue ($275,285) and the most orders (259) among all five referral channels.

**F3 — Cancellation rate demands attention:** At 20.8%, the overall cancellation rate is high. The Chair category specifically carries a 25% cancellation rate — the highest of any product.

**F4 — Outliers are legitimate high-value signals:** The 8 orders exceeding the $3,330 upper fence are all valid high-quantity, high-price combinations and should not be removed from downstream analysis.

**F5 — Channel and payment distributions are near-uniform:** All five payment methods and all five referral sources fall within a narrow percentage band, suggesting balanced channel diversity.

---

## 💡 Business Recommendations

**R1 — Investigate Chair cancellations urgently.** With a 25% cancellation rate, the Chair category likely has a checkout friction, shipping delay, or product expectation issue. Customer surveys or logistics review are the recommended next steps.

**R2 — Double down on Instagram marketing.** Instagram outperforms every other channel in both revenue and order volume. Increasing ad spend and pursuing influencer partnerships on this platform presents the highest-ROI marketing opportunity.

**R3 — Explore premium product bundling.** Since unit price is a stronger revenue driver than quantity alone, a premium bundle strategy (e.g., high-price items paired with accessories) could elevate average order value across all categories.

---

## 🗃️ Workbook Structure

| Sheet | Contents |
|---|---|
| `Clean_Dataset` | 1,200-row raw dataset — verified and analysis-ready |
| `Descriptive_Statistics` | Mean, median, mode, skewness, min/max for all numeric columns |
| `Product_Analysis` | Revenue, quantity, and average metrics by product category |
| `Order_and_Channel_Analysis` | Order status rates, payment method split, referral source revenue |
| `Outlier_Analysis` | IQR calculations and flagged high-value orders |
| `Executive Summary` | KPI scorecard, key findings, and recommendations |

---

## 🛠️ Tools & Skills Demonstrated

- Microsoft Excel (Pivot Tables, Statistical Functions, Conditional Logic)
- Descriptive Statistics (Mean, Median, Mode, Skewness, Five-Number Summary)
- Outlier Detection (IQR Method)
- Business Communication (Executive Summary Architecture)
- Analytical Thinking (Signal vs. Noise Classification)

---

## 👤 Author

**Nnamdi Umelo** · Data Analyst Intern  
DecodeLabs Industrial Training Programme · Batch 2026

---

*This project is part of a structured data analytics training curriculum at DecodeLabs. The dataset is proprietary to the programme.*
