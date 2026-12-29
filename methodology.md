# Modeling Methodology


*Table I.I. Descriptive Statistics for Retail Price, Sales Volume, and Promotions*
<p align="center">
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/745ec440-1761-4cc6-b5fe-eb0951483f88" />
</p>

- Retail prices ranged from $2.74 to $4.18, with an average of $3.60
- Weekly sales volume varied substantially across stores and weeks, with the maximum considerably higher than the median, suggesting a potential outlier
- Promotional activity occurred in approximately 70% of store-week observations, highlighting the importance of accounting for promotions when modeling customer demand


*Figure I.III. Original and Log-Transformed Sales Volume Distributions*
<p align="center">
<img width="567" height="447" alt="image" src="https://github.com/user-attachments/assets/274b9e5b-d268-4b0d-bb06-603ebb7822aa" />
</p>

The original sales volume distribution is heavily right-skewed, with noticeable deviations from normality in the Q-Q plot. Applying a logarithmic transformation reduces skewness and produces a more symmetric distribution. This is also reflected in the Q-Q plot, where the observations align more closely with the reference line. These findings support exploring semi-log and log-log regression models.


## Model Development & Specifications

Based on the exploratory findings, multiple regression models were developed
to estimate customer demand. Linear, semi-log, and log-log specifications
were evaluated, with additional variables gradually introduced to account
for promotional activity, seasonality, store-level differences,
psychological pricing, and potential time trends.

**Regression Types**

| Regression Type | Dependent Variable | Price Variable | Interpretation |
|---|---|---|---|
| Linear | Sales Volume | Price | Absolute change in sales volume associated with a change in retail price |
| Semi-Log | Log(Sales Volume) | Price | Percentage change in sales volume associated with an absolute change in retail price |
| Log-Log | Log(Sales Volume) | Log(Price) | Percentage change in sales volume associated with a percentage change in retail price |

**Variable Definitions**

| Variable | Type | Description & Purpose |
|---|---|---|
| Quant | Continuous | Weekly sales volume in ounces (dependent variable) |
| Price | Continuous | Retail price per bottle; captures price sensitivity |
| Deal | Binary | Promotional activity (1 = Yes, 0 = No); accounts for historical promotional conditions |
| Season | Categorical | Seasonal period (1–4); accounts for seasonal differences in demand |
| store | Categorical | Store identifier; accounts for differences in demand across 15 locations |
| End9 | Binary | Price ending in 9 (1 = Yes, 0 = No); examines potential psychological pricing effects |
| Week | Discrete | Weekly observation period; captures potential trends in demand over time |

*Table 3. Regression Model Specifications*

| Model | Regression Type | Price | Deal | Season | Store | End9 | Week |
|---|---|---|---|---|---|---|---|
| M1 | Linear | ✓ | ✓ | — | — | — | — |
| M2 | Log-Log | Log | ✓ | — | — | — | — |
| M3 | Semi-Log | ✓ | ✓ | — | — | — | — |
| M4 | Log-Log | Log | ✓ | ✓ | — | — | — |
| M5 | Semi-Log | ✓ | ✓ | ✓ | — | — | — |
| M6 | Log-Log | Log | ✓ | ✓ | ✓ | — | — |
| M7 | Semi-Log | ✓ | ✓ | ✓ | ✓ | — | — |
| M8 | Log-Log | Log | ✓ | ✓ | ✓ | ✓ | — |
| M9 | Semi-Log | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| M10 | Semi-Log | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

*✓ = Variable included; Log = Log-transformed variable; — = Variable excluded.*

### Regression Types

### Variable Definitions

### Regression Model Specifications

## Model Evaluation

### Training & Testing Methodology

### Evaluation Metrics
- Adjusted R²
- BIC
- RMSE
- MAE

### Smearing Adjustment

## Regression Diagnostics

### Residual Analysis

### Model Assumptions

## Price & Profit Optimization Methodology

### Simulation Assumptions

### Demand Prediction

### Revenue Calculation

### Contribution Profit Calculation

### Optimal Price Selection
