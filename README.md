# Superstore Profitability & Returns

Power BI report on 9,994 US retail order lines (2014–2017): where the money is made, where it is lost, what gets returned and how fast it ships.

![Overview page](docs/images/overview.png)

## Key findings

| Sales | Profit | Margin | Orders | Return rate |
|---|---|---|---|---|
| $2,297,201 | $286,397 | 12.5% | 5,009 | 5.9% |

- **Furniture** sells $742K but keeps only 2.5% margin, against about 17% for the other categories.
- **Tables, Bookcases and Supplies** lose money; Tables alone is -$17.7K.
- **Discounts of 30% or more** have negative total profit at every level.
- **West** has both the highest margin (14.9%) and by far the highest return rate (11.7%).

## Report pages

### Profitability
![Profitability page](docs/images/profitability.png)

### Returns & Shipping
![Returns and Shipping page](docs/images/returns-shipping.png)

### Customers & Products
![Customers and Products page](docs/images/customers-products.png)

A welcome page links to the four pages, and each page has a side navigator and synced Year, Region, Segment and Category slicers.

## Built with
- **Power BI Project (PBIP)**: TMDL semantic model and PBIR report, readable in git
- **Power Query** with a single parameterised source
- **DAX** measures ([library](docs/dax-library.md))
- **HTML Content** visual (Daniel Marsh-Patrick) for the KPI cards

## Model
`Orders` (one row per order line) related to `Date`, `Customer`, `Product` and `Region`. `Returns` is a hidden staging table that flags returned orders.

## Data preparation

| Finding | Treatment |
|---|---|
| Ship Date stored as an `M0D0YYYY` number | Decoded to the only valid date 0–7 days after the order |
| 32 Product IDs with more than one name | Name taken from the lowest Row ID |
| 1 line repeated apart from Row ID | Kept |
| 1 postal code with two locations | Kept |
| 7 orders whose ID year differs from the order year | Kept |

Currency is assumed to be USD.

## Open the report
The source workbook is not included in this repository.

1. [Download the repository](https://github.com/0100eng-ahmed/superstore-profitability-returns-powerbi/archive/refs/heads/main.zip) and extract it.
2. Put `1- Raw Data - Business Data Set.xlsx` in `C:\Users\aa\Downloads\`, or change the `pSourceFolder` and `pSourceFileName` parameters.
3. Open `powerbi/SuperstoreProfitability.pbip` in Power BI Desktop and select **Refresh**.

In Desktop, buttons need **Ctrl + Click**.

## Repository layout
```
powerbi/   PBIP project (report and semantic model)
docs/      DAX library, design notes, QA checklist, screenshots
```

## Status
All pages render in Power BI Desktop. Cross-filtering, synced slicers, mobile layout and Power BI Service have not been verified yet; see the [QA checklist](docs/qa-checklist.md).

## Author
Ahmed Ashraf Mohamed · [LinkedIn](https://www.linkedin.com/in/ahmed-ashraf-mohamed-410236369)
