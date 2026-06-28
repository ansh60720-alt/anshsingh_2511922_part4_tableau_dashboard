# Part 4: Tableau Executive Dashboard and Data Storytelling

**Student Name:** Ansh Singh  
**Student ID:** 2511922  
**Repository Name:** anshsingh_2511922_part4_tableau_dashboard

---

## Business Problem

I am working as a business analyst for a retail company's leadership team. The leadership team wants a dashboard to monitor how business is performing. They want to see:

- How sales and profit are trending over time
- Which regions are doing good and which are not
- Which product categories are profitable
- How different customer segments are behaving
- What is the impact of discounts on profit
- How shipping performance looks
- What is the return rate and where returns are happening most

The dashboard should not just show random charts. It should tell a story that helps leadership make decisions.

---

## Dataset Description

**File Location:** `data/dashboard_sales_data.xlsx`  
**Total Records:** 4,200 orders  
**Time Period:** January 2024 to December 2025  
**Source:** Provided dataset for Part 4 assignment

### Columns in Dataset

| Column Name | Data Type | What it Contains |
|-------------|-----------|-----------------|
| order_id | Text | Unique ID for each order |
| order_date | Date | When order was placed |
| ship_date | Date | When order was shipped |
| customer_id | Text | Customer unique ID |
| customer_segment | Text | Consumer, Corporate, or Home Office |
| region | Text | North, South, East, or West |
| state | Text | Indian state name |
| city | Text | City where order was delivered |
| category | Text | Furniture, Office Supplies, or Technology |
| sub_category | Text | More specific product type (13 types) |
| product_name | Text | Full name of product |
| ship_mode | Text | Same Day, First Class, Second Class, Standard Class |
| sales | Number | Total revenue from that order |
| quantity | Number | How many units were ordered |
| discount | Number | Discount given (0 to 1, where 0.2 means 20%) |
| profit | Number | Profit earned from that order |
| return_flag | Binary | 1 if order was returned, 0 if not |
| delivery_days | Number | How many days from order to delivery |
| customer_rating | Number | Customer satisfaction score out of 5 |
| campaign_channel | Text | How customer found us (Organic, Paid, Social, Email, Referral) |

### Assumptions I Made

1. All sales and profit values are in Indian Rupees (INR).
2. Profit in the dataset is gross profit and does not include warehouse and HR costs.
3. When discount value is 0.30 it means 30% discount was given.
4. Return_flag = 1 means the order was returned. Reason for return is not in the data.
5. Some rows have missing campaign_channel which I excluded from channel analysis.
6. Delivery days is calculated as difference between ship_date and order_date.

---

## Tableau Workbook

**File:** `tableau/executive_dashboard.twbx`  
**Software Required:** Tableau Desktop 2023 or higher

### Sheets in the Workbook

| Sheet Name | Chart Type | Purpose |
|------------|-----------|---------|
| Sales Trend | Line Chart | Monthly sales and profit from 2024 to 2025 |
| Regional Performance | Map + Bar Chart | Sales and profit by region and state |
| Category Profitability | Treemap | Revenue and margin by category and sub-category |
| Customer Segment View | Grouped Bar Chart | Compare segments on sales, profit and returns |
| Shipping Performance | Horizontal Bar | Delivery days and order value by ship mode |
| Discount vs Profit | Scatter Plot | How discount level affects profit |
| Return Analysis | Highlight Table | Return rate by category and region |
| KPI Cards | Text Sheets | Total Sales, Total Profit, Margin, Return Rate |
| Executive Dashboard | Dashboard | All above combined in one view |

---

## Calculated Fields I Created

I created 6 calculated fields in Tableau. They are important for the analysis.

### 1. Profit Margin
```
SUM([Profit]) / SUM([Sales])
```
This tells what percentage of sales is actual profit. A margin of 15% means for every 100 rupees of sales, 15 rupees is profit.

### 2. Cost
```
SUM([Sales]) - SUM([Profit])
```
This calculates cost of the product/order by subtracting profit from sales.

### 3. Average Order Value
```
SUM([Sales]) / COUNT([Order ID])
```
Average sales per order. Useful for comparing segments and shipping modes.

### 4. Return Rate
```
SUM([Return Flag]) / COUNT([Order ID])
```
Percentage of total orders that were returned. Higher is worse.

### 5. Shipping Delay Bucket
```
IF [Delivery Days] <= 1 THEN "Same Day / Next Day"
ELSEIF [Delivery Days] <= 3 THEN "2-3 Days"
ELSEIF [Delivery Days] <= 5 THEN "4-5 Days"
ELSE "6+ Days (Very Slow)"
END
```
Groups orders by delivery speed so we can compare shipping modes better.

