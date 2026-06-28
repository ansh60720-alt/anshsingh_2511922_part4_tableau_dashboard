# Chart Selection Justification

**Name:** Ansh Singh  
**Student ID:** 2511922  
**Dashboard:** Executive Retail Sales Dashboard  
**Tool:** Tableau Desktop

---

## Introduction

In this document I will explain why I chose each chart for my dashboard. I learned in class that choosing the right chart is very important because wrong chart can confuse people and give wrong ideas about the data. I tried to match each chart to the business question it is answering.

---

## Chart 1 – Sales Trend Over Time (Line Chart)

**What Business Question it Answers:**  
How is the company sales changing month by month from 2024 to 2025? Is it going up or down?

**Why I Chose Line Chart:**  
Line chart is best for showing data that changes over time because the line shows the direction clearly. You can easily see if sales is going up, down or staying same. I also made it dual axis so both Sales and Profit lines show on same chart.

If I used bar chart it would be harder to see the trend. Pie chart would be completely wrong here because pie chart is for showing parts of a whole, not for time data.

**Fields I Used:**
- X axis: Order Date (by Month)
- Y axis (left): SUM of Sales (blue line)
- Y axis (right): SUM of Profit (orange line)
- Both lines on same chart as dual axis

**Design Principle I Applied:**  
I kept the background white and removed grid lines so the lines are clearly visible. I also added labels at the highest and lowest points so leadership can see peak and low months quickly.

**Mistake I Avoided:**  
I did not start the Y axis from a value other than zero because that would make small changes look very big and mislead the leadership team. Some people do this trick to make growth look more impressive but it is misleading.

---

## Chart 2 – Regional Performance (Map and Bar Chart)

**What Business Question it Answers:**  
Which regions of India are performing best and worst in terms of sales and profit?

**Why I Chose Map and Bar Chart:**  
I used two charts together here. The map shows geographic location of performance so leadership can see at one glance which part of India is doing well. The bar chart next to it shows exact numbers so they can compare precisely.

Map is perfect for geographic data because it gives real world context. Bar chart is good for comparing 4 categories (North, South, East, West) side by side.

**Fields I Used:**
- Map: State field (set as Geographic role in Tableau) | Color = SUM(Profit) | dark blue = high profit
- Bar: Region on Rows | SUM(Sales) on Columns | sorted descending

**Design Principle I Applied:**  
I used single color gradient on map (light to dark blue) to show profit. This is called sequencial color scale. I did not use different colors for each region because that would suggest the regions are different types of things, but they are actually same type of thing (regions) just with different values.

**Mistake I Avoided:**  
I did not use pie chart for regional comparison. Pie charts are very bad when you have to compare 4 or more segments of similar size because human eye cannot accurately judge the size of pie slices. Bar chart is much better for this.

---

## Chart 3 – Category Profitability (Treemap)

**What Business Question it Answers:**  
Which product categories and sub-categories are making most profit and which ones are struggling?

**Why I Chose Treemap:**  
Treemap is perfect when you have hierarchical data (Category → Sub-category) and you want to show both size and a second measure. In my treemap:
- Size of rectangle = how much sales that sub-category has
- Color of rectangle = profit margin (green = good, red = bad or low)

This way leadership can see in one chart which sub-categories are big revenue earners AND which ones have good/bad margins. No other chart can show both these things together for hierarchical data.

**Fields I Used:**
- Size: SUM(Sales)
- Color: Profit Margin (calculated field) - diverging color
- Label: Sub-category name and Profit amount
- Hierarchy: Category > Sub-category

**Design Principle I Applied:**  
I used diverging color scheme (red to green) for profit margin because it has natural meaning - red means danger/bad, green means good/safe. This makes the chart very intuitive for business people even if they dont know much about data visualization.

**Mistake I Avoided:**  
I avoided using stacked bar chart for sub-category comparison because when there are 13 sub-categories across 3 categories it becomes very hard to compare individual segments in stacked bars. Treemap handles this much better.

---

## Chart 4 – Customer Segment Performance (Bar Chart)

**What Business Question it Answers:**  
How are Consumer, Corporate and Home Office segments performing? Which segment is best and which has most risk?

**Why I Chose Bar Chart:**  
Bar chart is the most clear way to compare multiple values for same categories. I have 3 segments and I want to show Sales, Profit and Return Rate for each. Grouped bar chart shows all this information clearly.

I considered using a pie chart for segment share but pie chart only shows one measure and we need to show multiple measures for proper comparison.

**Fields I Used:**
- X axis: Customer Segment (3 segments)
- Y axis: SUM(Sales) for main bars
- Secondary view: Return Rate as a separate bar with different color
- Color: Blue for Sales bars, Red for Return Rate bars

**Design Principle I Applied:**  
I sorted segments by Return Rate from high to low (Home Office first, then Corporate, then Consumer) so leadership can immediately see which segment has highest risk. This is called purposeful sorting - you sort by the most important metric for decision making.

**Mistake I Avoided:**  
I did not use 3D bars. 3D bars look fancy but they are actually bad because they distort the heights and make it hard to read exact values. Always use flat 2D bars for accurate comparison.

---

## Chart 5 – Discount vs Profit (Scatter Plot)

