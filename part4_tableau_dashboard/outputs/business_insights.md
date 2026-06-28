# Business Insights Report

**Name:** Ansh Singh  
**Student ID:** 2511922  
**Dataset:** dashboard_sales_data.xlsx  
**Total Orders:** 4200 | **Period:** 2024–2025

---

## Calculated Fields I Created in Tableau

Before writing insights I want to explain the calculated fields I made because the insights are based on these calculations.

| Field Name | Formula in Tableau | What it does |
|------------|-------------------|--------------|
| Profit Margin | `SUM([Profit]) / SUM([Sales])` | Tells how much percent of sales is actual profit |
| Cost | `[Sales] - [Profit]` | How much the product costed to the company |
| Average Order Value | `SUM([Sales]) / COUNT([Order ID])` | Average money per order |
| Return Rate | `SUM([Return Flag]) / COUNT([Order ID])` | How many orders out of total got returned |
| Shipping Delay Bucket | IF delivery days is 0-1 then "Fast", 2-3 then "Medium", 4-5 then "Slow", above 5 then "Very Slow" | Groups orders by how fast they were delivered |
| Discount Tier | Groups discount into No Discount, Low (1-10%), Medium (11-20%), High (21-30%), Very High (31%+) | Helps to compare profit at different discount levels |

---

## Insight 1 – Sales Trend: Business is Growing But Slowly

**What I Observed:**  
When I made the sales trend chart I could see that sales went up from 2024 to 2025. In 2024 total sales was 10.62 crore and in 2025 it became 11.08 crore. Orders also went up from 2057 to 2143.

**Data Evidence:**
- 2024 Sales = ₹10,62,41,000 | Profit = ₹1,64,72,754 | Orders = 2057
- 2025 Sales = ₹11,07,77,000 | Profit = ₹1,68,33,558 | Orders = 2143
- Sales growth = 4.3% but profit growth is only 2.2%

**Business Meaning:**  
Sales is growing which is good but profit is not growing at same rate. This means costs are going up or discounts are increasing. The company needs to check why profit growth is slower than sales growth.

**What Should be Done:**  
Company should look at where the extra costs are coming from in 2025. They should also check if discounts increased in 2025 compared to 2024 because that can reduce profit margin.

---

## Insight 2 – Regional Performance: South is Best, East and West Need Attention

**What I Observed:**  
In the regional map and bar chart, South region has clearly highest sales. North is second, then West and East are almost same and lowest.

**Data Evidence:**
- South: Sales = ₹6,46,93,706 | Profit = ₹99,87,912 | Margin = 15.4%
- North: Sales = ₹5,45,55,800 | Profit = ₹83,14,884 | Margin = 15.2%
- West: Sales = ₹4,89,08,980 | Profit = ₹74,04,073 | Margin = 15.1%
- East: Sales = ₹4,88,59,164 | Profit = ₹75,99,443 | Margin = 15.6%

**Business Meaning:**  
All regions have almost same profit margin (around 15%) which means the efficiency is same everywhere. The problem is East and West are generating less volume of sales. Its not a quality problem, its a quantity problem.

**What Should be Done:**  
Company should run more marketing campains in East and West regions to get more orders from there. Specially Technology products should be pushed in these regions because Technology has best margins.

---

## Insight 3 – Category Profitability: Technology is Making Most Profit, Furniture is Struggling

**What I Observed:**  
In the treemap chart I made, Technology is the biggest and most profitable box. Office Supplies is small. Furniture has good size but the colour shows low margin.

**Data Evidence:**
- Technology: Sales = ₹15.4 crore | Profit = ₹2.8 crore | Margin = 18.2%
- Furniture: Sales = ₹5.16 crore | Profit = ₹35.6 lakh | Margin = 6.9%
- Office Supplies: Sales = ₹1.15 crore | Profit = ₹17.1 lakh | Margin = 14.8%
- Technology profit is 84.2% of total profit

**Business Meaning:**  
The company is very depandant on Technology for profit. If Technology sales falls due to competition or market change, total profit will fall very badly. Furniture is taking up a lot of resources but not giving back enough profit.

**What Should be Done:**  
Company should try to improve Furniture margins by negociating better prices with suppliers. Also they should think about whether some low margin furniture products are worth selling at all.

---

## Insight 4 – Sub-Category Analysis: Tables and Bookcases are Weakest, Copiers are Strongest

**What I Observed:**  
When I drilled down into sub-categories in the bar chart, I found that Copiers and Accessories in Technology have very high margins. But Tables and Bookcases in Furniture have very poor margins around 5-6%.

**Data Evidence:**
- Copiers: Revenue ₹4,06,12,514 | Profit ₹73,10,055 | Margin = 18.0%
- Accessories: Revenue ₹3,91,98,321 | Profit ₹71,86,862 | Margin = 18.3%
- Tables: Revenue ₹1,28,95,344 | Profit ₹73,15,336 | Margin = 5.7%
- Bookcases: Revenue ₹1,24,68,764 | Profit ₹71,17,331 | Margin = 5.7%

