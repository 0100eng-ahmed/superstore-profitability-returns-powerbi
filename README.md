# Superstore Profitability & Returns (Power BI, PBIP)

US retail order lines, 2014-2017. **Status: PARTIAL.** Model refreshes without errors (user reported). A welcome page and four report pages are built; the new pages are not yet tested in Power BI Desktop. See [QA checklist](docs/qa-checklist.md), [design](docs/report-design.md), [DAX library](docs/dax-library.md).

[Download the project (ZIP)](https://github.com/0100eng-ahmed/superstore-profitability-returns-powerbi/archive/refs/heads/report-pages.zip)

## Open
1. Put `1- Raw Data - Business Data Set.xlsx` in `C:\Users\aa\Downloads\`.
2. Open `SuperstoreProfitability.pbip` in Power BI Desktop, then Refresh.

The path is machine specific (parameters `pSourceFolder`, `pSourceFileName`). The workbook is not committed.

## Model
`Orders` (one row per order line) with `Date`, `Customer`, `Product`, `Region`; `Returns` is a hidden staging table used to flag returned orders.

## Data quality
| Finding | Treatment |
|---|---|
| Ship Date stored as M0D0YYYY number | Decoded to the only date 0-7 days after the order (9,994 of 9,994 decode uniquely) |
| 32 Product IDs with more than one name | Name from the lowest Row ID |
| 1 repeated line apart from Row ID | Kept |
| 1 postal code with two locations | Kept |
| 7 rows where the Order ID year differs from Order Date year | Kept |

## Reference values (computed in pandas from the workbook, not from Power BI)
| Measure | Value |
|---|---|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Profit Margin % | 12.47% |
| Total Quantity | 37,873 |
| Order Count | 5,009 |
| Customer Count | 793 |
| Average Order Value | 458.61 |
| Loss Lines / Loss Amount | 1,871 / -156,131.29 |
| Returned Orders / Return Rate % | 296 / 5.91% |
| Returned Sales | 180,504.28 |
| Average Ship Days | 3.96 |

Currency is assumed to be USD.

## Findings (computed from the workbook)
- Furniture: 742K sales at 2.5% margin; Office Supplies and Technology are about 17%.
- Tables (-17.7K), Bookcases (-3.5K) and Supplies (-1.2K) lose money.
- Every discount level of 30% or more has negative total profit.
- Central has the lowest regional margin (7.9%); West the highest (14.9%).
