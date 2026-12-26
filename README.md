# Retail Pricing Strategy: Demand Modeling & Profit Optimization

<img width="1658" height="500" alt="image" src="https://github.com/user-attachments/assets/2fb7d879-c670-4663-ac54-28f9c6466197" />

## Project Background
The retail pricing and merchandising team at Mary's Supermarket is evaluating its pricing strategy for a branded orange juice product to better understand how retail price, promotional activity, seasonality, and store-level differences relate to customer demand. The goal is to develop a predictive demand model and identify a standardized retail price that maximizes contribution profit across all store locations.

The analysis uses 1,560 store-week observations across 15 supermarket locations, spanning 104 weeks of historical sales data. The data includes weekly sales volume, retail prices, promotional activity, store identifiers, and time-related variables. Regression modeling and profit simulation are used to evaluate alternative pricing scenarios and determine the optimal retail price for Week 105.

## Key Takeaways
1. A $0.10 increase in retail price was associated with a 14.3% decrease in predicted sales volume, holding other factors constant. Prices ending in 9 were also associated with higher customer demand
2. The model identified $3.19 as the profit-maximizing retail price across all 15 stores for Week 105, projecting sales of 17,427 bottles, $55,593 in revenue, and $10,805 in contribution profit
3. Compared with the historical average retail price of $3.60, the recommended price is projected to increase weekly contribution profit by $2,460 (29.5%), as higher sales volume more than offsets the lower contribution profit per bottle

**Supporting Documentation**
- [Modeling Methodology](methodology.md) — Detailed model specifications, variable definitions, and statistical methodology
- [Jupyter Notebook](pricing_optimization.ipynb) — Complete Python analysis, code, and outputs

## I. Exploratory Data Analysis
Before building models, it is important to understand historical sales patterns and the factors associated with customer demand to identify a profitable pricing strategy for Mary's.

*Table I.I. Descriptive Statistics for Retail Price, Sales Volume, and Promotions*
<p align="center">
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/745ec440-1761-4cc6-b5fe-eb0951483f88" />
</p>

- Retail prices ranged from $2.74 to $4.18, with an average of $3.60
- Weekly sales volume varied substantially across stores and weeks, with the maximum considerably higher than the median, suggesting a potential outlier
- Promotional activity occurred in approximately 70% of store-week observations, highlighting the importance of accounting for promotions when modeling customer demand

*Figure I.I: Relationship Between Retail Price and Sales Volume*
<p align="center">
<img width="375" height="296" alt="image" src="https://github.com/user-attachments/assets/20283dbb-9f2b-4e71-92a6-ff9f77c54c7d" />
</p>

Retail price and sales volume had a moderate negative correlation (r = −0.382), indicating that higher prices were generally associated with lower sales volume. This relationship is important in determining the optimal retail price. However, promotional activity may also explain differences in sales volume.

*Table I.II. Average Retail Price and Sales Volume by Promotional Status*
<p align="center">
<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/b7a4cad1-e740-4629-9163-e19a67d71fd6" />
</p>

Average sales volume was approximately 34% higher during promotional periods. However, retail prices were also lower during these periods, making it difficult to determine whether higher sales were driven by promotional activity, lower prices, or a combination of both. These findings support including both retail price and promotional activity in the regression models.

*Figure I.II: Relationship Between Store and Season*
<p align="center">
<img width="519" height="389" alt="image" src="https://github.com/user-attachments/assets/1207cdb8-cead-4418-a73a-aa323ec35cc7" />
</p>

Beyond pricing and promotions, sales patterns also varied across store locations and seasons. The average weekly sales volume was generally highest in Season 1 across many stores, while sales in Seasons 2–4 were relatively consistent. Additioanlly, some stores, such as Store 137, maintained comparatively stable sales across all four seasons, whereas others experienced larger seasonal differences. These observations highlight the importance of accounting for both store level and seasonal differences when modeling customer demand.

*Figure I.III. Original and Log-Transformed Sales Volume Distributions*
<p align="center">
<img width="567" height="447" alt="image" src="https://github.com/user-attachments/assets/274b9e5b-d268-4b0d-bb06-603ebb7822aa" />
</p>

The original sales volume distribution is heavily right-skewed, with noticeable deviations from normality in the Q-Q plot. Applying a logarithmic transformation reduces skewness and produces a more symmetric distribution. This is also reflected in the Q-Q plot, where the observations align more closely with the reference line. These findings support exploring semi-log and log-log regression models.

## II. Regression Modeling & Evaluation

### Model Development & Specifications
Based on the exploratory findings, ten regression models were developed to estimate customer demand. The initial models focused on the relationship between retail price, promotional activity, and sales volume, using linear, semi-log, and log-log specifications.

