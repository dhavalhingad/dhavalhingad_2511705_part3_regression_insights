# Part 3 — Regression-Based Business Insights & Model Interpretation
## Retail Chain Monthly Sales Analysis

---

## Assignment Information

| Item | Detail |
|------|--------|
| Assignment Part | Part 3 of 4 |
| Part Title | Regression-Based Business Insights & Model Interpretation |
| Repository Name Format | studentname_studentid_part3_regression_insights |
| Dataset | business_regression_data.xlsx |
| Tool Used | Python (pandas, scikit-learn, scipy, openpyxl, matplotlib) |
| Observations | 320 store-month records |

---

## Business Problem Summary

A retail chain wants to understand what factors are driving monthly sales performance across its stores. Leadership is considering actions such as increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions.

The objective is to use regression analysis to identify which factors are most strongly associated with monthly sales and to produce a data-backed business recommendation.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`
**Records:** 320 rows × 14 columns

| Column | Type | Description |
|--------|------|-------------|
| store_id | Categorical | Unique store identifier |
| month | Date | Month of record (Jan–Apr 2025) |
| region | Categorical | Store region: East, North, South, West |
| store_type | Categorical | Store format: Residential, High Street, Airport, Mall |
| marketing_spend | Numerical | Monthly marketing expenditure (₹) |
| footfall | Numerical | Monthly store visitors |
| avg_discount_pct | Numerical | Average discount percentage offered |
| staff_count | Numerical | Number of staff |
| inventory_availability_pct | Numerical | % of SKUs in stock |
| competitor_distance_km | Numerical | Distance to nearest competitor (km) — 6 missing values |
| holiday_flag | Binary | 1 if holiday month, else 0 |
| customer_rating | Numerical | Average customer satisfaction score — 8 missing values |
| monthly_sales | Numerical | **DEPENDENT VARIABLE** — monthly sales revenue (₹) |
| monthly_profit | Numerical | Monthly profit (not used as predictor) |

### Variable Classification

**Dependent Variable:** `monthly_sales`

**Independent Variables Used:**
- Numerical: `marketing_spend`, `footfall`, `avg_discount_pct`, `inventory_availability_pct`, `customer_rating`
- Dummy (from `region`): `region_North`, `region_South`, `region_West` (ref: East)
- Dummy (from `store_type`): `store_HighStreet`, `store_Airport`, `store_Mall` (ref: Residential)

**Variables Excluded from Regression:**
- `store_id` — identifier, not a predictor
- `month` — insufficient time range for meaningful temporal modelling
- `staff_count` — high collinearity with footfall observed
- `competitor_distance_km` — weak predictor (R²=0.011); 6 missing values imputed with median but excluded from final model
- `holiday_flag` — binary but insufficient variation in 4-month dataset
- `monthly_profit` — outcome variable, not a predictor of sales

---

## Data Cleaning

| Issue | Action Taken |
|-------|-------------|
| `competitor_distance_km` — 6 missing values | Imputed with column median |
| `customer_rating` — 8 missing values | Imputed with column median |
| No duplicate rows | Confirmed |
| No outliers removed | All values within plausible business ranges |

---

## Regression Approach

### Simple Regression Models
Two simple regression models were run to establish baseline relationships:

- **Model 1:** `monthly_sales ~ footfall` → R² = **0.7363**
- **Model 2:** `monthly_sales ~ marketing_spend` → R² = **0.1672**

### Dummy Variable Creation
Categorical variables were converted to dummy variables using the **reference category method** to avoid multicollinearity:

- `region`: Reference = **East** → created dummies for North, South, West
- `store_type`: Reference = **Residential** → created dummies for High Street, Airport, Mall

### Multiple Regression Model (Final)
**Model 3** includes 5 numerical predictors + 6 dummy variables:

```
monthly_sales ~ marketing_spend + footfall + avg_discount_pct + 
                inventory_availability_pct + customer_rating + 
                region_North + region_South + region_West + 
                store_HighStreet + store_Airport + store_Mall