**What Business Question it Answers:**  
Is there a relationship between discount given and profit earned? Does more discount always mean less profit?

**Why I Chose Scatter Plot:**  
Scatter plot is the only chart that can show relationship (correlation) between two numerical variables at the individual order level. Each dot in my scatter plot is one order. X axis shows discount amount and Y axis shows profit. You can clearly see the negative correlation - as discount goes up, profit goes down.

No other chart type can show this relationship at individual order level. Bar chart would only show averages and hide the full picture.

**Fields I Used:**
- X axis: Discount (continuous, 0 to 0.5)
- Y axis: Profit (continuous, can be negative)
- Color: Category (Technology = blue, Furniture = orange, Office Supplies = green)
- Transparency: Set to 60% so overlapping dots are visible
- Reference Line: Vertical line at 30% discount to show loss threshold

**Design Principle I Applied:**  
I added a reference line at 30% discount with label "Loss Zone →" to help leadership immediately understand where the danger starts. This is called annotation and it makes the chart more actionable.

**Mistake I Avoided:**  
I did not aggregate the data before plotting. Some people plot average profit per discount bucket which hides the full distribution and makes it look less dramatic. Showing individual orders reveals the true extent of the problem.

---

## Chart 6 – Shipping Performance (Horizontal Bar Chart)

**What Business Question it Answers:**  
Which shipping mode is fastest? Which shipping mode has highest order value? Is faster shipping linked to better business?

**Why I Chose Horizontal Bar Chart:**  
I used horizontal bars (not vertical) because the shipping mode names (Same Day, First Class, Second Class, Standard Class) are long and they fit better on the left side of horizontal bars. Vertical bars would require angled text which is harder to read.

I sorted bars by delivery days from highest to lowest so you can immediately see Standard Class is slowest.

**Fields I Used:**
- Y axis: Ship Mode (4 modes, sorted by delivery days)
- X axis: AVG(Delivery Days)
- Color: Shipping Delay Bucket calculated field (green = fast, yellow = medium, red = slow)
- Second chart beside it: Average Order Value per Ship Mode

**Design Principle I Applied:**  
Traffic light colors (green, yellow, red) for the delay buckets creates immediate visual meaning without needing to read numbers. This is called pre-attentive processing - the brain processes colors before consciously reading text.

**Mistake I Avoided:**  
I did not use a line chart for shipping modes. Line chart would imply there is a continuous relationship between the modes (like Same Day leads into First Class leads into Second Class) but these are just 4 separate categories with no inherent order or continuity.

---

## Chart 7 – Return Analysis (Highlight Table / Heat Map)

**What Business Question it Answers:**  
Which combination of category and region has highest return problem? Are there specific hotspots?

**Why I Chose Highlight Table:**  
Highlight table (also called heat map) is best when you want to show a matrix of values. I have 3 categories and 4 regions so I have 12 combinations. Highlight table shows all 12 in a compact grid and uses color to show which cells are high or low. Leadership can see patterns across both dimensions at once.

If I used a normal table with just numbers it would be hard to quickly spot which combinations are problematic. Color makes it instant.

**Fields I Used:**
- Rows: Category (3 categories)
- Columns: Region (4 regions)
- Color: Return Rate calculated field (white to red, darker = more returns)
- Labels: Actual return rate % shown in each cell so exact numbers are also readable

**Design Principle I Applied:**  
I choose red color for high return rate because red naturally means danger or warning. White for low return rate means safe. This makes the chart immediately understandable even for someone who has never seen a heat map before.

**Mistake I Avoided:**  
I did not use multiple separate bar charts (one for each category) to show returns by region. That would have taken more space and made comparison harder. Highlight table shows everything in one compact view which is much better for an executive dashboard where space is limited.

---

## Summary Table of All Charts

| Chart | Type | Why This Type |
|-------|------|--------------|
| Sales Trend | Line Chart | Shows direction of change over time |
| Regional Performance | Map + Bar | Map for geography, bar for exact comparison |
| Category Profitability | Treemap | Shows hierarchy with two measures (size and color) |
| Customer Segment | Bar Chart | Compares multiple segments on multiple metrics |
| Discount vs Profit | Scatter Plot | Shows correlation between two continuous variables |
| Shipping Performance | Horizontal Bar | Compares categories with long names |
| Return Analysis | Highlight Table | Shows matrix of two categorical variables |

---

## General Design Principles I Applied in the Whole Dashboard

1. **Consistent colors** - Blue always means Sales, Orange always means Profit throughout all charts. This way viewer doesn't get confused.

2. **No 3D charts** - 3D looks fancy but distorts data. I avoided all 3D chart types.

3. **Proper sorting** - All bar charts are sorted from highest to lowest unless there is a specific reason to sort differently.

4. **Clear titles** - Every chart has a clear title that tells what the chart is about without needing to read the whole chart.

5. **Filters at top** - All filters (Region, Category, Segment, Date, Ship Mode) are placed at the top of dashboard so they are easy to find.

6. **KPI cards at top** - Total Sales, Total Profit, Profit Margin, Return Rate are shown as big numbers at the very top so leadership can see overall picture immediately before looking at detailed charts.

7. **White background** - Clean white background makes all charts easy to read and looks professional.

---

*Chart selection was done based on data type and business question, not for decoration or to make dashboard look complex.*
