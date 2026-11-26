# Retail Supply Chain Performance | Power BI Capstone

## Project overview

For my Humber College Business Data Analytics capstone, my team examined how a retail business could bring sales and shipping information into one report. The aim was to give managers a starting point for comparing regions, reviewing how orders were shipped, and identifying products or categories that needed further investigation.

We used public retail data to simulate a Loblaw supply-chain scenario. I built the four-page Power BI dashboard and wrote most of the project documentation. For the machine-learning portion, I helped clean the data, and my teammates developed the model.

## Dashboard overview

I organized the dashboard around four areas: overall performance, supply chain operations, customer and regional analysis, and product performance. The overview gives readers a starting point with headline sales and order figures, monthly sales trends, and product comparisons. The other pages let them investigate a specific question in more detail.

![Power BI overview with headline metrics, monthly sales trends, and product comparisons](dashboard-overview.png)

## Shipping performance

The operations page lets users compare shipping times by region and see how orders were distributed across shipping modes. These visuals answer two separate questions: how long orders took to ship and which shipping modes were used most often. The region filter lets users narrow the analysis to the area they are responsible for.

![Supply chain operations page with regional shipping comparisons and orders by ship mode](shipping-performance.png)

## Testing the dashboard

During testing, we found that a chart intended to show a monthly sales trend was summing `order_year`. The line looked plausible at a glance, but adding year values does not tell a manager anything about sales. The intended correction was to use Total Sales as the measure and keep month as the time field.

This example illustrates why I check the fields and aggregation behind a visual as well as its title. To verify a monthly sales chart, I would compare a plotted month with the source sales total for the same month, year, and filters.

![Capstone testing example showing the original order-year aggregation and the intended monthly sales visual](dashboard-validation.png)

## Data and limitations

The prototype uses the [Retail Supply Chain Sales Dataset](https://www.kaggle.com/datasets/shandeep777/retail-supply-chain-sales-dataset). The preparation workflow kept 9,994 records and added fields for reporting, including a shipping interval calculated from order date and ship date.

That interval measures the time from order placement to shipment. Assessing on-time delivery would require additional information, such as the actual delivery date and a promised delivery date. The results describe the public dataset used in the capstone.
