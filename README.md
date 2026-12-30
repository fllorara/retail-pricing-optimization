# Retail Pricing Strategy: Demand Modeling & Profit Optimization

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2fb7d879-c670-4663-ac54-28f9c6466197" />

## Project Background
The pricing and merchandising team at Mary's Supermarket is looking to improve the profitability of a branded orange juice product. The goal of this project is to help the team understand what drives customer demand and determine a retail price that maximizes contribution profit across all 15 store locations.

The analysis uses 1,560 store-week observations spanning 104 weeks of historical sales data. Regression models are used to understand how pricing, promotions, seasonality, and store-level differences relate to sales volume. These models are then used to compare different pricing scenarios and recommend a retail price for Week 105.

The findings can also help Mary's better understand its customers and make more informed pricing and promotional decisions in the future.

*Data Source: Anonymized historical retail sales data provided as part of a graduate-level marketing analytics course. Mary's Supermarket is a fictional name used for presentation purposes.*

## Key Takeaways
1. **Recommended retail price:** The model identified **$3.19** as the profit-maximizing retail price across all 15 stores for Week 105, projecting sales of 17,427 bottles, $55,593 in revenue, and **$10,805** in contribution profit
2. **Projected profit improvement:** Compared with the historical average retail price of $3.60, the recommended price is projected to increase weekly contribution profit by **$2,460 (29.5%)**. Although Mary's would earn less per bottle, the expected increase in sales volume would lead to higher overall profitability
3. **Customer price sensitivity:** A $0.10 increase in retail price was associated with a **14.3%** decrease in predicted sales volume, holding other factors constant. Prices ending in 9 were also associated with higher customer demand

**Supporting Documentation**
- [Modeling Methodology](methodology.md) — Detailed model specifications, variable definitions, and statistical methodology
- [Python Notebook](pricing_analysis.ipynb) — Complete Python analysis, code, and outputs

## I. Exploratory Data Analysis
Before developing a pricing strategy, it is important to understand historical sales patterns and the factors that may influence customer demand

### I.I Pricing and Customer Demand
Historical retail prices ranged from $2.74 to $4.18, with an average of $3.60.

*Figure I.I: Relationship Between Retail Price and Sales Volume*
<p align="center">
<img width="375" height="296" alt="image" src="https://github.com/user-attachments/assets/20283dbb-9f2b-4e71-92a6-ff9f77c54c7d" />
</p>

Retail price and sales volume had a moderate negative correlation (r = −0.382), with higher prices generally associated with lower sales volume. This relationship is illustrated in the figure using log-transformed sales volume for better visualization. While the findings suggest that lowering the retail price could increase sales, the impact on overall profitability depends on whether the additional sales outweigh the lower profit per bottle.

### I.II Promotional Activity
Promotions occurred in approximately 70% of store-week observations. This makes promotional activity an important consideration when evaluating customer demand.

*Table I.I. Average Retail Price and Sales Volume by Promotional Status*
<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/8b594485-18e5-41e2-a36a-03e5b57a3cf3" />
</p>

Average sales volume was approximately 34% higher during promotional periods. However, retail prices were also lower during these periods, which makes it difficult to determine whether higher sales were driven by promotional activity, lower prices, or a combination of both. Therefore, both factors should be considered when estimating customer demand.

### I.III Seasonality and Store-Level Differences
*Figure I.II: Average Weekly Sales Volume by Store and Season*
<p align="center">
<img width="519" height="389" alt="image" src="https://github.com/user-attachments/assets/1207cdb8-cead-4418-a73a-aa323ec35cc7" />
</p>

Sales volume varied across store locations and seasons, with demand generally highest during Season 1. Some stores, such as Store 137, maintained relatively consistent sales throughout the year, while others experienced larger seasonal changes. Therefore, accounting for these factors can help improve demand predictions and support more informed pricing decisions.

Overall, the exploratory findings highlight the importance of considering retail price, promotional activity, seasonality, and store-level differences when developing a demand model.

## II. Regression Modeling & Evaluation
### II.I Model Development & Specifications
Based on the exploratory findings, 11 regression models were developed to predict weekly sales volume under different pricing conditions. Linear, semi-log, and log-log models were explored to determine which approach best captures the relationship between retail price and customer demand.

The initial models focused on retail price and promotional activity. Additional variables were gradually introduced to evaluate whether accounting for other factors could improve demand predictions:
- **Seasonality:** Changes in demand throughout the year
- **Store locations:** Differences in baseline demand across the 15 stores
- **Psychological pricing:** Whether prices ending in 9 are associated with higher sales volume
- **Time trend:** Changes in customer demand over time

### II.II Model Performance Comparison
To evaluate how well the models predict future sales, the historical data was split chronologically:
- Training set (75%): Weeks 1–78
- Testing set (25%): Weeks 79–104

Adjusted R² and BIC were used to evaluate model fit and complexity, while RMSE and MAE were used to evaluate predictive accuracy. Since the goal is to support future pricing decisions, there was a greater emphasis on how accurately each model predicted sales volume in the testing set.

*Table II.I. Model Comparison*
<p align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/d92965a5-0fee-4da8-8651-4302ece5b32d" />
</p>
<sub><i><b>Note:</b> Adjusted R² and BIC are not directly comparable between the linear and log-transformed models. For this reason, RMSE and MAE were the main metrics used to compare predictive accuracy.</i></sub>
</p>

