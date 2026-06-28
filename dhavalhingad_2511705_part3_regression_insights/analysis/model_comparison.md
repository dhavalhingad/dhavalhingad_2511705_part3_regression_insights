# Model Comparison — Regression Analysis
## Retail Chain Monthly Sales | business_regression_data.xlsx

---

## Overview

Three regression models were developed to understand the drivers of `monthly_sales` across 320 store-month records. This document compares each model on statistical performance, variable significance, and business utility.

---

## Model Descriptions

### Model 1 — Simple Regression: footfall
| Item | Detail |
|------|--------|
| Model Name | Model 1: Simple OLS — Footfall |
| Dependent Variable | monthly_sales |
| Independent Variable | footfall |
| R-Squared | **0.7363** |
| Intercept | 446,410.58 |
| Coefficient (footfall) | 35.68 |
| P-value (footfall) | < 0.0001 |
| Significant Variables | footfall |
| Observations | 320 |

**Business Interpretation:**
Footfall (monthly store visitors) alone explains **73.6%** of the variation in monthly sales. For every additional visitor to the store, monthly sales increase by approximately ₹35.68. This is the strongest single predictor in the dataset. This model is useful for stores that want a quick, traffic-based sales estimate.

**Limitations:**
- Ignores marketing investment, discounting, store type, region, and staffing
- Cannot support multi-factor business decisions
- No categorical context (store type, region) included

---

### Model 2 — Simple Regression: marketing_spend
| Item | Detail |
|------|--------|
| Model Name | Model 2: Simple OLS — Marketing Spend |
| Dependent Variable | monthly_sales |
| Independent Variable | marketing_spend |
| R-Squared | **0.1672** |
| Intercept | 560,777.35 |
| Coefficient (marketing_spend) | 2.13 |
| P-value (marketing_spend) | < 0.0001 |
| Significant Variables | marketing_spend |
| Observations | 320 |

**Business Interpretation:**
Marketing spend alone explains only **16.7%** of sales variability. While the relationship is statistically significant (p < 0.001), the low R-squared indicates that marketing spend by itself is a weak standalone predictor. Each ₹1 of additional marketing spend is associated with ₹2.13 in sales increase — suggesting positive returns, but the relationship is not strong enough in isolation to guide strategy.

**Limitations:**
- Marketing alone does not capture most of the sales variation
- Footfall (driven by marketing) likely mediates part of this relationship
- Without controlling for other factors, the coefficient may be upward biased

---

### Model 3 — Multiple Regression: All Key Predictors (FINAL MODEL)
| Item | Detail |
|------|--------|
| Model Name | Model 3: Multiple OLS — Final Model ★ |
| Dependent Variable | monthly_sales |
| Independent Variables | marketing_spend, footfall, avg_discount_pct, inventory_availability_pct, customer_rating + 6 dummy variables (3 region, 3 store type) |
| R-Squared | **0.8321** |
| Adj. R-Squared | ~0.827 |
| Intercept | 49,912.80 |
| Significant Variables | marketing_spend, footfall, inventory_availability_pct, customer_rating, region_South, region_West, store_HighStreet, store_Airport, store_Mall |
| Non-Significant | avg_discount_pct (p=0.21), region_North (p=0.38) |
| Observations | 320 |

**Business Interpretation:**
The multiple regression model explains **83.2%** of variation in monthly sales — a substantial improvement over either simple model. By including store type and regional dummies alongside numerical predictors, this model captures the structural differences between store formats and geographies. Airport stores show the highest premium (₹+41,880 vs Residential), and footfall remains the dominant driver.

**Limitations:**
- avg_discount_pct and region_North are not statistically significant at the 5% level in this model
- Regression shows association, not causation
- External factors (seasonality, local economy, competition) not fully captured

---

## Side-by-Side Comparison Table

| Metric | Model 1 (footfall) | Model 2 (marketing) | Model 3 (Multiple) ★ |
|--------|-------------------|---------------------|----------------------|
| R-Squared | 0.7363 | 0.1672 | **0.8321** |
| Adjusted R² | 0.7360 | 0.1669 | ~0.827 |
| % Variance Explained | 73.6% | 16.7% | **83.2%** |
| Significant Predictors | 1 / 1 | 1 / 1 | **7 / 11** |
| Captures Store Type | No | No | **Yes** |
| Captures Region | No | No | **Yes** |
| Business Usefulness | Moderate | Low | **Very High** |
| Decision Support | Partial | Limited | **Full** |
| Recommended | Partial | No | **YES ★** |

---

## Key Conclusions

1. **Model 3 is clearly superior** in both statistical fit (R² = 0.8321) and business utility.
2. **Footfall is the single most important driver** of monthly sales across all models.
3. **Marketing spend positively predicts sales** but requires other factors to tell the full story.
4. **Store type and region matter** — Airport stores outperform all others; South and West regions outperform East.
5. **avg_discount_pct and region_North** should not be over-interpreted as their coefficients are not statistically reliable.

---

*Analysis performed on: business_regression_data.xlsx | N=320 | Tool: Python (sklearn, scipy)*
