# Sales Data Analysis | Power BI

An interactive Power BI dashboard that analyzes sales performance across products, customers, promotions, and time.

## Overview
The report uses a star-schema data model (a central **Fact Table** linked to **Dim Customers**, **Dim Product**, **Dim Promotion**, and **Date** tables) with custom DAX measures such as Net Sales, Profit, Units Sold, and Discount Value.

## Report Pages
- **Overview:** Sales by city (map), discounts by promotion, Net Sales vs. Profit scatter plot, sales trend line, and order count card.
- **Comparison Sales/Profit/Quantity:** Side-by-side column charts with date slicers.
- **Top/Bottom 5 Analysis:** Best and worst products by Net Sales, Units Sold, and Profit.
- **Edit Interactions:** Shows how visuals filter and cross-highlight each other.
- **Table Visual:** Order-level table (customer, product, price, discount, net sales) with slicers for date, product, promotion, and customer.

## Screenshots
<!-- Add your screenshots to the images/ folder, then uncomment: -->
<!-- ![Overview](images/overview.png) -->
<!-- ![Comparison](images/comparison.png) -->
<!-- ![Top Bottom 5](images/top_bottom_5.png) -->

## Key Insights
- Which products and regions drive the most sales and profit
- How promotions and discounts affect revenue
- Sales trends over time
- Customer- and order-level detail

## Tools
Power BI Desktop, DAX, Data Modeling (Star Schema)

## How to Use
Download `Sales_Data_Analysis.pbix` and open it in Power BI Desktop.
