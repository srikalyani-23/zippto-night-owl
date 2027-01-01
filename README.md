# 🌙 Zippto Night Owl — Midnight Economics Analysis

An end-to-end data analytics project evaluating the financial viability of Zippto's midnight–4 AM delivery service and measuring the impact of a free-delivery experiment on customer ordering behaviour.

## 📌 Project Overview

Zippto launched a midnight delivery service across four cities: Bengaluru, Mumbai, Gurugram, and Hyderabad.

This project analyses eight weeks of order data to understand whether the initiative creates sustainable customer habits or increases operational losses. It also evaluates a randomized free-delivery experiment to measure its impact on customer ordering frequency, conversion, and profitability.

The analysis focuses on:

- Night-time order performance and customer behaviour.
- Revenue, rider costs, and contribution margins.
- City-wise and hour-band performance.
- Customer repeat behaviour and refund rates.
- Impact of free delivery on conversion, order frequency, and profitability.
- Business recommendations based on financial and experimental evidence.

## 🎯 Business Objectives

1. Evaluate the unit economics of midnight delivery.
2. Identify cities with weaker contribution margins.
3. Measure the impact of free delivery on customer conversion and order frequency.
4. Understand whether increased order frequency translates into better profitability.
5. Build an interactive Looker Studio dashboard for business monitoring.
6. Recommend whether Zippto should expand, modify, or restrict its night-delivery strategy.

## 🗂️ Dataset Overview

The analysis uses the following datasets:

| Dataset | Description |
|---|---|
| `orders.csv` | Customer orders, timestamps, GMV, discounts, status and refunds |
| `customers.csv` | Customer-level information |
| `experiment_assignment.csv` | Randomized control and free-delivery group assignments |
| `stores.csv` | Store information and city mapping |
| `riders.csv` | Rider information |
| `cost_rider_by_hour.csv` | Rider cost by hour |
| `cost_sheet.json` | Gross margin, packaging and night-store fixed-cost assumptions |

**Analysis period:** 28 September – 22 November 2026  
**Cities:** Bengaluru, Mumbai, Gurugram and Hyderabad  
**Night window:** 00:00–03:59 IST

## 🧹 Data Cleaning & Preparation

The raw orders dataset contained 340,249 rows.

Key cleaning activities included:

- Identified and removed 3,702 repeated order rows after checking duplicate order IDs.
- Prioritized app records over legacy POS records where duplicate records existed.
- Identified 1,133 exact duplicate rows.
- Excluded 900 test orders.
- Standardized city names and mapped city aliases.
- Converted explicitly UTC-stamped timestamps to IST.
- Treated naive app timestamps as IST.
- Matched 10,005 refund records to their original delivered orders.
- Validated missing delivery-duration values across order statuses.

**Final cleaned dataset:**

- 335,647 non-test records.
- 316,981 delivered orders.
- 8,661 cancelled orders.
- 10,005 refund records.

## 📊 Key Business Findings

### 1. Night Delivery Unit Economics

| Metric | Night | Day |
|---|---:|---:|
| Orders | 29,343 | 144,383 |
| Average GMV / Order | ₹475.08 | ₹575.30 |
| Average Net Revenue / Order | ₹113.71 | ₹138.99 |
| Average Rider Cost / Order | ₹58.00 | ₹34.81 |
| Contribution / Order | -₹21.52 | ₹97.17 |

Night delivery generated approximately **₹14.29 lakh in variable contribution**. However, after accounting for ₹20.61 lakh in fixed night-store costs, estimated all-in contribution was approximately **-₹6.32 lakh**.

### 2. City-wise Night Contribution

| City | Night Orders | All-in Contribution / Order |
|---|---:|---:|
| Bengaluru | 10,070 | -₹1.77 |
| Gurugram | 5,239 | -₹50.65 |
| Hyderabad | 5,061 | -₹52.14 |
| Mumbai | 8,973 | -₹9.41 |

**Key insight:** Hyderabad and Gurugram have the weakest night-time contribution, while Bengaluru is closest to break-even.

### 3. Customer Behaviour

- Night orders represented 16.89% of orders since launch.
- Night repeat rate was 85.72%.
- Night AOV was lower than daytime AOV.
- Night on-time delivery was 80.31%, compared with 66.58% during the day.
- Night refund rate was 2.72%, compared with 1.81% during the day.

## 🧪 Free Delivery Experiment

The experiment included 42,000 assigned customers.

| Metric | Control | Free Delivery |
|---|---:|---:|
| Assigned Customers | 20,902 | 21,098 |
| Conversion Rate | 89.8239% | 89.8332% |
| Orders / Assigned Customer | 4.1880 | 4.3191 |
| AOV | ₹558.15 | ₹558.59 |
| Variable Contribution / Order | ₹91.33 | ₹86.74 |
| Variable Contribution / Customer | ₹371.84 | ₹364.37 |

