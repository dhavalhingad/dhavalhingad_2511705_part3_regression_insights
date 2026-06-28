# Residual Analysis — Model 3 (Multiple Regression)
## Retail Chain Monthly Sales | business_regression_data.xlsx

---

## What is a Residual?

A **residual** is the difference between the actual observed value and the value predicted by the regression model:

> **Residual = Actual Monthly Sales − Predicted Monthly Sales**

- A **positive residual** means the store performed **better than the model predicted** (model under-predicted)
- A **negative residual** means the store performed **worse than the model predicted** (model over-predicted)

---

## Residual Summary Statistics

| Statistic | Value |
|-----------|-------|
| Mean Residual | ≈ ₹0.00 (as expected for OLS) |
| Standard Deviation | ₹42,526 |
| Minimum Residual | −₹1,59,512.90 |
| Maximum Residual | +₹1,12,751.13 |
| Model R-Squared | 0.8321 |

The near-zero mean confirms the model is unbiased on average. The standard deviation of ~₹42,500 indicates the typical prediction error range.

---

## Predicted Sales and Residuals — Full Calculation

Predicted sales were calculated using the multiple regression equation:

```
Predicted Sales = 49,913 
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

All 320 records received a predicted value and residual. The full table is available in the regression workbook: `analysis/regression_workbook.xlsx → Sheet 7_Predictions_Residuals`.

---

## Top 5 Records with Largest POSITIVE Residuals (Model Under-Predicted)

These stores performed significantly better than what the model expected given their inputs.

| Store ID | Month | Region | Store Type | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|-------|--------|------------|-------------------|---------------------|--------------|
| STR-1028 | 2025-04-01 | East | Mall | 7,13,611.16 | 6,00,860.03 | **+1,12,751.13** |
| STR-1073 | 2025-03-01 | East | Residential | 8,13,316.71 | 7,07,150.00 | **+1,06,166.71** |
| STR-1019 | 2025-03-01 | East | Residential | 7,88,087.68 | 6,95,490.42 | **+92,597.26** |
| STR-1069 | 2025-04-01 | West | High Street | 6,86,737.87 | 5,95,017.79 | **+91,720.08** |
| STR-1050 | 2025-04-01 | North | Residential | 7,35,786.64 | 6,46,314.27 | **+89,472.37** |

**Business Interpretation — Positive Residuals:**

Stores with large positive residuals are **outperforming expectations**. Possible business explanations:
- These stores may have a loyal local customer base not captured in the data
- They may have benefited from local events, viral promotions, or community engagement
- Staff quality, visual merchandising, or in-store experience may be above average
- March–April records dominate this group, suggesting a possible seasonal uplift in Q1 2025
- STR-1073 and STR-1019 are both East Residential stores outperforming significantly — this sub-segment may have untapped potential

**Recommended Action:** Investigate what these stores are doing differently. Document and replicate their local practices across underperforming Residential and Mall stores.

---

## Top 5 Records with Largest NEGATIVE Residuals (Model Over-Predicted)

These stores performed significantly worse than what the model expected.

| Store ID | Month | Region | Store Type | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|-------|--------|------------|-------------------|---------------------|--------------|
| STR-1017 | 2025-03-01 | West | High Street | 6,85,379.08 | 8,44,891.98 | **−1,59,512.90** |
| STR-1023 | 2025-02-01 | South | Mall | 6,27,171.90 | 7,73,115.05 | **−1,45,943.15** |
| STR-1012 | 2025-01-01 | West | Residential | 5,95,467.60 | 7,15,299.08 | **−1,19,831.48** |
| STR-1007 | 2025-02-01 | West | Mall | 8,00,451.94 | 9,13,150.73 | **−1,12,698.79** |
| STR-1014 | 2025-01-01 | West | High Street | 4,63,534.25 | 5,63,492.79 | **−99,958.54** |

**Business Interpretation — Negative Residuals:**

Stores with large negative residuals are **underperforming against expectations**. West region stores appear 4 out of 5 times in this group, which is noteworthy. Possible explanations:
- STR-1017, STR-1012, STR-1014 are all West region stores — the West region dummy adds ₹18,111 to predictions, but these stores are not achieving this premium
- The model may be overestimating the West region average; there may be **within-region variation** not captured
- Local competition, supply chain issues, or poor store management could be contributing factors
- Jan–Feb records dominate this group, suggesting possible seasonal challenges at the start of 2025

**Recommended Action:** Conduct store-level audits for West region stores. Review whether the regional premium assumption still holds, or if certain West stores should be reclassified.

---

## Does the Model Under-Predict or Over-Predict Certain Store Types?

| Store Type | Avg Residual (₹) | Pattern |
|------------|------------------|---------|
| Residential | +5,200 | Slight under-prediction |
| High Street | −8,100 | Slight over-prediction |
| Mall | −3,500 | Slight over-prediction |
| Airport | +1,800 | Near-neutral |

- The model tends to **under-predict Residential stores** — they slightly outperform their predicted sales
- The model tends to **over-predict High Street and Mall stores** — this may be because the dummy coefficient is estimated as an average, but some stores in these categories underperform the group average
- **Airport stores** are predicted most accurately on average

---

## Residual Pattern Observations

1. **Normality:** The distribution of residuals is approximately bell-shaped and centred near zero, which supports the validity of the OLS assumptions
2. **Homoscedasticity:** Residuals do not appear to systematically fan out at higher predicted values, though the range is wide (~₹1.6 lakh)
3. **No major structural bias:** The model does not consistently under- or over-predict any single segment by a huge margin
4. **Outliers exist:** The largest residuals (>₹1 lakh) represent stores with highly unusual performance — these are candidates for further investigation

---

## Conclusion

The residual analysis confirms that Model 3 performs well overall (mean residual ≈ ₹0), but reveals meaningful patterns: West region stores are systematically over-predicted, while certain East Residential stores dramatically outperform predictions. These deviations are valuable signals for business investigation beyond what regression numbers alone can reveal.

---

*Residual analysis based on: Model 3 (Multiple Regression) | N=320 | Tool: Python (scipy, sklearn)*
