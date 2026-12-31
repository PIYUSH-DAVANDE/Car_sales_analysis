# SQL Analysis – Car Sales Performance (2022–2023)

This document answers 15 business questions using SQL written for MySQL 8.

Each section includes the business question, SQL query, query result and key insight.

The analysis covers sales performance, products, dealers, regions and customers.
Results were calculated from the cleaned data. Long results show the first 10 rows.

---

## 1. Sales Performance

### Q1. How did revenue and units change from 2022 to 2023?

**SQL Query:**

```sql
WITH y AS (
  SELECT YEAR(sale_date) AS sale_year, COUNT(*) AS units, SUM(price_usd) AS revenue
  FROM car_sales
  GROUP BY YEAR(sale_date)
)
SELECT *,
  ROUND(100 * (units / LAG(units) OVER (ORDER BY sale_year) - 1), 2) AS units_growth_pct,
  ROUND(100 * (revenue / LAG(revenue) OVER (ORDER BY sale_year) - 1), 2) AS revenue_growth_pct
FROM y;
```

**Query Result:**

| Sale Year | Units | Revenue | Units Growth Pct | Revenue Growth Pct |
|---|---|---|---|---|
| 2022 | 10,645 | 300,340,345 | NULL | NULL |
| 2023 | 13,261 | 371,185,120 | 24.57 | 23.59 |

**Business Insight:**

Revenue grew 23.6% ($300.3M to $371.2M) and units 24.6% (10,645 to 13,261). Growth came from selling more cars.

### Q2. Which months have the highest and lowest sales?

**SQL Query:**

```sql
SELECT MONTH(sale_date) AS month_no,
  SUM(CASE WHEN YEAR(sale_date) = 2022 THEN 1 ELSE 0 END) AS units_2022,
  SUM(CASE WHEN YEAR(sale_date) = 2023 THEN 1 ELSE 0 END) AS units_2023
FROM car_sales
GROUP BY MONTH(sale_date)
ORDER BY month_no;
```

**Query Result:**

| Month No | Units 2022 | Units 2023 |
|---|---|---|
| 1 | 315 | 475 |
| 2 | 320 | 415 |
| 3 | 705 | 830 |
| 4 | 800 | 855 |
| 5 | 750 | 1,145 |
| 6 | 690 | 1,025 |
| 7 | 700 | 1,025 |
| 8 | 810 | 895 |
| 9 | 1,475 | 1,830 |
| 10 | 835 | 995 |

**Business Insight:**

December is the busiest month in both years. September, November and December give 43% of units, so stock should be ready before them.

### Q3. What is the month-on-month revenue growth?

**SQL Query:**

```sql
WITH m AS (
  SELECT DATE_FORMAT(sale_date, '%Y-%m') AS sale_month, SUM(price_usd) AS revenue
  FROM car_sales
  GROUP BY sale_month
)
SELECT *, ROUND(100 * (revenue / LAG(revenue) OVER (ORDER BY sale_month) - 1), 2) AS growth_pct
FROM m
ORDER BY sale_month;
```

**Query Result:**

| Sale Month | Revenue | Growth Pct |
|---|---|---|
| 2022-01 | 8,931,920 | NULL |
| 2022-02 | 8,795,365 | -1.53 |
| 2022-03 | 19,502,059 | 121.73 |
| 2022-04 | 22,748,867 | 16.65 |
| 2022-05 | 20,608,086 | -9.41 |
| 2022-06 | 19,604,211 | -4.87 |
| 2022-07 | 19,935,002 | 1.69 |
| 2022-08 | 23,631,362 | 18.54 |
| 2022-09 | 42,218,216 | 78.65 |
| 2022-10 | 23,991,509 | -43.17 |


**Business Insight:**

Growth swings widely: the largest rise was March 2022 (+121.7%) and the largest fall January 2023 (−71.6%).

### Q4. Has the average selling price changed?

**SQL Query:**

```sql
SELECT DATE_FORMAT(sale_date, '%Y-%m') AS sale_month, ROUND(AVG(price_usd), 2) AS avg_price
FROM car_sales
GROUP BY sale_month
ORDER BY sale_month;
```

**Query Result:**

| Sale Month | Avg Price |
|---|---|
| 2022-01 | 28,355.30 |
| 2022-02 | 27,485.52 |
| 2022-03 | 27,662.50 |
| 2022-04 | 28,436.08 |
| 2022-05 | 27,477.45 |
| 2022-06 | 28,411.90 |
| 2022-07 | 28,478.57 |
| 2022-08 | 29,174.52 |
| 2022-09 | 28,622.52 |
| 2022-10 | 28,732.35 |

**Business Insight:**

