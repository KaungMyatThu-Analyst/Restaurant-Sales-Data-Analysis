# Restaurant-Sales-Data-Analysis
End-to-End Restaurant Analysis using SQL, Power BI and Python
📊 Restaurant Sales & Menu Engineering Analysis
📌Executive Summary
This project provides and end-to-end data analysis of a restaurant database (restaurant_db)
to identify top-selling menu items. Customer purchasing patterns, peak operational hours, and 
category revenue performance. The objective is to optimize menu engineering, staff scheduling, 
and marketing strategies for maximum profitability.

⚙️Tech Stack & Tools
- SQL (MySQL Workbench): Data extraciton, joining tables, filtering missing values, and aggregation.
- Power BI: Interactive dashboarding, data visualization, and revenue metric KPIS.
- Python (Pandas, Seaborn, Matplotlib): Market Basket Analysis (item pairings) and Time-Series Peak Hour Analysis.

🔑Key Business Insight & Recommendations
1. Top Selling Items & Categories
- Insight: Asian and Italian menu categories contribute over 60% of total revenue.
  Items like Edamame, Frech Fries, Tofu Pad Thai, and Korean Beef Bowl are consistently top performers.
- Action: Maintain strict stock control for core ingredients of top items to prevent stockouts.
  Introduct seasonal "Chef Specials" in Asian and Italian categories.
2. Market Basket Analysis (Item Pairings)
- Insight: Market Basket Analysis using Python revealed that Chips & Salsa is the most frequently co-purchased item.
  pairing heavily with Orange Chicken (9 orders). Steak Torta, and Edamame.
- Action: Create Combo Meal Offers (eg.Orange Chicken + Chips & Sala) at a slight discount to increase Average Order Value(AOV).
3. Peak Hours & Operational Workflow
- Insight: Order volume heavily peaks at 12:00 PM (Lunch - 55 orders) and 5:00 PM -6:00 PM (Dinner -47 orders).
- Action: Schedule maximum kitchen and service staff during these periods.Conduct kitchen prep work (Mise enplace) between 10:30 AM -11:30 AM.

💻Python Analysis Highlights
# Market Basket Analysis - Top Item Pairs
from itertools import combinations
from collections import Counter

orders_items = df.groupby('order_id')['item_name'].apply(list)
item_pairs = Counter()

for items in orders_items:
    unique_items = sorted(list(set(items)))
    item_pairs.update(counter for counter in combinations(unique_items, 2))
top_pairs = pd.DataFrame(item_pairs.most_common(10), columns=['Item Pair', 'Frequency'])
