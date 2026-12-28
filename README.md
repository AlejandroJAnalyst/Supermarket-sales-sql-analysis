# Supermarket Sales SQL Analysis

> **In short:** I used SQL to find out where a supermarket makes its money. Members, women shoppers, the Giza branch and Saturdays bring in the most sales, which points to clear actions on staffing, stock and loyalty.

**Skills shown:** SQL Server, data aggregation, window functions, business insights.

## Project Context
A supermarket with three branches (Alex, Cairo and Giza) records every invoice, and managers need to know where the money comes from to plan staff, stock and loyalty actions. This project analyzes 1,000 invoices from the first quarter of 2019 with SQL Server.

**Business questions:**
1. Which branch and product lines sell the most?
2. Which customers are most valuable?
3. When do customers buy and how do they pay?

## Key Metrics
| Total Sales | Invoices | Average Ticket | Average Rating |
|:---:|:---:|:---:|:---:|
| 322,967 | 1,000 | 322.97 | 6.97 / 10 |

## Findings and Actions

| What we found | What to do |
|:---|:---|
| **Giza is the top branch** with 34.2% of revenue, an average ticket of 337 and the best rating (7.07). | Document what Giza does well and test it in the other branches. |
| **Members are worth more.** They generate 58.7% of sales and spend 9.6% more per visit. | Invite normal customers to join at checkout. |
| **Women drive 60.3% of revenue.** Men lead only in Health and beauty. | Plan promotions by audience and test Health and beauty offers for men. |
| **Saturday and 7 PM are the peaks** (56,121 and 39,700 in sales). | Reinforce staff and stock at those times. |
| **Product lines are balanced,** from Food and beverages (17.4%) to Health and beauty (15.2%). | Bundle Health and beauty with the strongest lines. |
| **Cairo has the lowest rating** (6.82). | Collect customer feedback there and fix the main pain points. |
| **Payments are evenly split:** Cash 34.7%, Ewallet 34.1%, Credit card 31.2%. | Keep all three options fast at checkout. |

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