The monthly average price stayed between about $26,750 and $29,180, so price changes did not drive growth.

## 2. Product Analysis

### Q5. Which companies bring in the most revenue?

**SQL Query:**

```sql
SELECT company, SUM(price_usd) AS revenue,
  ROUND(100 * SUM(price_usd) / SUM(SUM(price_usd)) OVER (), 2) AS share_pct
FROM car_sales
GROUP BY company
ORDER BY revenue DESC;
```

**Query Result:**

| Company | Revenue | Share Pct |
|---|---|---|
| Chevrolet | 47,655,265 | 7.10 |
| Ford | 47,231,583 | 7.03 |
| Dodge | 44,124,996 | 6.57 |
| Oldsmobile | 35,434,512 | 5.28 |
| Mercedes-Benz | 34,624,123 | 5.16 |
| Volkswagen | 34,082,881 | 5.08 |
| Mitsubishi | 34,062,466 | 5.07 |
| Toyota | 32,759,564 | 4.88 |
| Chrysler | 29,141,873 | 4.34 |
| Lexus | 27,287,703 | 4.06 |


**Business Insight:**

Chevrolet leads with $47.7M (7.1%), followed by Ford and Dodge. Revenue is spread across many companies.

### Q6. Which 10 models sell the most units?

**SQL Query:**

```sql
SELECT company, model, COUNT(*) AS units
FROM car_sales
GROUP BY company, model
ORDER BY units DESC, company
LIMIT 10;
```

**Query Result:**

| Company | Model | Units |
|---|---|---|
| Mitsubishi | Diamante | 418 |
| Chevrolet | Prizm | 411 |
| Oldsmobile | Silhouette | 411 |
| Volkswagen | Passat | 391 |
| Dodge | Ram Pickup | 383 |
| Volkswagen | Jetta | 382 |
| Acura | RL | 372 |
| Lexus | LS400 | 354 |
| Chrysler | LHS | 330 |
| Audi | A6 | 329 |

**Business Insight:**

Mitsubishi Diamante sells the most (418 units), followed by Chevrolet Prizm and Oldsmobile Silhouette (411 each).

### Q7. Which companies grew or declined the most?

**SQL Query:**

```sql
WITH x AS (
  SELECT company,
    SUM(CASE WHEN YEAR(sale_date) = 2022 THEN price_usd ELSE 0 END) AS rev_2022,
    SUM(CASE WHEN YEAR(sale_date) = 2023 THEN price_usd ELSE 0 END) AS rev_2023
  FROM car_sales
  GROUP BY company
)
SELECT *, ROUND(100 * (rev_2023 / NULLIF(rev_2022, 0) - 1), 2) AS growth_pct
FROM x
ORDER BY growth_pct DESC;
```

**Query Result:**

| Company | Rev 2022 | Rev 2023 | Growth Pct |
|---|---|---|---|
| Infiniti | 1,991,761 | 3,725,279 | 87.03 |
| Volvo | 9,140,961 | 12,784,239 | 39.86 |
| BMW | 8,393,812 | 11,427,780 | 36.15 |
| Cadillac | 11,382,136 | 15,331,669 | 34.70 |
| Chevrolet | 20,542,772 | 27,112,493 | 31.98 |
| Dodge | 19,107,555 | 25,017,441 | 30.93 |
| Mercury | 10,805,599 | 14,134,134 | 30.80 |
| Pontiac | 10,134,135 | 13,235,072 | 30.60 |
| Subaru | 4,929,753 | 6,382,440 | 29.47 |
| Porsche | 3,605,530 | 4,580,107 | 27.03 |

**Business Insight:**

No company declined. Infiniti grew the most (+87.0%) and Hyundai the least (+0.5%).

### Q8. Which body styles are most popular?

**SQL Query:**

```sql
SELECT body_style, COUNT(*) AS total_units,
  SUM(CASE WHEN YEAR(sale_date) = 2022 THEN 1 ELSE 0 END) AS units_2022,
  SUM(CASE WHEN YEAR(sale_date) = 2023 THEN 1 ELSE 0 END) AS units_2023
FROM car_sales
GROUP BY body_style
ORDER BY total_units DESC;
```

**Query Result:**

| Body Style | Total Units | Units 2022 | Units 2023 |
|---|---|---|---|
| SUV | 6,374 | 2,646 | 3,728 |
| Hatchback | 6,128 | 3,032 | 3,096 |
| Sedan | 4,488 | 2,013 | 2,475 |
| Passenger | 3,945 | 1,757 | 2,188 |
| Hardtop | 2,971 | 1,197 | 1,774 |

**Business Insight:**

Hatchback leads across both years, but SUV sales grew about 41% and led in 2023.

