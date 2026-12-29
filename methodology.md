
# Modeling Methodology

This section provides an overview of the analytical methods used to develop, evaluate, and select a predictive demand model for retail pricing optimization. Detailed model estimation, diagnostic results, and Python implementation are available in the Google Colab notebook.

## I. Data Preparation & Transformation

*Figure I. Original and Log-Transformed Sales Volume Distributions*

<p align="center">
<img width="567" height="447" alt="Original and Log-Transformed Sales Volume Distributions" src="https://github.com/user-attachments/assets/274b9e5b-d268-4b0d-bb06-603ebb7822aa" />
</p>

Weekly sales volume exhibited a heavily right-skewed distribution, with noticeable deviations from normality in the Q-Q plot. Applying a logarithmic transformation reduced skewness and produced a more symmetric distribution, supporting the evaluation of semi-log and log-log regression specifications.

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

The dataset was chronologically divided into a training set (Weeks 1–78) and a testing set (Weeks 79–104), representing a 75/25 split. This approach reflects a realistic forecasting scenario in which historical sales data is used to predict future demand.

**Evaluation Metrics**

| Metric | Purpose |
|---|---|
| Adjusted R² | Evaluates explanatory power while accounting for the number of predictors |
| AIC | Evaluates model fit while penalizing model complexity |
| BIC | Evaluates model fit with a stronger penalty for complexity |
| RMSE | Measures prediction error, with greater weight assigned to larger errors |
| MAE | Measures the average absolute prediction error |

Greater emphasis was placed on out-of-sample predictive accuracy given the project's pricing optimization objective. In-sample fit metrics were compared among models with the same dependent variable transformation.

**Prediction Adjustment & Diagnostics**

A smearing adjustment was applied to back-transform predictions from logarithmic models to the original sales volume scale and reduce retransformation bias.

Residual analysis and heteroskedasticity tests were also conducted to assess model assumptions. Evidence of heteroskedasticity was identified in both finalist models and was considered a limitation of the analysis.

Detailed regression outputs, diagnostic results, and adjustment calculations are available in the Google Colab notebook.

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

---

[Return to Main Project Page](README.md) | [View Google Colab Notebook](INSERT_COLAB_LINK)
