# AdventureWorks Sales Dashboard | Power BI

A redesign of the final project from Maven Analytics' Power BI course, approached as a financial analysis: fair comparisons, consistent definitions and a clear message on each page.

**Tools:** Power BI (Power Query, data modeling, DAX)

**Data:** AdventureWorks, a fictional bike retailer. January 2020 to June 2022.

### [View the interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiZmEzNDkwZDgtYzI4Zi00ODM2LTkyOWMtZWNmN2U2NmU4MjVlIiwidCI6ImM2NWEzZWE2LTBmN2MtNDAwYi04OTM0LTVhNmRjMTcwNTY0NSIsImMiOjR9)

No sign-in needed. Best viewed on a computer.

![Executive dashboard](images/exec-dashboard.png)

## What the data says

Comparing January–June 2022 with January–June 2021:

- **Revenue grew 211%,** from about $3.0M to $9.2M.
- **Bikes explain about 9 of every 10 new dollars.**
- **Gross margin stayed at about 42%,** so growth did not come at the expense of profitability.
- **Orders grew faster than revenue,** which means the average order got smaller.

The data ends in June 2022. Comparing 2022 with all of 2021 would show a 1.5% decline, so I compare the same months in both years.

## What I changed from the course version

- **Comparisons:** each year against the same months of the prior year.
- **Revenue bridge:** a waterfall chart that shows which category drove the change.
- **Gross profit:** renamed the "Total Profit" measure, which was gross profit, and added gross margin.
- **Returns:** measured in units everywhere. The original mixed units with number of returns.
- **Price simulator:** corrected the adjusted revenue calculation.
- **Top customers:** ranked by revenue instead of number of orders.
- **Design:** a consistent dark and teal palette, with clearer titles on each chart.

## Definitions

| Metric | Definition |
|---|---|
| Revenue | Quantity × product price (USD) |
| Gross Profit | Revenue − product cost |
| Gross Margin % | Gross Profit ÷ Revenue |
| Orders | Distinct order numbers |
| Return Rate | Units returned ÷ units sold |
| Target | Prior month + 10% (course convention, not a budget) |

## Limitations

- The company and its data are fictional.
- In the Monthly Returns card, a positive percentage means fewer returns than the prior month (an improvement).
- The gauges in Product Detail use the last calendar month, not the last month with sales.
- "Most Returned Product Type" does not require a minimum sales volume.

## More pages

![Product detail](images/product-detail.png)

![Customer detail](images/customer-detail.png)

## Credits

Dataset and base project: Maven Analytics, *Microsoft Power BI Desktop for Business Intelligence*. The redesign is mine. I used Claude (AI) to review the model and get guidance on some of the fixes.

**Ángel Fierros** · [LinkedIn](https://www.linkedin.com/in/angel-fierros-/)
