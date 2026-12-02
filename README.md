# HomeStyle Retail: Big Data Analysis and Visualisation

A case study in cleaning, analysing and visualising 541,909 retail transactions to advise a retailer on its move into eCommerce. Built with Python (Google Colab) and Power BI.

![Dashboard overview](Dashboard/Overview.png)

## Scenario

HomeStyle Retail Ltd (HRL) is a fictional UK high street retailer planning to launch an online store. I played the analyst at Insight Analytics Solutions, a fictional consultancy, and was asked three questions. Which products should launch online? When does demand peak? Which markets should come first? The company names are fictional, but the data comes from a real UK online retailer.

## Data

The analysis uses the Online Retail dataset, which holds every transaction of a UK based online retailer from 1 December 2010 to 9 December 2011 (13 months, so December appears twice). The data file is not included in this repository. Download it from the UCI Machine Learning Repository: https://doi.org/10.24432/C5BW33

## What I did

**Cleaning (Python).** The raw file has 541,909 lines. I removed 5,268 duplicate rows, 9,251 cancellation lines, 2,319 administrative lines such as postage and bank charges, and 2,497 lines with a zero or negative quantity or price. That left 522,574 lines (96.4 percent). Lines without a customer ID were kept for product analysis and excluded from customer analysis. Invoice lines above 1,000 units were set aside when ranking products and forecasting, because they behave like wholesale orders.

**Dashboard (Power BI).** Five pages: an overview, best and weakest selling products, peak sales periods, relationships and trends, and advanced objectives (customer segmentation, a churn indicator and product forecasts).

**Statistical techniques.** Descriptive statistics, regression on price and quantity, k-means clustering on recency, frequency and monetary value, and principal component analysis. The notebook also rebuilds every dashboard chart in Python.

## Key findings

Revenue was about £10.27 million across 19,778 orders. November was the peak month, with UK revenue of about £1.28 million, and the UK made up about 85 percent of revenue. Thursday was the busiest order day and no Saturday trading is recorded. The median transaction line was 4 units against a mean of 10.6, so rare bulk orders distort averages. Price and quantity are linked in a curve, not a straight line: items up to £2 made up 71 percent of units but only 37 percent of revenue. Of 4,334 identified customers, 1,449 had not bought for more than 90 days.

## Limitations

The data covers one autumn, so the November peak is likely but not proven to repeat, and the forecasts have wide ranges. My cleaning removed cancellation lines without removing the original sales they reversed. Two very large orders (74,215 and 80,995 units) were cancelled within minutes, so total revenue is overstated by about £245,700 (2.4 percent). Product rankings and forecasts are not affected, because those lines were set aside as bulk orders. Two non product lines, an Amazon fee and a bad debt adjustment, also remain in the cleaned data.

## Repository contents

The notebook folder holds the Google Colab notebook with the cleaning, the dashboard charts rebuilt in Python and the statistical techniques. The dashboard folder holds screenshots of the five Power BI pages. The slides folder holds the presentation as a PDF.

## How to run

Open the notebook in Google Colab and run the cells from top to bottom. When asked, upload the data as a CSV file named data.csv with the same columns as the UCI file (convert the UCI Excel file to CSV first). The notebook prints the row count after every cleaning step and saves all figures to a folder.

## Tools

Python (pandas, NumPy, SciPy, scikit-learn, statsmodels, matplotlib, seaborn), Google Colab and Microsoft Power BI.

## Credit

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33. Licensed under CC BY 4.0.

Author: Raheem
