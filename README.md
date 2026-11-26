# Retail Supply Chain Performance | Power BI Capstone

For my Humber College Business Data Analytics capstone, my team examined how a retailer could bring sales and shipping information into one report. We used public retail data to simulate a Loblaw supply chain scenario. The aim was to help managers compare regions, review shipping activity, and identify product categories that warranted a closer look.

## My contribution

I built the four-page Power BI dashboard and wrote most of the project documentation. I also helped clean the data for the machine-learning portion. My teammates developed the model.

## Dashboard overview

I organized the report around overall performance, supply chain operations, customer and regional analysis, and product performance. The overview gives readers a starting point with sales, order volume, profit by region, and product comparisons. The operations page lets them compare the time from order placement to shipment across regions and see how orders were distributed by shipping mode.

![Power BI overview with sales and profit KPIs, a 12.5% profit margin, and regional and product comparisons](dashboard-overview.png)

## Shipping performance

![Supply Chain Operations page with shipping days by region, order counts by shipping mode, returns by category, and sales by representative](shipping-performance.png)

## Testing the dashboard

During testing, I found that one chart intended to show monthly sales was summing `order_year`. The line looked plausible at first, but the values did not represent sales. I changed the measure to Total Sales and grouped the results by month of the year. Each point now combines sales for that calendar month across the years in the dataset.

![Corrected Power BI line chart showing Total Sales by month of the year](monthly-sales-after.png)

## Data and limitations

The project uses the [Retail Supply Chain Sales Dataset](https://www.kaggle.com/datasets/shandeep777/retail-supply-chain-sales-dataset). The data preparation workflow retained 9,994 records and calculated the time between order placement and shipment. Assessing on-time delivery would require promised and actual delivery dates. The figures shown here reflect the public dataset used for the capstone.