**Business Meaning:**  
Copiers earn same profit as Tables but from much less revenue. This shows how inefficent Furniture sub-categories are compared to Technology. Bookcases and Tables together are taking resources but not giving good returns.

**What Should be Done:**  
Leadership should seriously think about repricing Furniture products. Tables especialy should be priced higher or discontinued if prices cannot be increased because 5.7% margin after considering returns and logistics might actually be negative.

---

## Insight 5 – Customer Segment: Home Office Buys Most But Also Returns Most

**What I Observed:**  
Home Office segment has highest sales of 7.45 crore but I also noticed in the return analysis chart that Home Office has highest return rate of 5.7%. Consumer segment is the safest with only 3.9% return rate.

**Data Evidence:**
- Home Office: Sales ₹7,45,00,746 | Profit ₹1,15,55,047 | Returns = 82 orders = 5.7%
- Corporate: Sales ₹7,06,30,732 | Profit ₹1,07,20,684 | Returns = 56 orders = 4.0%
- Consumer: Sales ₹7,18,86,173 | Profit ₹1,10,30,581 | Returns = 53 orders = 3.9%

**Business Meaning:**  
Home Office is the best segment for sales but the high return rate is a problem. Each returned order means company has to pay for reverse logistics and the product may not be resaleable. So actual profit from Home Office might be lower than what is showing in dashboard.

**What Should be Done:**  
Company should study what Home Office customers are returning. If it is Furniture products then there might be a mismatch between product images and actual product quality. Better product descriptions and photos might reduce returns.

---

## Insight 6 – Discount Impact: High Discounts are Destroying Profit

**What I Observed:**  
In the scatter plot of Discount vs Profit, I can clearly see that as discount increases, profit goes down. And when discount crosses 30%, many orders show negative profit which means company is actually loosing money.

**Data Evidence:**
- No Discount: Average Profit = ₹13,202 per order
- 1–10% Discount: Average Profit = ₹10,010 per order
- 11–20% Discount: Average Profit = ₹6,336 per order
- 21–30% Discount: Average Profit = ₹3,181 per order
- 31%+ Discount: Average Profit = **-₹1,601 per order** (LOSS)

**Business Meaning:**  
This is a very importent finding. Company is giving 13.7% average discount which is pulling down margins significantly. Worst part is orders with 31%+ discount are not just low profit, they are actually loss-making. Company is paying customers to buy their products in a way.

**What Should be Done:**  
Immediately put a maximum discount limit of 20% for all products. Replace heavy discounts with other offers like free shipping or loyalty points which cost less than giving direct discount on price.

---

## Insight 7 – Shipping Performance: Standard Class is Slowest and Has Lowest Order Value

**What I Observed:**  
In the shipping performance bar chart, Standard Class has average delivery of 4.71 days which is the slowest. Same Day delivery is fastest at 0.40 days. Interestingly, faster shipping modes also have higher average order value.

**Data Evidence:**
- Same Day: Avg Delivery = 0.40 days | Avg Sales per order = ₹60,428 | Avg Profit = ₹9,102
- First Class: Avg Delivery = 1.77 days | Avg Sales = ₹50,712 | Avg Profit = ₹7,364
- Second Class: Avg Delivery = 2.68 days | Avg Sales = ₹53,333 | Avg Profit = ₹8,261
- Standard Class: Avg Delivery = 4.71 days | Avg Sales = ₹50,442 | Avg Profit = ₹7,839

**Business Meaning:**  
Customers who choose fast delivery also tend to spend more money. This might be because they are buying urgent or high-value products. Standard Class customers are slower and spend less. Also slower delivery might lead to more cancellations and returns.

**What Should be Done:**  
Company should try to encourage customers to choose faster delivery options by showing the benifit of quick delivery at checkout. This can naturally increase average order value.

---

## Insight 8 – Return Patterns: Furniture Returns Are a Double Problem

**What I Observed:**  
In the return analysis highlight table I made, Furniture category clearly has the darkest red colour showing highest return rate. It is 7.7% which is very high. Technology is only 3.0%.

**Data Evidence:**
- Furniture: 88 returns out of 1143 orders = 7.7% return rate
- Office Supplies: 61 returns out of 1638 orders = 3.7% return rate
- Technology: 42 returns out of 1419 orders = 3.0% return rate
- Overall return rate = 191 out of 4200 = 4.5%

**Business Meaning:**  
Furniture already has lowest margin (6.9%) and on top of that it has highest return rate (7.7%). When a furniture order is returned, company looses the original profit AND has to pay for return shipping which is expensive for large items like tables and bookcases. So furniture might actually be making a net loss when everything is counted.

**What Should be Done:**  
Company should add better product images, detailed dimensions, and assembly videos on website to set correct expectations for Furniture customers. Also a stricter return policy for Furniture (like 7 day return window instead of 30 days) can reduce return abuse. Leadership should seriously consider whether Furniture category is worth keeping in current form.

---

*All insights are based on data analysis done in Tableau Desktop using dashboard_sales_data.xlsx provided for Part 4.*
