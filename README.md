# tech-layoffs-excel-analysis
# Tech Layoffs Analysis (Jan 2022 – Jan 2023)

An Excel project: cleaning a messy real-world dataset, building an interactive dashboard, and writing up the findings.

## Dataset
489 records of tech layoffs from Kaggle: [paste dataset name and link].

## Questions answered
1. Which industries had the most layoff events?
2. Which industries lost the most employees?
3. How did layoffs change over time?
4. Which companies cut the most?
5. Which industries cut the largest share of their staff?

## Key findings
- Software, Cloud & Data had the most events (84) and the most layoffs (41,114, about 30% of the total).
- Five companies (Amazon, Alphabet, Meta, Microsoft, Salesforce) accounted for about 43.5% of reported layoffs.
- Private companies were about 76% of events but only about 24% of layoffs; public companies were the reverse.
- Real Estate, Travel & Hospitality cut the largest average share of staff (37.25%).

## Data cleaning
- Replaced "Unclear" values with blanks (not zero)
- Standardised 267 inconsistent industry labels into 14 groups using a lookup table
- Checked for duplicates, invalid dates and extra spaces
- Every step is recorded in the LOG sheet of the workbook

## Skills used
Excel: data cleaning, text functions, lookups, pivot tables, PivotCharts, slicers, dashboard design

## Limitations
Only 307 of 489 records have a layoff figure, and the data has no company size. See the report for details.

## Files
- `Tech_Layoffs_Analysis.xlsx` – cleaned data, mapping table, log, pivots and dashboard
- `Tech_Layoffs_Analysis_Report.pdf` – full written analysis

## Author
Daniel Iyere | [LinkedIn] www.linkedin.com/in/daniel-iyere-7b9152420