### Experiment Findings

- Night orders per assigned customer increased from 0.6501 to 0.7467, representing a 14.8% lift.
- Overall conversion improvement was not statistically significant (p = 0.9751).
- Overall order frequency increased significantly (Welch's t-test p = 0.000133).
- Variable contribution per customer decreased by ₹7.47 (p = 0.0204).
- Weekly frequency lift weakened and became slightly negative by Week 8.

**Conclusion:** Free delivery increased ordering activity but did not improve overall conversion and reduced variable contribution per customer.

## 📈 Looker Studio Dashboard

An interactive **single-page Looker Studio dashboard** was developed to monitor Zippto's night-delivery performance and experiment results.

### Dashboard Title

**ZIPPTO NIGHT OWL | MIDNIGHT ECONOMICS**

### Connected Data Sources

- `Zippto_Night_Owl_Data` — Main order-level dataset.
- `Experiment_Assignment` — Free-delivery experiment assignment data.
- `Cost_Rider_By_Hour` — Hour-wise rider cost data.
- `Stores_Data` — Store-level information.

### Dashboard Features

**1. KPI Overview**

- Total Launch Orders: 173,726
- Night Orders: 29,343
- Night AOV: ₹475.08
- Night Order Share: 16.90%

**2. Day vs Night Order Comparison**

Compares order volumes across daytime and nighttime periods.

**3. Weekly Night Order Trend**

Tracks night-order volume throughout the eight-week launch period.

**4. City-wise Night Order Analysis**

Compares night-order volumes across Bengaluru, Mumbai, Gurugram, and Hyderabad.

**5. Free Delivery Experiment Analysis**

Compares experiment assignment counts:

- Control: 20,902 customers.
- Free Delivery: 21,098 customers.

Also visualizes Night Orders per Assigned Customer:

- Control: 0.6501
- Free Delivery: 0.7467

**6. Interactive Filters**

- Date Range
- Hour Band
- City

The dashboard consolidates launch KPIs, order trends, city-level demand and experiment outcomes into one interactive executive view.

**Dashboard:** [Open Zippto Night Owl — Looker Studio](https://datastudio.google.com/u/0/reporting/dcc39617-3971-4a1d-857a-58e86e8aff3c/page/nw5FG)

*Note: The Looker Studio dashboard displays a calculated night-order share of 16.90%, while the Python analysis reports 16.89%. The small difference is retained transparently.*

## 🛠️ Tools & Technologies

- **Python:** Data cleaning, transformation and analysis
- **Pandas & NumPy:** Data manipulation and numerical calculations
- **SciPy / Statistical Testing:** Experiment evaluation and significance testing
- **Looker Studio:** Interactive dashboard development
- **Google Colab:** Notebook-based analysis
- **SQL:** Data querying and analysis
- **Git & GitHub:** Version control and project documentation

## 💡 Business Recommendations

Based on the analysis:

1. Avoid expanding blanket free delivery because it reduces contribution per customer.
2. Prioritize Hyderabad and Gurugram for cost optimization and order-density improvements.
3. Focus on increasing night orders per store to improve fixed-cost absorption.
4. Test targeted promotions instead of offering free delivery to all customers.
5. Monitor repeat behaviour, refund rates and contribution margins before expanding operations.
6. Review city-level economics before making decisions about night-service expansion.

## 📁 Project Structure

```text
Zippto-Night-Owl/
│
├── data/
│   ├── orders.csv
│   ├── customers.csv
│   ├── experiment_assignment.csv
│   ├── stores.csv
│   ├── riders.csv
│   ├── cost_rider_by_hour.csv
│   └── cost_sheet.json
│
├── notebooks/
│   └── Zippto_Night_Owl.ipynb
│
├── dashboard/
│   └── Looker_Studio_Dashboard_Link.txt
│
├── report/
│   └── Zippto_Night_Owl_Final_Report.pdf
│
└── README.md
```

## 🏁 Final Conclusion

Zippto's midnight delivery service demonstrates meaningful customer engagement and repeat behaviour, but its current unit economics remain negative after fixed night-store costs.

The free-delivery experiment increased night ordering frequency, but the benefit weakened over time and came with lower variable contribution per customer.

**The recommended approach is to optimize night operations, improve order density, and test targeted incentives before considering wider expansion.**

---

*Project: Zippto Night Owl — Midnight Economics Analysis*  
*Focus: Data Analytics | Business Intelligence | Experiment Analysis | Unit Economics*