### Q9. Which price ranges sell the most?

**SQL Query:**

```sql
SELECT
  CASE WHEN price_usd < 15000 THEN 'Under 15K'
       WHEN price_usd < 25000 THEN '15K to under 25K'
       WHEN price_usd < 40000 THEN '25K to under 40K'
       ELSE '40K and above' END AS price_band,
  COUNT(*) AS units, SUM(price_usd) AS revenue
FROM car_sales
GROUP BY price_band
ORDER BY units DESC;
```

**Query Result:**

| Price Band | Units | Revenue |
|---|---|---|
| 15K to under 25K | 9,996 | 196,470,235 |
| 25K to under 40K | 6,369 | 191,779,703 |
| 40K and above | 4,688 | 248,221,485 |
| Under 15K | 2,853 | 35,054,042 |

**Business Insight:**

The $15K to under $25K range sells the most: 9,996 cars, or 42% of units.

## 3. Dealer and Region Analysis

### Q10. Which dealers generate the highest and lowest revenue?

**SQL Query:**

```sql
SELECT dealer_name, COUNT(*) AS units, SUM(price_usd) AS revenue
FROM car_sales
GROUP BY dealer_name
ORDER BY revenue DESC;
```

**Query Result:**

| Dealer Name | Units | Revenue |
|---|---|---|
| Rabun Used Car Sales | 1,313 | 37,456,655 |
| Progressive Shippers Cooperative Association No | 1,318 | 36,751,460 |
| U-Haul CO | 1,247 | 35,876,089 |
| Race Car Help | 1,253 | 35,288,706 |
| Saab-Belle Dodge | 1,251 | 35,265,865 |
| Scrivener Performance Engineering | 1,246 | 35,258,525 |
| Star Enterprises Inc | 1,249 | 35,113,206 |
| Tri-State Mack Inc | 1,249 | 35,091,357 |
| Suburban Ford | 1,243 | 34,943,473 |
| Ryder Truck Rental and Leasing | 1,248 | 34,837,906 |

**Business Insight:**

Rabun Used Car Sales leads with $37.5M. Buddy Storbeck’s Diesel Service is lowest at $17.1M.

### Q11. Which regions perform best, and who leads in each?

**SQL Query:**

```sql
WITH rc AS (
  SELECT dealer_region, company, SUM(price_usd) AS company_revenue
  FROM car_sales
  GROUP BY dealer_region, company
),
r AS (
  SELECT *,
    SUM(company_revenue) OVER (PARTITION BY dealer_region) AS region_revenue,
    ROW_NUMBER() OVER (PARTITION BY dealer_region ORDER BY company_revenue DESC) AS rn
  FROM rc
)
SELECT dealer_region, region_revenue, company AS top_company, company_revenue
FROM r
WHERE rn = 1
ORDER BY region_revenue DESC;
```

**Query Result:**

| Dealer Region | Region Revenue | Top Company | Company Revenue |
|---|---|---|---|
| Austin | 117,192,531 | Chevrolet | 8,385,963 |
| Janesville | 106,351,234 | Chevrolet | 8,066,749 |
| Scottsdale | 95,969,374 | Ford | 6,822,644 |
| Aurora | 88,687,382 | Ford | 6,696,651 |
| Greenville | 88,149,602 | Chevrolet | 6,324,606 |
| Pasco | 88,040,714 | Chevrolet | 6,636,063 |
| Middletown | 87,134,628 | Dodge | 6,676,308 |

**Business Insight:**

Austin leads with $117.2M. Chevrolet is the top company in four of the seven regions.

### Q12. Which dealers grew or declined the most?

**SQL Query:**

```sql
WITH x AS (
  SELECT dealer_name,
    SUM(CASE WHEN YEAR(sale_date) = 2022 THEN price_usd ELSE 0 END) AS rev_2022,
    SUM(CASE WHEN YEAR(sale_date) = 2023 THEN price_usd ELSE 0 END) AS rev_2023
  FROM car_sales
  GROUP BY dealer_name
)
SELECT *, ROUND(100 * (rev_2023 / NULLIF(rev_2022, 0) - 1), 2) AS growth_pct
FROM x
ORDER BY growth_pct DESC;
```

**Query Result:**

