# Return on Assets and Return on Equity: A Company Comparison Across S&P 500 Sectors

Project for **Application of Python in Business (0613-201)**, BBA in Accounting, Daffodil International University.
Author: Sraboni Akter Nishi (ID 252-58-057) · Supervisor: S.K.M. Shadekul Islam, Lecturer

**Live dashboard:** https://[your-github-username].github.io/roa-roe-sp500/

## Research question
How do return on assets (ROA) and return on equity (ROE) differ across the 11 GICS sectors of the S&P 500, and how much of the gap between a company's ROE and its ROA is explained by financial leverage?

## Key findings
| | Result |
|---|---|
| Companies analysed | 498 for ROA, 468 for ROE (30 with negative equity excluded from ROE) |
| Typical company | Median ROA 5.8%, median ROE 15.0% |
| H1: ROA differs by sector | Supported (Kruskal–Wallis H = 102.4, p < 0.001) |
| H2: ROE differs by sector | Supported (Kruskal–Wallis H = 55.1, p < 0.001) |
| H3: More leverage, higher ROE | Supported (Spearman ρ = 0.25, p < 0.001) |
| H4: Size is associated with ROA | Supported (Spearman ρ = −0.38, p < 0.001) |

Banks earn only about 2.5% on their assets but report about 13.6% on equity, because they are highly leveraged. **ROE alone can fool you: read it together with ROA and leverage, and compare companies within the same sector.**

## Data (secondary)
* Each company's latest Form 10-K filed with the U.S. SEC (EDGAR XBRL), via the open dataset [datasets/s-and-p-500-companies-financials](https://github.com/datasets/s-and-p-500-companies-financials) → `data/constituents-financials.csv`
* GICS sectors from [datasets/s-and-p-500-companies](https://github.com/datasets/s-and-p-500-companies) → `data/constituents.csv`

## Files
| Path | What it is |
|---|---|
| `ROA_ROE_Analysis.ipynb` | The full analysis: cleaning, EDA, `Company` class, hypothesis tests, charts |
| `data/` | Raw input files |
| `sp500_roa_roe_clean.csv` | Cleaned dataset with all ratios |
| `sector_summary.csv`, `company_comparison.csv`, `hypothesis_results.csv` | Result tables |
| `figures/` | Charts used in the report |
| `report/Project_Report_ROA_ROE.pdf` | IEEE-format report |
| `docs/` | Interactive dashboard (served by GitHub Pages) |

## Run it yourself
```bash
pip install -r requirements.txt
jupyter notebook ROA_ROE_Analysis.ipynb
```

## Methods in one line each
* **Cleaning (pandas):** `isna()`, `duplicated()` / `drop_duplicates()`, `pd.to_numeric(errors='coerce')`, `dropna()` (not `fillna(0)`, which would invent break-even companies).
* **Ratios:** ROA = net income ÷ total assets; ROE = net income ÷ equity; DuPont: ROE = net margin × asset turnover × equity multiplier.
* **EDA:** mean, median, mode, skewness, kurtosis, IQR outlier rule, histogram vs bar chart, box plots.
* **Statistics (SciPy):** Kruskal–Wallis test, Spearman rank correlation.
* **OOP:** a `Company` class (attributes, methods, encapsulated equity) and a `Bank` subclass (inheritance).

## Limitations
One year of data, year-end balances, one-off items included in profit, U.S. large caps only. Correlation is not causation.
