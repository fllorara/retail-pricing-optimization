# Modeling Methodology
This section provides an overview of the analytical methods used to develop, evaluate, and select a predictive demand model for retail pricing optimization. Detailed model estimation, diagnostic results, and Python implementation are available in the Google Colab notebook.

## I. Data Preparation & Transformation
*Figure I. Original and Log-Transformed Sales Volume Distributions*

<p align="center">
<img width="567" height="447" alt="Original and Log-Transformed Sales Volume Distributions" src="https://github.com/user-attachments/assets/274b9e5b-d268-4b0d-bb06-603ebb7822aa" />
</p>

The original sales volume was highly right-skewed, with most observations concentrated at lower sales volumes and a few exceptionally high observations. This is evident in the histogram, while the QQ plot shows substantial departures from a normal distribution, particularly in the upper tail.

After applying a logarithmic transformation, the distribution became more symmetric, and the QQ plot showed that the observations followed the theoretical normal distribution more closely, although some deviations remained in the tails. This supported exploring semi-log and log-log regression models to better account for differences in sales volume across observations.

## II. Model Development & Specifications
Based on the exploratory findings, multiple regression models were developed to estimate customer demand. Linear, semi-log, and log-log specifications were evaluated, with additional variables gradually introduced to account for promotional activity, seasonality, store-level differences, psychological pricing, and potential time trends.

**Regression Types**
| Regression Type | Dependent Variable | Price Variable | Interpretation |
|---|---|---|---|
| Linear | Sales Volume | Price | Absolute change in sales volume associated with an absolute change in retail price |
| Semi-Log | Log(Sales Volume) | Price | Percentage change in sales volume associated with an absolute change in retail price |
| Log-Log | Log(Sales Volume) | Log(Price) | Percentage change in sales volume associated with a percentage change in retail price |

**Variable Definitions**
| Variable | Type | Description & Purpose |
|---|---|---|
| Quant | Continuous | Weekly sales volume in ounces (dependent variable) |
| Price | Continuous | Retail price per bottle; captures price sensitivity |
| Deal | Binary | Promotional activity (1 = Yes, 0 = No) |
| Season | Categorical | Seasonal period (1–4); accounts for seasonal differences in demand |
| store | Categorical | Store identifier; accounts for differences in demand across 15 locations |
| End9 | Binary | Price ending in 9 (1 = Yes, 0 = No); captures potential psychological pricing effects |
| Week | Discrete | Weekly observation period; captures potential trends in demand over time |

**Regression Model Specifications**
| Model | Regression Type | Price | Deal | Season | Store | End9 | Week |
|---|---|---|---|---|---|---|---|
| M1 | Linear | ✓ | ✓ | — | — | — | — |
| M2 | Log-Log | Log | ✓ | — | — | — | — |
| M3 | Semi-Log | ✓ | ✓ | — | — | — | — |
| M4 | Log-Log | Log | ✓ | ✓ | — | — | — |
| M5 | Semi-Log | ✓ | ✓ | ✓ | — | — | — |
| M6 | Log-Log | Log | ✓ | ✓ | ✓ | — | — |
| M7 | Log-Log | Log | ✓ | ✓ | ✓ | ✓ | — |
| M8 | Semi-Log | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| M9 | Semi-Log | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| M10 | Log-Log | Log | ✓ | ✓ | ✓ | ✓ | ✓ |
| M11 | Semi-Log | ✓ | ✓ | ✓ | ✓ | — | ✓ |

*✓ = Variable included; Log = Log-transformed variable; — = Variable excluded.*

## III. Model Evaluation & Diagnostics
**Training & Testing Methodology**


The dataset was chronologically divided into a training set (Weeks 1–78) and a testing set (Weeks 79–104), representing a 75/25 split. The testing set allows us to evaluate how well the models predict sales on data they have not previously seen.

**Evaluation Metrics**
| Metric | Purpose |
|---|---|
| Adjusted R² | Evaluates explanatory power while accounting for the number of predictors |
| AIC | Evaluates model fit while penalizing model complexity |
| BIC | Evaluates model fit with a stronger penalty for complexity |
| RMSE | Measures prediction error, with greater weight assigned to larger errors |
| MAE | Measures the average absolute prediction error |

Since the main objective of this project is to predict demand and identify the profit-maximizing price, greater emphasis was placed on predictive accuracy (RMSE and MAE). Adjusted R², AIC, and BIC were used to compare model fit, but only between models that use the same dependent variable (Quant or logQuant).

**Prediction Adjustment & Diagnostics**

A smearing adjustment was applied to convert predictions from logarithmic models back to the original sales volume scale. Without this adjustment, the predicted sales volume may be underestimated, which could affect the accuracy of the revenue and profit estimates.

Additional model diagnostics were conducted to assess the reliability of the two finalist models (M7 and M9) and determine whether one model was more suitable than the other. Residual plots and Q-Q plots were used to examine the distribution and patterns of prediction errors, while heteroskedasticity tests were used to check whether the error variance was consistent across observations.

Both models showed similar residual patterns and evidence of heteroskedasticity. Since neither model performed noticeably better in the diagnostic tests, greater emphasis was placed on predictive accuracy when selecting the final model. Heteroskedasticity was also taken into consideration as a limitation of the analysis.

## IV. Price & Profit Optimization
The fitted demand models were used to predict weekly sales volume across a range of candidate retail prices for Week 105. Predicted sales volume was converted into bottles to estimate total revenue and contribution profit across all 15 store locations.

**Pricing Assumptions**
| Parameter | Assumption |
|---|---|
| Forecast Period | Week 105 |
| Store Locations | 15 |
| Pricing Strategy | Standardized retail price across all locations |
| Wholesale Cost | $2.57 per bottle |
| Promotional Activity | No promotion (Deal = 0) |

**Financial Calculations**

Predicted sales volume, revenue, and contribution profit were calculated for each candidate retail price using the following formulas:

$$
\text{Predicted Bottles} =
\frac{\text{Predicted Sales Volume (oz)}}{\text{Ounces per Bottle}}
$$

$$
\text{Revenue} =
\text{Retail Price} \times \text{Predicted Bottles}
$$

$$
\text{Contribution Profit} =
(\text{Retail Price} - \text{Wholesale Cost})
\times \text{Predicted Bottles}
$$

The profit-maximizing retail price was identified by selecting the candidate price that generated the highest predicted total contribution profit across all 15 store locations.

[Return to Main Project Page](README.md) | [View Python Notebook](pricing_analysis.ipynb)