| Dealer Name | Rev 2022 | Rev 2023 | Growth Pct |
|---|---|---|---|
| Iceberg Rentals | 7,695,738 | 10,188,157 | 32.39 |
| Saab-Belle Dodge | 15,202,698 | 20,063,167 | 31.97 |
| Clay Johnson Auto Sales | 7,604,563 | 9,836,086 | 29.34 |
| Pitre Buick-Pontiac-Gmc of Scottsdale | 7,506,129 | 9,703,739 | 29.28 |
| Gartner Buick Hyundai Saab | 7,741,850 | 9,997,656 | 29.14 |
| Tri-State Mack Inc | 15,326,031 | 19,765,326 | 28.97 |
| Chrysler Plymouth | 7,544,628 | 9,677,576 | 28.27 |
| Pars Auto Sales | 7,741,130 | 9,907,098 | 27.98 |
| Enterprise Rent A Car | 7,767,813 | 9,927,550 | 27.80 |
| Hatfield Volkswagen | 7,731,146 | 9,788,839 | 26.62 |

**Business Insight:**

Every dealer grew, from Buddy Storbeck’s (+7.5%) up to Iceberg Rentals (+32.4%).

## 4. Customer Analysis

### Q13. How do preferences differ by gender?

**SQL Query:**

```sql
SELECT gender, body_style, COUNT(*) AS units,
  ROUND(100 * COUNT(*) / SUM(COUNT(*)) OVER (PARTITION BY gender), 2) AS pct_within_gender
FROM car_sales
GROUP BY gender, body_style
ORDER BY gender, units DESC;
```

**Query Result:**

| Gender | Body Style | Units | Pct Within Gender |
|---|---|---|---|
| Female | SUV | 1,335 | 26.14 |
| Female | Hatchback | 1,298 | 25.41 |
| Female | Sedan | 945 | 18.50 |
| Female | Passenger | 883 | 17.29 |
| Female | Hardtop | 647 | 12.67 |
| Male | SUV | 5,039 | 26.81 |
| Male | Hatchback | 4,830 | 25.69 |
| Male | Sedan | 3,543 | 18.85 |
| Male | Passenger | 3,062 | 16.29 |
| Male | Hardtop | 2,324 | 12.36 |

**Business Insight:**

Men and women choose body styles almost identically, so gender-based targeting has little support.

### Q14. What do different income groups buy?

**SQL Query:**

```sql
SELECT
  CASE WHEN annual_income < 500000 THEN '1. Under 500K'
       WHEN annual_income < 1000000 THEN '2. 500K to under 1M'
       ELSE '3. 1M and above' END AS income_group,
  body_style, COUNT(*) AS units, ROUND(AVG(price_usd), 2) AS avg_price
FROM car_sales
WHERE income_suspect = 0
GROUP BY income_group, body_style
ORDER BY income_group, units DESC;
```

**Query Result:**

| Income Group | Body Style | Units | Avg Price |
|---|---|---|---|
| 1. Under 500K | SUV | 585 | 27,326.25 |
| 1. Under 500K | Hatchback | 494 | 26,944.62 |
| 1. Under 500K | Sedan | 376 | 30,203.83 |
| 1. Under 500K | Passenger | 359 | 29,402.38 |
| 1. Under 500K | Hardtop | 291 | 30,365.84 |
| 2. 500K to under 1M | SUV | 2,375 | 26,845.10 |
| 2. 500K to under 1M | Hatchback | 2,209 | 27,019.50 |
| 2. 500K to under 1M | Sedan | 1,668 | 29,687.30 |
| 2. 500K to under 1M | Passenger | 1,422 | 28,882.68 |
| 2. 500K to under 1M | Hardtop | 1,173 | 28,617.47 

**Business Insight:**

Income makes little difference. The highest group leans slightly more to hatchbacks (27.3% vs 23.5% in the lowest).

### Q15. Do color and transmission preferences differ by region?

**SQL Query:**

```sql
SELECT dealer_region, color, transmission, COUNT(*) AS units,
  ROUND(100 * COUNT(*) / SUM(COUNT(*)) OVER (PARTITION BY dealer_region), 2) AS pct_within_region
FROM car_sales
GROUP BY dealer_region, color, transmission
ORDER BY dealer_region, units DESC;
```

**Query Result:**

| Dealer Region | Color | Transmission | Units | Pct Within Region |
|---|---|---|---|---|
| Aurora | Pale White | Auto | 781 | 24.95 |
| Aurora | Pale White | Manual | 715 | 22.84 |
| Aurora | Black | Auto | 545 | 17.41 |
| Aurora | Black | Manual | 467 | 14.92 |
| Aurora | Red | Auto | 317 | 10.13 |
| Aurora | Red | Manual | 305 | 9.74 |
| Austin | Pale White | Auto | 1,011 | 24.45 |
| Austin | Pale White | Manual | 926 | 22.39 |
| Austin | Black | Auto | 712 | 17.22 |
| Austin | Black | Manual | 652 | 15.77 |

**Business Insight:**

Regions look alike: Pale White is about 47% of sales and automatic about 52–54%.
