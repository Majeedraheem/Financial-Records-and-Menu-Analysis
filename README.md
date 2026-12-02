# Monthly Financial Records and Menu Profitability | Python

I built two Python exercises to summarize monthly financial records and turn item-level sales into a menu profitability report.

| Analysis | Verified finding | What it supports |
| --- | --- | --- |
| PyBank | 86 months totaled **$38,382,578**, with an average month-to-month change of **−$2,315.12**. The largest increase was in February 2012 (+$1,926,159) and the largest decrease was in September 2013 (−$2,196,167). | Investigate the months driving large changes before interpreting the trend. |
| PyRamen | 74,124 sales lines represented **100,106 units**, **$1,264,592 in sales**, and **$673,786 in item margin** based on menu costs. Burnt garlic tonkotsu ramen led item margin at **$72,560**. | Compare unit volume and item margin when reviewing the menu. |

## Results chart

![Monthly change extremes](charts/verified-summary.svg)

These two months had the largest movements in the 86-month series.

## How I verified it

I recalculated monthly changes from consecutive rows in the budget CSV. The negative average change describes movement between months. The total over the period was positive. For the menu analysis, I matched each sale to a unique menu item, checked that all sales rows matched, and multiplied quantity by menu price and unit cost. Item margin excludes expenses outside the menu cost fields.

[PyBank notebook](PyBank/Resources/main.ipynb) · [PyRamen notebook](PyRamen/main.ipynb) · [Original PyRamen script](PyRamen/PyRamen.py)
