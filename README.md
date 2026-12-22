# Kiva Microloans: A Business Analyst's Analysis

Analysis of **671,205 microloans** from the Kiva crowdfunding platform (1 January 2014 to 26 July 2017, 87 countries, 15 sectors), using Python and pandas.

I took the role of a business analyst: define the business questions, inspect and clean the data, compute indicators, build charts and report the findings in plain language, with a focus on **agriculture**.

## Business questions

1. Which sectors receive the most funding, and how important is agriculture?
2. How do loan sizes differ across countries and sectors?
3. Are there differences between loans to women, to men and to mixed groups?
4. How long do loans take to be funded, and how often are they fully funded?
5. Which repayment schedules and loan terms are most common?

## Key findings

- **Agriculture is the largest sector:** 26.9% of loans and 25.3% of the amount lent, ahead of food (21.5%) and retail (17.4%).
- **A typical loan is small:** the median loan is 500, while the mean is 842, because a few very large loans pull the mean up.
- **Women-only loans are 72.7% of the portfolio** and are funded faster: 95.3% fully funded against 84.4% for men-only loans, in a median of 8.6 days against 15.5. The same gap appears inside agriculture alone.
- **Most loans are funded:** 92.8% are fully funded, in a median of 9.6 days.
- **Monthly repayment is the norm** (51.1% of loans), ahead of irregular (38.3%) and bullet (10.5%) schedules.

The full write-up, with recommendations and limits, is in the one-page analysis note (`Analysis_Note.pdf`).

## Charts

![Loan amount by sector](figures/01_sector_share.png)
![Median loan by country](figures/02_median_loan_by_country.png)
![Borrower groups](figures/03_borrower_groups.png)
![Funding by year](figures/04_funding_by_year.png)
![Fully funded loans by sector](figures/05_fully_funded_by_sector.png)
![Repayment schedule](figures/06_repayment_interval.png)
![Top agriculture activities](figures/07_top_agriculture_activities.png)

## Repository contents

```
.
├── README.md
├── requirements.txt
├── Analysis_Note.pdf          One-page analysis note with recommendations
├── Part1_Cleaning.ipynb       Business questions, data inspection, cleaning
├── Part2_Indicators.ipynb     Indicators, charts, key findings, limits
├── figures/                   Charts produced by Part 2
└── data/                      Not included (see below)
```

## How to reproduce

1. Download the dataset **"Data Science for Good: Kiva Crowdfunding"** from Kaggle and extract `kiva_loans.csv`.
2. Create a folder named `data` next to the notebooks and put `kiva_loans.csv` inside it. The data file is not included in this repository because of its size.
3. Install the requirements: `pip install -r requirements.txt`
4. Start Jupyter and run the notebooks in order: `Part1_Cleaning.ipynb` (it creates `data/kiva_clean.csv`), then `Part2_Indicators.ipynb`.

## Method

- **Inspection:** structure, missing values, duplicates, summary statistics.
- **Cleaning:** date conversion, removal of duplicated or invalid loans, new variables (year, days to fund, funding rate, borrower group).
- **Analysis:** grouped summaries with pandas (`groupby`, `agg`), shares and medians, comparisons between groups and over time.
- **Reporting:** charts with matplotlib and a plain-language analysis note.

The median is used to describe a typical loan, because loan amounts are very unequal.

## Limits

- The data comes from Kiva, a crowdfunding platform, and does not represent all microfinance or rural credit.
- 2017 is incomplete (data until 26 July 2017), so its funding times and funding rates are not comparable with earlier years.
- The dataset has no repayment performance or default data.
- Differences between groups are not proof of cause. For example, the gap between women's and men's loans may partly reflect countries, partner institutions or loan types.
- Amounts are in US dollars according to the dataset documentation.

## Tools

Python, pandas, NumPy, matplotlib, Jupyter Notebook.

## Author

Jean-Noël Lubin HOUESSOU, statistics graduate (ENEAM, Benin, 2026).

Data source: Kiva loans dataset on Kaggle ("Data Science for Good: Kiva Crowdfunding").