#### Key Findings: 
- Semi-log models showed competitive predictive performance, with M7 achieving the lowest RMSE and MAE among all candidate models
- Accounting for store-level differences improved predictive accuracy, highlighting the importance of understanding demand across different locations
- Including prices ending in 9 improved model fit but did not improve predictive accuracy over M7
- Adding a time trend improved model fit but resulted in larger prediction errors, suggesting that the additional variable did not improve the models' ability to predict future sales

Although M11 provided the best fit among the log-transformed models, M7 achieved the lowest prediction errors on the testing set. This highlights the importance of evaluating how well a model predicts future sales rather than how closely it fits historical data.

### II.III Model Selection for Pricing Optimization
M7 and M9 were selected for further analysis based on their similar predictive performance. Both models account for retail price, promotional activity, seasonality, and store-level differences, while M9 also considers the potential influence of prices ending in 9.

Both models were carried forward into the pricing optimization to determine whether accounting for psychological pricing would lead to a different pricing recommendation.

## III. Price & Profit Optimization
### III.I Pricing Optimization & Assumptions
To identify the most profitable retail price for Week 105, a range of pricing scenarios was evaluated using both M7 and M9 under the following assumptions:
- **Price range:** $2.74 to $4.18 in $0.01 increments, reflecting historical retail prices
- **Pricing strategy:** A standardized retail price across all 15 stores
- **Promotional activity:** No promotions planned for Week 105
- **Wholesale cost:** $2.57 per 64-ounce bottle

For each retail price, both models were used to predict sales volume and estimate total revenue and contribution profit across all 15 stores. The price generating the highest predicted contribution profit was then identified for each model.

### III.II Comparison of Pricing Recommendations
*Figure III.I. Predicted Contribution Profit by Retail Price and Model*
<p align="center">
<img width="1190" height="490" alt="image" src="https://github.com/user-attachments/assets/ca728ac9-b690-4da5-8051-111455ed2932" />
</p>

Both models identified similar profit-maximizing retail prices, with M7 recommending $3.22 and M9 recommending $3.19. While the profit curve for M7 follows a smooth pattern, M9 predicts higher profitability at prices ending in 9, reflecting the potential influence of psychological pricing.

Despite these differences, both models suggest that lowering the retail price from its historical average of $3.60 to around $3.20 could improve overall profitability. The consistency between the two models provides additional support for a lower pricing strategy.


### III.III Final Model Selection & Pricing Recommendation
M9 was selected as the final model because it offers comparable predictive accuracy to M7 while accounting for the potential influence of prices ending in 9. This is particularly relevant to Mary's, as price endings are another factor the pricing team can consider when setting retail prices.

Based on the optimization results, Mary's should consider implementing a standardized retail price of $3.19 across all 15 stores for Week 105, assuming no promotional activity and a wholesale cost of $2.57 per bottle.

### III.IV Projected Financial Impact
*Table III.I Projected Financial Impact of the Recommended Retail Price (M9)* 
<p align="center">
<img width="600" alt="image" src="https://github.com/user-attachments/assets/eb8891fd-1d67-43b8-9152-c25227f1216b" />
</p>
<sub><i><b>Note:</b> Both pricing scenarios reflect predicted Week 105 performance under the same business conditions, rather than actual historical financial results.</i></sub>
</p>

The recommended price reduction from $3.60 to $3.19 lowers contribution profit per bottle from $1.03 to $0.62. However, the projected increase in sales volume more than offsets this reduction, bringing estimated weekly contribution profit to $10,805 across all 15 stores, an increase of $2,460 (29.5%).

While M7 provides a more conservative estimate of 12.9% profit growth, both models predict higher profitability at the recommended price. This provides additional support for lowering the retail price, even without accounting for the potential benefits of psychological pricing.

The results highlight an important consideration for Mary's pricing strategy: a higher profit per bottle does not necessarily mean higher overall profitability. Customer response to price changes should also be considered when setting retail prices.

## IV. Business Recommendations & Considerations
- **Leverage psychological pricing:** Customers may perceive prices ending in 9 as more affordable or offering better value, which makes them more inclined to purchase. This is consistent with the positive relationship between 9-ending prices and sales volume observed in Model 9. Mary's should consider incorporating 9-ending prices, such as the recommended $3.19, into its future pricing decisions
- **Be mindful of price sensitivity:** With a $0.10 price increase associated with an approximately 14.3% decrease in predicted sales volume, even small pricing adjustments could have a substantial impact on demand and profitability. Mary's should monitor actual sales volume, revenue, and contribution profit after implementing the recommended price
- **Consider seasonal demand and store performance:** Sales patterns vary across seasons and store locations. Mary's should periodically reassess retail prices based on changing demand and individual store performance rather than maintaining the same pricing strategy throughout the year
- **Prioritize profitability when planning promotions:** Although promotions may encourage customers to purchase more, the additional sales may not be enough to offset lower profit margins. Mary's should evaluate promotional performance based on contribution profit rather than sales volume alone

## V. Limitations & Future Analysis
- **Historical sales data:** The models capture historical relationships but cannot establish causality or guarantee future performance. A controlled pricing pilot in a few selected stores could help validate the projected profit improvement before implementing the recommended price across all 15 locations
- **External market factors:** Competitor pricing, substitute products, and changing market conditions were not included in the analysis. Future analysis could account for these factors to better understand customer price sensitivity and improve demand predictions
- **Store-specific and seasonal pricing:** The analysis focuses on a standardized retail price across all 15 stores for Week 105. Given the differences in demand across stores and seasons, future analysis could explore whether price sensitivity varies by store or season and whether more targeted pricing strategies could generate additional profit
- **Promotional strategy:** The recommended price assumes no promotional activity. Future analysis could simulate different combinations of retail prices and promotions to identify when promotional activity is most profitable