### 6. Discount Tier
```
IF [Discount] = 0 THEN "No Discount"
ELSEIF [Discount] <= 0.10 THEN "Low (1-10%)"
ELSEIF [Discount] <= 0.20 THEN "Medium (11-20%)"
ELSEIF [Discount] <= 0.30 THEN "High (21-30%)"
ELSE "Very High (31%+)"
END
```
Groups orders by discount level to see impact on profit at each level.

---

## Dashboard Components

### KPI Cards (Top of Dashboard)
These are shown as big bold numbers at the very top:
- **Total Sales:** ₹21.7 Crore
- **Total Profit:** ₹3.33 Crore
- **Profit Margin:** 15.3%
- **Total Orders:** 4,200
- **Overall Return Rate:** 4.5%

### Charts in Dashboard
1. Sales Trend Line Chart (Monthly)
2. Regional Performance Map
3. Category Profitability Treemap
4. Discount vs Profit Scatter Plot
5. Return Analysis Highlight Table

### Filters I Added
All filters apply to all charts at the same time:
- **Region** – Filter by North, South, East, West
- **Category** – Filter by Furniture, Office Supplies, Technology
- **Customer Segment** – Filter by Consumer, Corporate, Home Office
- **Order Date Range** – Select specific time period
- **Ship Mode** – Filter by shipping type

### Dashboard Interaction
- When you click on a Region in the map, all other charts on the dashboard automatically filter to show only that region's data. This is called a dashboard action filter.

---

## Key Business Insights

Here are the most important things I found from this dashboard:

1. **Technology makes 84% of total profit** even though it is just one of three categories. Company is very dependent on it.

2. **South region has highest sales** at 6.47 crore. East and West regions are underperforming with only ~4.89 crore each.

3. **Discounts above 30% create losses**. Average profit at 31%+ discount is -1601 rupees per order. Company is loosing money on these orders.

4. **Furniture has 7.7% return rate** which is highest among all categories and more then double of Technology (3.0%).

5. **Furniture profit margin is only 6.9%** which is much lower then Technology (18.2%) and Office Supplies (14.8%).

6. **Same Day delivery customers spend more** - Average order value is 60,427 vs 50,442 for Standard Class.

7. **Home Office segment has highest return rate** at 5.7% which is higher than Consumer (3.9%) and Corporate (4.0%).

8. **Organic channel has best ROI** - generates 8.88 crore revenue which is highest of all acquisition channels.

---

## Dashboard Story Summary

The dashboard tells this story to the leadership team:

The retail business is growing from 2024 to 2025 but profit is not growing at same pace as revenue. Technology is the clear winner and should be invested in more. Furniture is the weakest link - low margins, high returns, and high costs make it a risk. 

South region is the best performing and East/West need more attention through targeted marketing. The discount strategy is broken - very high discounts (30%+) are actually making the company lose money. Home Office customers bring the most revenue but also return the most which reduces their actual value.

The top 3 things leadership should do immediately:
1. Set maximum discount limit at 20%
2. Review Furniture category - reprice or remove low-margin products
3. Increase Technology marketing in East and West regions

Full story is in `outputs/dashboard_story.md`

---

## Limitations and Assumptions

- Profit does not include overhead costs like rent, salaries, electricity etc. Real profit would be lower.
- Return reasons are not available in data. We can see THAT products are returned but not WHY.
- Campaign channel has missing data for some orders which may slightly effect channel analysis.
- Only 2 years of data is available. Longer history would give more reliable trend insights.
- City level analysis is possible but not included in main dashboard due to space constraints.

---

## Screenshots

| Screenshot File | What it Shows |
|----------------|--------------|
| `screenshots/full_dashboard.png` | Complete executive dashboard with all charts and KPIs |
| `screenshots/sales_trend_view.png` | Monthly sales trend line chart |
| `screenshots/regional_performance_view.png` | Map and bar chart of regional performance |
| `screenshots/category_profitability_view.png` | Treemap of category and sub-category profitability |
| `screenshots/filter_interaction_view.png` | Dashboard showing filter in action |

---

## Folder Structure

```
anshsingh_2511922_part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx
├── tableau/
│   └── executive_dashboard.twbx
├── outputs/
│   ├── dashboard_story.md
│   ├── business_insights.md
│   └── chart_selection_justification.md
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md
```

---

*This project is submitted for Part 4 of the Data Analytics assignment.*