```

**R² = 0.8321** — the model explains 83.2% of variation in monthly sales.

---

## Model Comparison Summary

| Model | Predictors | R-Squared | Significant Vars | Business Use |
|-------|-----------|-----------|-----------------|--------------|
| Model 1 (footfall) | 1 | 0.7363 | 1/1 | Moderate |
| Model 2 (marketing) | 1 | 0.1672 | 1/1 | Low |
| **Model 3 (Multiple) ★** | **11** | **0.8321** | **7/11** | **Very High** |

---

## Final Model Selected: Model 3

**Model 3 was selected** because it:
- Has the highest R-squared (83.2%)
- Includes categorical context (region, store type) not available in simpler models
- Provides actionable insights across multiple business levers
- 7 out of 11 predictors are statistically significant (p < 0.05)

### Model Equation
```
Monthly Sales = 49,913 
  + 1.20 × marketing_spend 
  + 34.00 × footfall 
  − 45,709 × avg_discount_pct 
  + 3,002 × inventory_availability_pct 
  + 13,627 × customer_rating 
  + 6,185 × region_North 
  + 18,685 × region_South 
  + 18,111 × region_West 
  + 18,093 × store_HighStreet 
  + 41,880 × store_Airport 
  + 29,086 × store_Mall
```

### Significant Predictors (p < 0.05)
- marketing_spend, footfall, inventory_availability_pct, customer_rating
- region_South, region_West
- store_HighStreet, store_Airport, store_Mall

### Non-Significant Variables
- avg_discount_pct (p = 0.211) — not reliable for decisions
- region_North (p = 0.380) — not distinguishable from East

---

## Business Recommendation

**Top 3 priorities based on regression evidence:**

1. **Increase footfall** — highest-impact lever (₹34 per additional visitor/month)
2. **Improve inventory availability** — ₹3,002 per 1% improvement; high-ROI operational fix
3. **Enhance customer experience** — ₹13,627 more in monthly sales per rating point improvement

**Store format priority:** Airport > Mall > High Street > Residential (based on dummy coefficients)

**Regional insight:** South and West stores outperform East; North difference is not statistically confirmed

Full recommendation in: `outputs/final_recommendation.md`

---

## Assumptions and Limitations

| Assumption / Limitation | Detail |
|--------------------------|--------|
| Linear relationships assumed | OLS assumes linear association between predictors and sales |
| Short time window | Data covers only Jan–Apr 2025 — seasonality not captured |
| Missing values imputed | competitor_distance_km and customer_rating filled with median |
| No causal claims | Regression shows association only; causation requires controlled experiments |
| avg_discount_pct | Non-significant in multiple regression; do not over-interpret |
| Within-region variation | Regional dummies represent averages; individual store variance is high |
| 16.8% unexplained | External factors (local economy, competition, staff quality) not captured |

---

## Screenshots Included

| Screenshot | Description |
|------------|-------------|
| `screenshots/simple_regression_output.png` | Scatter plot + stats table for Model 1 (footfall) |
| `screenshots/multiple_regression_output.png` | Actual vs Predicted plot + coefficient chart for Model 3 |
| `screenshots/residuals_preview.png` | 4-panel residual analysis (scatter, histogram, top/bottom residuals) |
| `screenshots/model_comparison_preview.png` | R-squared bar chart + comparison table across all 3 models |

---

## Repository Folder Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx        ← Original dataset (unchanged)
├── analysis/
│   ├── regression_workbook.xlsx             ← Full workbook with 8 sheets
│   ├── model_comparison.md                  ← Model comparison document
│   └── residual_analysis.md                 ← Residual analysis document
├── outputs/
│   ├── regression_summary.xlsx              ← Clean comparison table
│   ├── final_recommendation.md              ← Business recommendation
│   └── model_equations.md                   ← All equations + dummy explanations
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md                                ← This file
```

---

## Tools Used

- **Python 3.12** — data processing, regression analysis, workbook generation
- **pandas** — data loading and manipulation
- **scikit-learn** — linear regression
- **scipy** — OLS statistics (p-values, standard errors, t-statistics)
- **openpyxl** — Excel workbook creation and formatting
- **matplotlib** — screenshot/chart generation

---

*Part 3 | Business Analytics Capstone | Regression-Based Business Insights*