Additional variables were gradually introduced to evaluate whether accounting for other factors could improve model performance:
- Seasonality: Accounts for differences in customer demand across seasonal periods
- Store Locations: Captures differences in baseline demand across the 15 stores
- Psychological Pricing: Examines whether prices ending in 9 are associated with higher customer demand
- Time Trend: Evaluates whether customer demand changes over time

Detailed variable definitions and regression specifications are available in the [Modeling Methodology](methodology.md).

### Model Performance Comparison
The data was split chronologically, with Weeks 1–78 used for model training (75%) and Weeks 79–104 used for testing (25%) to assess the models' ability to predict future sales volume.
Adjusted R² and BIC were used to evaluate model fit and complexity, while RMSE and MAE were used to evaluate predictive accuracy on the original sales volume scale.
Since the linear model predicts sales volume directly, its Adjusted R² and BIC cannot be directly compared with those of the semi-log and log-log models. Therefore, RMSE and MAE were the primary metrics used to compare predictive performance across all model specifications.

*Table II.I. Model Comparison*
<p align="center">
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/d92965a5-0fee-4da8-8651-4302ece5b32d" />
</p>

- Regression Type: Why the linear model was not carried forward.
- Seasonality: Whether seasonal controls improved predictions.
- Store-Level Differences: Whether accounting for store locations improved predictions.
- Psychological Pricing: Whether prices ending in 9 provided additional predictive value.
- Time Trend: Whether adding Week improved predictions or introduced unnecessary complexity.
- Model Shortlisting: Why M7 and M9 remained promising candidates.

## III. Price & Profit Optimization

### Simulation Methodology & Assumptions
Both M7 and M9 were carried forward into the profit simulation to evaluate whether differences in model specifications would lead to different pricing recommendations.

The simulation was conducted under the following assumptions:
- Retail prices range from $2.74 to $4.18 in $0.01 increments, reflecting the historical price range.
- A standardized retail price is applied across all 15 stores for Week 105.
- No promotional activity is planned for Week 105 (Deal = 0).
- The wholesale cost remains constant at $2.57 per 64-ounce bottle.

For each retail price, sales volume was predicted using both models and converted into bottles to estimate revenue and contribution profit. The retail price generating the highest predicted contribution profit was identified for each model.

### Comparison of Pricing Recommendations
*Figure III.1. Predicted Contribution Profit by Retail Price and Model*
<p align="center">
<img width="1023" height="470" alt="image" src="https://github.com/user-attachments/assets/87231598-6748-40f7-bde0-1d9be014ddb0" />
</p>

Both models identified similar profit-maximizing retail prices, with M7 recommending $3.22 and M9 recommending $3.19. However, the profit curve for M7 follows a smooth pattern, while M9 shows noticeable increases in predicted profitability at prices ending in 9. This difference reflects the inclusion of psychological pricing in M9. Despite differences in model specifications, both models suggest that a retail price near $3.20 could maximize contribution profit. Hence, the consistency between the two recommendations provides additional support for lowering the retail price from its historical average of $3.60.


### Final Model Selection & Pricing Recommendation
As identified, both M7 and M9 produced similar optimal retail prices of $3.22 and $3.19, respectively, suggesting that the pricing recommendation is relatively consistent across the two model specifications. Yet, M9 was selected as the final model because it accounts for the potential influence of prices ending in 9 on customer demand. This provides a more detailed representation of how customers may respond to different retail prices.

Based on the simulation results, Mary's should implement a standardized retail price of $3.19 across all 15 stores for Week 105, assuming no promotional activity and a wholesale cost of $2.57 per bottle.


### Projected Financial Impact
*Table III.II Projected Financial Impact of the Recommended Retail Price (M9)* 
<p align="center">
<img width="349" height="114" alt="image" src="https://github.com/user-attachments/assets/eb8891fd-1d67-43b8-9152-c25227f1216b" />
</p>

Compared with the historical average retail price of $3.60, the recommended price of $3.19 reduces contribution profit per bottle from $1.03 to $0.62. However, the projected increase in sales volume more than offsets the lower contribution per bottle, resulting in an estimated increase of $2,460 (29.5%) in weekly contribution profit across all 15 stores.

These findings demonstrate that a higher profit margin per bottle does not necessarily translate into greater overall profitability.

## Business Recommendations & Considerations
- Reassess the standardized retail price periodically to account for seasonal changes in customer demand. Mary's could also explore store-specific pricing in the future to determine whether it offers additional profit opportunities
- Evaluate promotions based on profitability rather than sales volume alone, as higher promotional sales may not necessarily offset lower contribution profit per bottle
- Consider using prices ending in 9, as their positive association with customer demand may present an opportunity to improve profitability
- Monitor actual sales volume, revenue, and contribution profit after implementing the recommended price to determine whether the expected profit improvement is achieved and refine future pricing decisions

## Limitations & Future Analysis
