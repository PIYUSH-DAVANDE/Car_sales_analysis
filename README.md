# Car Sales Performance Analysis (2022–2023)

Analysis of 23,906 car sales using SQL, with dashboards to explore the results.
The data does not appear to be from the Indian market.

Data source: [Car Sales Report on Kaggle](https://www.kaggle.com/datasets/missionjee/car-sales-report)

## Cleaning
- Converted two date formats into one
- Fixed garbled text in the engine column and the truncated name "Mercedes-B"
- Restored Saab models 9-3 and 9-5, which had been turned into dates
- Filled 1 blank customer name and removed phone numbers
- Flagged the repeated income value 13,500 as suspect

## Key findings
- Revenue rose 23.6% ($300.3M to $371.2M) and units rose 24.6%
- September, November and December account for 43% of units
- Cars priced from $15K to under $25K make up 42% of units
- SUV sales grew 41% in 2023
- Buying patterns differ very little by gender, income or region

## Recommendations
- Build up stock before September and November to December
- Keep strong supply in the $15K to under $25K range, and add SUVs
- Review the lowest-revenue and slowest-growing dealers

## Files
- `analysis.sql`: 15 business questions and queries
- `index.html`: interactive dashboard (built with AI assistance)
