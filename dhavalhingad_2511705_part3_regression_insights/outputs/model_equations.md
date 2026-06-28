# Model Equations — Regression Analysis
## Retail Chain Monthly Sales | business_regression_data.xlsx

---

## Dummy Variable Approach

### Why Dummy Variables?

Regression models can only use numerical inputs. Categorical variables like `region` and `store_type` contain business-relevant information but cannot be used directly. We convert them into binary (0/1) **dummy variables** — one for each category except the reference category.

### Reference Category Rule (Avoiding the Dummy Variable Trap)

If we created a dummy for every category, we would have **perfect multicollinearity** (the dummies would sum to exactly 1 for every row), making the regression mathematically unsolvable. To avoid this:

> **We omit one category per variable and use it as the reference (baseline) category.**

All coefficients for the other categories are then interpreted **relative to the reference**.

### Dummy Variables Created

#### Region (Reference Category: **East**)
| Variable Name | Meaning | Reference |
|---------------|---------|-----------|
| `region_North` | 1 if North, else 0 | East = 0,0,0 |
| `region_South` | 1 if South, else 0 | East = 0,0,0 |
| `region_West` | 1 if West, else 0 | East = 0,0,0 |

**East** is the reference region. When all three dummies are 0, the store is in the East region.

#### Store Type (Reference Category: **Residential**)
| Variable Name | Meaning | Reference |
|---------------|---------|-----------|
| `store_HighStreet` | 1 if High Street, else 0 | Residential = 0,0,0 |
| `store_Airport` | 1 if Airport, else 0 | Residential = 0,0,0 |
| `store_Mall` | 1 if Mall, else 0 | Residential = 0,0,0 |

**Residential** is the reference store type. When all three dummies are 0, the store is Residential.

---

## Model 1 — Simple Regression: Footfall

**Equation:**
```
Monthly Sales = 446,410.58 + (35.68 × Footfall)
```

**Coefficient Explanations:**

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | ₹4,46,410.58 | Theoretical baseline sales with zero visitors (not meaningful alone) |
| Footfall coefficient | ₹35.68 per visitor | For every 1 additional monthly visitor, expected sales increase by ₹35.68 |
| R-Squared | 0.7363 | 73.6% of sales variability explained by footfall |
| P-value (footfall) | < 0.0001 | Highly statistically significant |

**Business Language:** Footfall is the most powerful single predictor of sales. Driving more foot traffic — through location choice, promotions, or events — is directly associated with higher monthly revenue. A store with 5,000 more visitors per month would be expected to earn approximately ₹1,78,400 more in sales, all else being equal.

---

## Model 2 — Simple Regression: Marketing Spend

**Equation:**
```
Monthly Sales = 560,777.35 + (2.13 × Marketing Spend)
```

**Coefficient Explanations:**

| Term | Value | Meaning |
|------|-------|---------|
| Intercept | ₹5,60,777.35 | Baseline sales with zero marketing (not realistic) |
| Marketing coefficient | ₹2.13 per ₹1 spent | Each ₹1 of additional marketing is associated with ₹2.13 more in sales |
| R-Squared | 0.1672 | Only 16.7% of sales variability explained |
| P-value (marketing) | < 0.0001 | Statistically significant but weak standalone predictor |

**Business Language:** Marketing spend shows a positive association with sales, but the low R-squared indicates that marketing alone does not tell the full story. It likely works by driving footfall, which then drives sales — meaning the relationship is partially mediated. Leadership should not rely on marketing spend alone to forecast sales.

---

## Model 3 — Multiple Regression (FINAL MODEL)

**Full Equation:**
```
Monthly Sales = 49,912.80
  + (1.20 × marketing_spend)
  + (34.00 × footfall)
  + (−45,708.55 × avg_discount_pct)
  + (3,001.99 × inventory_availability_pct)
  + (13,627.39 × customer_rating)
  + (6,184.51 × region_North)
  + (18,685.41 × region_South)
  + (18,110.86 × region_West)
  + (18,092.55 × store_HighStreet)
  + (41,880.25 × store_Airport)
  + (29,086.17 × store_Mall)
```

**Coefficient Explanations (Business Language):**

| Variable | Coefficient | P-value | Significant? | Business Meaning |
|----------|-------------|---------|--------------|------------------|
| Intercept | ₹49,912.80 | 0.300 | No | Baseline (not meaningful in isolation) |
| marketing_spend | +₹1.20 | < 0.001 | **Yes** | Each ₹1 extra in marketing → ₹1.20 more in sales (after controlling for other factors) |
| footfall | +₹34.00 | < 0.001 | **Yes** | Each additional monthly visitor → ₹34 more in sales |
| avg_discount_pct | −₹45,708.55 | 0.211 | No | Discounting does not significantly change net sales revenue in this model; not reliable to act on |
| inventory_availability_pct | +₹3,001.99 | < 0.001 | **Yes** | Each 1% improvement in stock availability → ~₹3,002 more in sales |
| customer_rating | +₹13,627.39 | 0.005 | **Yes** | Each 1-point increase in rating → ~₹13,627 more in sales; reflects repeat visits and loyalty |
| region_North (vs East) | +₹6,184.51 | 0.380 | No | North vs East difference is not statistically reliable |
| region_South (vs East) | +₹18,685.41 | 0.009 | **Yes** | South stores earn ~₹18,685 more than East stores on average |
| region_West (vs East) | +₹18,110.86 | 0.004 | **Yes** | West stores earn ~₹18,111 more than East stores on average |
| store_HighStreet (vs Residential) | +₹18,092.55 | 0.003 | **Yes** | High Street stores earn ~₹18,093 more than Residential stores |
| store_Airport (vs Residential) | +₹41,880.25 | < 0.001 | **Yes** | Airport stores earn ~₹41,880 more than Residential stores — highest premium |
| store_Mall (vs Residential) | +₹29,086.17 | < 0.001 | **Yes** | Mall stores earn ~₹29,086 more than Residential stores |

**R-Squared: 0.8321** — The model explains **83.2%** of variation in monthly sales.

---

## Final Model Selected: Model 3

### Reason for Selection

| Criterion | Why Model 3 Wins |
|-----------|-----------------|
| Highest R-Squared (0.8321) | Explains 83.2% of sales variation — far superior to Models 1 and 2 |
| Multi-factor coverage | Captures marketing, footfall, inventory, satisfaction, and store context |
| Categorical context | Includes region and store type via dummy variables |
| Business decision support | Gives leadership actionable levers across multiple dimensions |
| Statistical rigor | 7 out of 11 predictors are statistically significant at p < 0.05 |

### Variables NOT to Over-Interpret
- **avg_discount_pct** (p = 0.211): Not significant in this model. Do not use this coefficient to guide discounting decisions
- **region_North** (p = 0.380): The North–East difference is not statistically reliable in this dataset
- The intercept (₹49,912.80) is not meaningful on its own — no store has zero values across all predictors

---

*Equations based on OLS regression | Dataset: business_regression_data.xlsx | N=320 | Tool: Python (scipy, sklearn)*
