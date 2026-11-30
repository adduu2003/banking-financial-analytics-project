# Berka Banking Analytics

**Where should a banking analyst look first for repayment pressure, and how much confidence should they place in district comparisons?**

I built a PostgreSQL analysis of the PKDD’99 Berka banking dataset and used pandas to examine account activity, liquidity, and repayment. The project covers **8 source tables, 4,500 accounts, 1,056,320 transactions, and 682 loans**.

[Loan portfolio SQL](SQL/03_berka_sql_analysis.sql#L576) · [Python analysis](Python/02_berka_python_analysis.ipynb) · [Data-quality report](Data_Quality.md) · [Run locally](#run-locally)

## What I found

| Finding | Why it matters |
| --- | --- |
| **682 loans totaled 103.26 million in original principal.** Status C accounted for 403 loans and 66.9% of original principal. | Review loan counts and principal together. They show different aspects of portfolio concentration. |
| **Sokolov’s 50% status-B share came from 1 loan out of 2.** | Show the numerator and denominator beside every district percentage before using a ranking to prioritize review. |

![Original loan principal in millions by repayment status, with status C the largest category](assets/loan-principal-by-status.svg)

*Figure from the saved loan-portfolio analysis. Principal is the dataset’s original loan amount.*

## What I built

| Component | Work and evidence |
| --- | --- |
| PostgreSQL database | Defined primary and foreign keys across eight tables, indexed common joins, and used `disp` to connect clients to accounts by role. [Schema](SQL/01_berka_setup_and_profiling.sql) |
| Data profiling | Checked keys, date parsing, category codes, and numeric fields. Documented why the district source marker `?` represents missing data. [SQL checks](SQL/02_berka_data_validation.sql) · [Profiling notebook](Python/01_data_preparation_and_profiling.ipynb) |
| SQL analysis | Wrote 10 business queries covering account ownership, transactions, rolling balances, standing orders, loan status, repayment burden, and regional patterns. [SQL analysis](SQL/03_berka_sql_analysis.sql) |
| Python analysis | Built 12 analyses across customer value and cards, liquidity, loan repayment, and district comparisons. [Analysis notebook](Python/02_berka_python_analysis.ipynb) |

## How I defined the metrics

- **Customer activity** is attributed to account owners. RFM combines recency, transaction frequency, and observed inflow, with card tiers used for comparison.
- **Liquidity pressure** uses observed transactions with a negative recorded balance. The analysis also tracks a 30-day moving balance.
- **Debt-service burden** divides the scheduled monthly payment by average monthly recorded inflow. SQL and Python use status C and D loans, accounts open for the full analysis window, and the 12 complete months preceding the latest transaction month. Months with zero observed inflows count as zero. The ratio is blank when average inflow is nonpositive. Inflows can include transfers and other credits.
- **District status-B share** is status-B loans divided by all observed loans in the district. The regional analysis uses the 1995 crime count and reports the loan denominator with the percentage.

The loan portfolio and district example above come from saved outputs. The revised owner-level RFM and debt-service burden calculations still need a full run on the original data.

## Run locally

Create a fresh PostgreSQL project database. From the repository root, install Python dependencies with `python -m pip install -r requirements.txt`. Put the CSV files next to the notebooks in `Python/`, then launch JupyterLab from that directory and run the notebooks in numbered order.

1. Obtain the [PKDD’99 Berka dataset](https://sorry.vse.cz/~berka/challenge/pkdd1999/). The notebooks expect headered semicolon-delimited files named `district.csv`, `account.csv`, `client.csv`, `disp.csv`, `card.csv`, `loan.csv`, `order.csv`, and `trans.csv`. Rename source files if needed.
2. Run [schema setup](SQL/01_berka_setup_and_profiling.sql). Its row-count queries can be rerun after the import.
3. Import the files in the order above with semicolon as the delimiter, a header row, and `?` as the source NULL marker for the affected district fields. Map `order.csv` to `bank_order` and match differing source headers to the target columns in the schema.
4. Run [validation](SQL/02_berka_data_validation.sql), then [business analysis](SQL/03_berka_sql_analysis.sql). Expect **4,500 accounts**, **682 loans**, and **1,056,320 transactions** for the dataset used here.

**Adeeb Muzaffar** · [GitHub](https://github.com/adduu2003) · [LeetCode](https://leetcode.com/u/adduu_2003/)
