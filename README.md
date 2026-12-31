# Car Sales Performance Analysis (2022–2023)

## Project Overview
This project analyses a car sales dataset of 23,906 records to understand sales trends, product performance, dealer performance and customer buying patterns. This is a portfolio project built on a public dataset.

Data source: [Car Sales Report on Kaggle](https://www.kaggle.com/datasets/missionjee/car-sales-report)

## Tools and Technologies
- **MySQL:** data validation and business analysis
- **HTML and JavaScript:** interactive dashboard
- **AI assistant (Claude):** data cleaning, query writing and dashboard development
- **GitHub:** documentation and portfolio

## Project Workflow
1. Profiled and cleaned the raw data with AI assistance.
2. Loaded the cleaned data into MySQL and validated it.
3. Answered 15 business questions using SQL.
4. Explored the results in an interactive dashboard.
5. Summarised insights and recommendations.

## Data Cleaning
- Converted two date formats into one
- Fixed garbled engine text and the truncated name "Mercedes-B"
- Restored Saab models 9-3 and 9-5, which had been turned into dates
- Filled 1 blank customer name and removed phone numbers
- Flagged the repeated income value 13,500 as suspect

## SQL Analysis
- **Sales:** revenue, units, monthly trends, average price and price ranges
- **Products:** top companies and models, growth and body styles
- **Dealers and regions:** rankings, growth and leading companies
- **Customers:** preferences by gender, income and region

## Key Business Metrics
| Metric | Result |
|---|---|
| Total revenue | $671.5M |
| Cars sold | 23,906 |
| Average selling price | $28,090 |
| Revenue growth (2023 vs 2022) | 23.6% |
| Unit growth (2023 vs 2022) | 24.6% |

## Interactive Dashboard
1. **Sales Overview:** KPIs, monthly revenue, body styles and recent sales
2. **Product and Dealer:** top companies and models, regions and dealer ranking
3. **Customer Insights:** preferences by gender, income group and region
4. **Car Models:** clickable model cards with insights

Filters are available for year, region, company and model.

## Key Business Insights
- September, November and December account for 43% of units.
- Cars priced from $15K to under $25K make up 42% of units.
- SUV sales grew about 41% in 2023.
- All companies and dealers increased revenue.
- Buying patterns differ very little by gender, income or region.

## Recommendations
- Build up stock before September and November to December.
- Keep strong supply in the $15K to under $25K range, and add SUVs.
- Review the lowest-revenue and slowest-growing dealers.

## How AI Improved Efficiency
AI was used to:
- find data quality problems and clean the file
- draft SQL queries and summarise results
- build and debug the HTML dashboard
- 
## Conclusion
This project covers data validation, SQL business analysis, dashboarding and turning results into recommendations, with AI used to speed up the work.
