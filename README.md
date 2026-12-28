# Supermarket Sales SQL Analysis

## Project Overview
This project analyzes 1,000 supermarket invoices from the first quarter of 2019 using SQL Server. It examines sales performance by branch, product line, customer profile and payment method to support business decisions.

## Key Metrics
| Total Sales | Invoices | Average Ticket | Average Rating |
|:---:|:---:|:---:|:---:|
| 322,967 | 1,000 | 322.97 | 6.97 / 10 |

## Key Findings
| Area | Finding |
|:---|:---|
| Branches | Giza leads with 34.2% of revenue, an average ticket of 337 and the highest rating (7.07). |
| Membership | Members generate 58.7% of sales and spend 9.6% more per visit. |
| Gender | Women account for 60.3% of revenue. Men lead only in Health and beauty. |
| Timing | Saturday is the strongest day (56,121) and 7 PM the peak hour (39,700). |
| Products | Food and beverages ranks first (17.4%) and Health and beauty last (15.2%). |
| Payments | Cash 34.7%, Ewallet 34.1%, Credit card 31.2%. |

## Recommendations
1. Increase staffing and stock on Saturdays and around 7 PM.
2. Expand the membership program.
3. Review the customer experience in Cairo, the lowest rated branch (6.82).

## Technical Scope
* Data type conversion for accurate calculations
* Aggregation and filtering with `GROUP BY` and `HAVING`
* Ranking with window functions

## How to Run
1. Load `SuperMarket Analysis.csv` into SQL Server as a table named `SuperMarket`.
2. Run the queries in `SQLQueriesSuperMarket.sql`.

**Requirements:** SQL Server or a compatible database.

## Dataset
Supermarket Sales Dataset from Kaggle, provided by Fares Ashraf. Key columns include branch, customer type, gender, product line, sales, date, time, payment and rating.

## Contact
For questions or suggestions, please open an issue.

> **In short:** I used SQL to find out where a supermarket makes its money. Members, women shoppers, the Giza branch and Saturdays bring in the most sales, which points to clear actions on staffing, stock and loyalty.

**Skills shown:** SQL Server, data aggregation, window functions, business insights.
