# DAX library

Static review only; not executed outside Power BI.

## Total Sales
Folder: 01 Base. Sum of line sales, after discount as supplied. Currency assumed USD.

```dax
SUM(Orders[Sales])
```

## Total Profit
Folder: 01 Base. Sum of line profit; can be negative.

```dax
SUM(Orders[Profit])
```

## Total Quantity
Folder: 01 Base. Units ordered.

```dax
SUM(Orders[Quantity])
```

## Order Count
Folder: 01 Base. Distinct orders.

```dax
DISTINCTCOUNT(Orders[Order ID])
```

## Customer Count
Folder: 01 Base. Distinct customers who ordered.

```dax
DISTINCTCOUNT(Orders[Customer ID])
```

## Profit Margin %
Folder: 02 Profitability. Weighted margin: total profit over total sales.

```dax
DIVIDE([Total Profit], [Total Sales])
```

## Average Order Value
Folder: 02 Profitability. Sales per distinct order.

```dax
DIVIDE([Total Sales], [Order Count])
```

## Loss Lines
Folder: 02 Profitability. Order lines with negative profit.

```dax
COALESCE(CALCULATE(COUNTROWS(Orders), KEEPFILTERS(Orders[Profit] < 0)), 0)
```

## Loss Amount
Folder: 02 Profitability. Total profit of loss-making lines (negative).

```dax
CALCULATE([Total Profit], KEEPFILTERS(Orders[Profit] < 0))
```

## Average Line Discount %
Folder: 02 Profitability. Simple average of line discount rates; not sales weighted.

```dax
AVERAGE(Orders[Discount])
```

## Returned Orders
Folder: 03 Returns. Distinct returned orders.

```dax
COALESCE(CALCULATE([Order Count], KEEPFILTERS(Orders[Return Status] = "Returned")), 0)
```

## Return Rate %
Folder: 03 Returns. Returned orders over all orders.

```dax
DIVIDE([Returned Orders], [Order Count])
```

## Returned Sales
Folder: 03 Returns. Sales on returned orders. The source flags whole orders only.

```dax
CALCULATE([Total Sales], KEEPFILTERS(Orders[Return Status] = "Returned"))
```

## Average Ship Days
Folder: 04 Shipping. Average days from order to ship, per order line.

```dax
AVERAGE(Orders[Ship Days])
```

## Sales PY
Folder: 05 Time. Sales in the same period one year earlier.

```dax
CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
```

## Sales YoY %
Folder: 05 Time. Year over year sales change.

```dax
IF(NOT ISBLANK([Sales PY]), DIVIDE([Total Sales] - [Sales PY], [Sales PY]))
```

## Worst Sub-Category
Folder: 99 HTML. Lowest-profit sub-category in the current filter context, HTML escaped.

```dax
VAR t = TOPN(1, VALUES('Product'[Sub-Category]), [Total Profit], ASC, 'Product'[Sub-Category], ASC) RETURN SUBSTITUTE(SUBSTITUTE(MAXX(t, 'Product'[Sub-Category]), "&", "&amp;"), "<", "&lt;")
```

## HTML KPI Overview
Folder: 99 HTML. KPI strip, Overview page.

```dax
"<div style='display:flex;gap:10px;font-family:Segoe UI,sans-serif'>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Sales</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Total Sales]), "–", FORMAT([Total Sales], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #00795C;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Profit</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Total Profit]), "–", FORMAT([Total Profit], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #00795C;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Profit margin</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Profit Margin %]), "–", FORMAT([Profit Margin %], "0.0%")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Orders</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Order Count]), "–", FORMAT([Order Count], "#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Avg order value</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Average Order Value]), "–", FORMAT([Average Order Value], "$#,0")) & "</div></div>" & "</div>"
```

## HTML KPI Profitability
Folder: 99 HTML. KPI strip, Profitability page.

```dax
"<div style='display:flex;gap:10px;font-family:Segoe UI,sans-serif'>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #00795C;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Profit</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Total Profit]), "–", FORMAT([Total Profit], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #B3261E;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Loss amount</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Loss Amount]), "–", FORMAT([Loss Amount], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #B3261E;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Loss lines</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Loss Lines]), "–", FORMAT([Loss Lines], "#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Avg line discount</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Average Line Discount %]), "–", FORMAT([Average Line Discount %], "0.0%")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #B3261E;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Lowest profit sub-category</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & [Worst Sub-Category] & "</div></div>" & "</div>"
```

## HTML KPI Returns
Folder: 99 HTML. KPI strip, Returns and Shipping page.

```dax
"<div style='display:flex;gap:10px;font-family:Segoe UI,sans-serif'>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #B3261E;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Returned orders</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Returned Orders]), "–", FORMAT([Returned Orders], "#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #B3261E;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Return rate</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Return Rate %]), "–", FORMAT([Return Rate %], "0.0%")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #B3261E;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Returned sales</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Returned Sales]), "–", FORMAT([Returned Sales], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Avg ship days</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Average Ship Days]), "–", FORMAT([Average Ship Days], "0.0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Customers</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Customer Count]), "–", FORMAT([Customer Count], "#,0")) & "</div></div>" & "</div>"
```

## Sales per Customer
Folder: 06 Customers. Sales over distinct customers.

```dax
DIVIDE([Total Sales], [Customer Count])
```

## Orders per Customer
Folder: 06 Customers. Distinct orders over distinct customers.

```dax
DIVIDE([Order Count], [Customer Count])
```

## HTML KPI Customers
Folder: 99 HTML. KPI strip, Customers page.

```dax
"<div style='display:flex;gap:10px;font-family:Segoe UI,sans-serif'>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Customers</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Customer Count]), "–", FORMAT([Customer Count], "#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Sales per customer</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Sales per Customer]), "–", FORMAT([Sales per Customer], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #0072B2;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Orders per customer</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Orders per Customer]), "–", FORMAT([Orders per Customer], "0.00")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #00795C;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Profit</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Total Profit]), "–", FORMAT([Total Profit], "$#,0")) & "</div></div>" & "<div style='flex:1;background:#fff;border:1px solid #E2E8F0;border-left:4px solid #00795C;border-radius:12px;padding:10px 14px;min-width:0'><div style='font-size:11px;color:#64748B;text-transform:uppercase;letter-spacing:.5px'>Profit margin</div><div style='font-size:26px;font-weight:700;color:#0F172A;white-space:nowrap'>" & IF(ISBLANK([Profit Margin %]), "–", FORMAT([Profit Margin %], "0.0%")) & "</div></div>" & "</div>"
```

## Profit Colour
Folder: 99 HTML. Bar colour: red for a loss, green otherwise.

```dax
IF([Total Profit] < 0, "#B3261E", "#00795C")
```

