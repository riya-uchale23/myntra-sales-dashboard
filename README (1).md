# Myntra Sales Analysis Dashboard

An interactive Power BI dashboard analyzing 500K+ Myntra products across categories, brands, price segments, discounts and customer ratings.

![Dashboard Preview](dashboard.png)

## Objective
Turn raw Myntra product data into clear, decision-ready insights on pricing, discounting, brand performance and customer ratings.

## Tools & Technologies
- **Power BI** for dashboard design and interactivity
- **Power Query (M)** for data cleaning and transformation (ETL)
- **DAX** for KPI measures
- **Excel / CSV** as the data source

## Data Preparation
- Loaded the raw product data and cleaned and transformed it in Power Query
- Created derived columns such as `PriceSegment`, `RatingBucket` and `DiscountBucket`
- Built DAX measures for the KPIs below

## KPIs
Total Products | Total Brands | Average Rating | Average Discount % | Average Price | Premium Products

## Visuals
- **Category share:** donut chart of products by category
- **Rating distribution:** funnel chart by rating bucket
- **Rating vs Discount %:** scatter chart by category
- **Price vs Rating:** scatter chart by category
- **Price Segmentation Analysis:** 100% stacked bar by gender
- **Discount Distribution:** column chart by discount bucket
- **Top 10 Brand Leaderboard:** table with products, average rating and discount
- **Brand x Gender:** matrix of average rating
- **Product details:** table with brand, product name, MRP, price and rating

## Interactivity
Cross-filtering slicers for **Category**, **Brand**, **Price Segment** and **Rating Bucket**.

## How to Open
1. Download `myntra_dashboard.pbix`
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)

## Author
**Riya Uchale** | [LinkedIn](https://www.linkedin.com/in/riya-uchale-23698432b) | [GitHub](https://github.com/riya-uchale23)
