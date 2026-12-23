# Amazon Prime CartSense: Cart Abandonment and Customer Segmentation

A data analyst training project using Excel and SQL. It finds where shoppers drop off, who abandons carts and how much revenue is at risk. The data is simulated and this is not an official Amazon project.

## Headline Results

| KPI | Result |
| --- | --- |
| Conversion rate | 33.7% |
| Cart abandonment rate | 50.3% |
| Revenue at risk | $22,743.88 |
| Average abandoned cart | $71.07 |
| Prime vs Non-Prime gap | 18.2 points |

## Files

| File | Contents |
| --- | --- |
| `CartSense_Analysis.xlsx` | Dashboard, KPIs, analysis tables, cleaned data and cleaning log |
| `CartSense_Summary.docx` | One-page findings and three recommendations |
| `sql/queries.sql` | Commented SQLite queries |
| `data/prime_cart_sessions_RAW.csv` | Untouched raw file, 1,000 rows |
| `data/cleaned_sessions.csv` | Cleaned file, 985 rows |
| `data/cartsense.db` | SQLite database with the `cart_sessions` table loaded |

## How to Run the SQL

1. Open `data/cartsense.db` in DB Browser for SQLite.
2. Go to the Execute SQL tab and open `sql/queries.sql`.
3. Run one query at a time and compare it with the `KPI_Summary` sheet.

## Method

- Removed 15 duplicate sessions, leaving 985.
- Fixed mixed date formats, extra spaces and inconsistent capitals.
- Kept rows with blank text values as `Unknown`.
- Flagged outliers instead of deleting them, and left them out of dollar totals.
- Checked 15 KPI values in both Excel and SQL. All match.

## Limits

- Not all revenue at risk can be won back, since some shoppers never planned to buy.
- 16 abandoned carts have blank or outlier values, so they count in rates but not in dollars.
- Some groups are small. Tablet Non-Prime has only 18 cart sessions.
