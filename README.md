# Retail Pricing Strategy: Demand Modeling & Profit Optimization

## Project Background
The retail pricing and merchandising team at Mary's Supermarket is evaluating its pricing strategy for a branded orange juice product to better understand how retail price, promotional activity, seasonality, and store-level differences relate to customer demand. The goal is to develop a predictive demand model and identify a standardized retail price that maximizes contribution profit across all store locations.

The analysis uses 1,560 store-week observations across 15 supermarket locations, spanning 104 weeks of historical sales data. The data includes weekly sales volume, retail prices, promotional activity, store identifiers, and time-related variables. Regression modeling and profit simulation are used to evaluate alternative pricing scenarios and determine the optimal retail price for Week 105.

### Key Takeaways
1. A $0.10 increase in retail price was associated with a 14.3% decrease in predicted sales volume, holding other factors constant. Prices ending in 9 were also associated with higher customer demand
2. The model identified $3.19 as the profit-maximizing retail price across all 15 stores for Week 105, projecting sales of 17,427 bottles, $55,593 in revenue, and $10,805 in contribution profit
3. Compared with the historical average retail price of $3.60, the recommended price is projected to increase weekly contribution profit by $2,460 (29.5%), as higher sales volume more than offsets the lower contribution profit per bottle

### Exploratory Data Analysis
<img width="184" height="191" alt="image" src="https://github.com/user-attachments/assets/745ec440-1761-4cc6-b5fe-eb0951483f88" />
- **Mean:** The average retail price was \$3.60, and the average weekly sales volume per store was approximately 40,915 ounces. Promotional activity occurred in approximately 70% of store-week observations
- **Median:** Half of the observations had a retail price at or below \$3.59, while the median weekly sales volume was 27,360 ounces
- **Standard Deviation:** Retail prices had a standard deviation of \$0.35, while weekly sales volume showed substantial variation across stores and weeks, with a standard deviation of 49,216 ounces
- **Minimum and Maximum:** Retail prices ranged from \$2.74 to \$4.18, while weekly sales volume ranged from 2,112 to 1,186,496 ounces
- **Potential Outlier:** The maximum sales volume of 1,186,496 ounces was considerably higher than the median of 27,360 ounces, suggesting a potential outlier that requires further investigation before considering removal

### Regression Modeling & Evaluation

### Price & Profit Optimization

## Business Recommendations & Considerations
- Reassess the standardized retail price periodically to account for seasonal changes in customer demand. Mary's could also explore store-specific pricing in the future to determine whether it offers additional profit opportunities
- Evaluate promotions based on profitability rather than sales volume alone, as higher promotional sales may not necessarily offset lower contribution profit per bottle
- Consider using prices ending in 9, as their positive association with customer demand may present an opportunity to improve profitability
- Monitor actual sales volume, revenue, and contribution profit after implementing the recommended price to determine whether the expected profit improvement is achieved and refine future pricing decisions
