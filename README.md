# Berka Banking & Financial Analytics

I analyzed the Berka PKDD’99 dataset with PostgreSQL and pandas to understand account activity, liquidity, and loan repayment. The project validates eight related tables and includes over one million transaction records.

## What the analysis shows

- **682 loans** totaled **103.26 million in original principal**. Status C accounted for **403 loans (59.1%)** and **66.9% of original principal**.
- **Sokolov’s 50% status-B share came from one status-B loan out of two.** Show counts alongside district percentages and use district rankings to decide where to investigate further.

![Original loan principal by repayment status](assets/loan-principal-by-status.svg)

## Explore the work

| Question | Where to look |
| --- | --- |
| How is original principal distributed by repayment status? | [SQL Q7](SQL/03_berka_sql_analysis.sql#L576) and [Python Q7](Python/02_berka_python_analysis.ipynb). |
| How large are scheduled payments relative to account inflows? | [SQL Q8](SQL/03_berka_sql_analysis.sql#L632) and [Python Q8](Python/02_berka_python_analysis.ipynb) apply the same loan and date filters. |
| How do account activity and liquidity differ? | [Python Q1–Q6](Python/02_berka_python_analysis.ipynb) covers owner-level RFM, standing orders, negative balance observations, and moving balances. |
| How was the data checked? | [SQL validation](SQL/02_berka_data_validation.sql), [Python profiling](Python/01_data_preparation_and_profiling.ipynb), and the [data-quality report](Data_Quality.md). |

**Debt-service burden** is scheduled monthly payment divided by average monthly recorded inflows. It covers status C and D loans with accounts open for the full 12 calendar months preceding the latest transaction month. Months without inflows count as zero. The ratio is blank for accounts with nonpositive average inflows. Recorded inflows may include transfers and other credits.

**Status-B share** divides status-B loans by all observed loans in the group. District comparisons use the 1995 crime count and show the loan denominator alongside the percentage. Original principal is the recorded loan amount at origination.


## Run locally

Create a fresh PostgreSQL project database. From the repository root, install Python dependencies with `python -m pip install -r requirements.txt`. Put the CSV files next to the notebooks in `Python/`, then launch JupyterLab from that directory and run the notebooks in numbered order.

1. Obtain the [PKDD’99 Berka dataset](https://sorry.vse.cz/~berka/challenge/pkdd1999/). The notebooks expect headered semicolon-delimited files named `district.csv`, `account.csv`, `client.csv`, `disp.csv`, `card.csv`, `loan.csv`, `order.csv`, and `trans.csv`. Rename source files if needed.
2. Run [schema setup](SQL/01_berka_setup_and_profiling.sql). Its row-count queries can be rerun after the import.
3. Import the files in the order above with semicolon as the delimiter, a header row, and `?` as the source NULL marker for the affected district fields. Map `order.csv` to `bank_order` and match differing source headers to the target columns in the schema.
4. Run [validation](SQL/02_berka_data_validation.sql), then [business analysis](SQL/03_berka_sql_analysis.sql). Expect **4,500 accounts**, **682 loans**, and **1,056,320 transactions** for the dataset used here.

**Adeeb Muzaffar** · [GitHub](https://github.com/adduu2003) · [LeetCode](https://leetcode.com/u/adduu_2003/)

See the dataset source for licensing and attribution terms.
