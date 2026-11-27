# Statistical Hypothesis Testing: Hotel Booking Demand

**Project:** Statistical Hypothesis Testing  
**Dataset:** Hotel Booking Demand Dataset  
**Tools:** Python, Pandas, NumPy, SciPy  
**Statistical Test:** Welch's Independent Two-Sample T-Test  
**Significance Level:** α = 0.05

## 1. Research Question

Does the average daily rate (ADR) differ significantly between City Hotels and Resort Hotels?

## 2. Dataset Description

The Hotel Booking Demand dataset contains 119,390 booking records and 32 columns.

For this analysis:
- Cancelled bookings were excluded.
- Missing and invalid ADR values were excluded.
- Bookings with ADR less than or equal to zero were excluded.

The final analysis included 73,419 records:
- City Hotel: 45,149 bookings
- Resort Hotel: 28,270 bookings

## 3. Hypotheses

**Null Hypothesis (H₀):** There is no statistically significant difference in the average ADR between City Hotels and Resort Hotels.

**Alternative Hypothesis (H₁):** There is a statistically significant difference in the average ADR between City Hotels and Resort Hotels.

## 4. Statistical Method

Welch's Independent Two-Sample T-Test was selected because:

- ADR is a continuous numerical variable.
- There are two independent hotel groups.
- The group variances are unequal.

Welch's t-test is appropriate because it does not require equal population variances.

## 5. Descriptive Statistics

| Metric | City Hotel | Resort Hotel |
|---|---:|---:|
| Sample size | 45,149 | 28,270 |
| Mean ADR | 108.2731 | 92.9345 |
| Median ADR | 100.20 | 74.00 |
| Standard deviation | 37.6005 | 58.3326 |

The City Hotel group has a higher average ADR than the Resort Hotel group.

## 6. Assumption Checks

**Normality:** Shapiro-Wilk tests were performed on random samples of 5,000 observations from each group.

- City Hotel p-value: 2.5917 × 10⁻⁴²
- Resort Hotel p-value: 1.4914 × 10⁻⁵⁴

Both p-values are below 0.05, indicating departures from normality.

**Equal variance:** Levene's test produced a statistic of 3026.6670 with p < 0.001.

Therefore, the equal-variance assumption is not satisfied.

Welch's t-test was retained because it accommodates unequal variances. Given the large sample sizes, it is reasonably robust to moderate non-normality. However, independence of observations remains an assumption and may be affected by repeated bookings at the same hotels.

## 7. Hypothesis Test Results

Welch's Independent Two-Sample T-Test produced:

- T-statistic: 39.384543
- Degrees of freedom: 43,066.21
- P-value: p < 0.001
- Mean difference (City − Resort): 15.3387
- 95% Confidence Interval: [14.5753, 16.1020]
- Cohen's d: 0.3285

## 8. Statistical Interpretation

The significance level was set at α = 0.05.

Since the p-value is below 0.001 and therefore below 0.05, the null hypothesis is rejected.

There is statistically significant evidence that the average ADR differs between City Hotels and Resort Hotels.

The positive mean difference indicates that City Hotels have a higher average ADR by approximately 15.34 units in this dataset.

The 95% confidence interval suggests that the population mean difference is plausibly between approximately 14.58 and 16.10 units, subject to the test assumptions.

## 9. Statistical vs. Practical Significance

Although the result is statistically significant, statistical significance does not automatically imply major business importance.

Cohen's d of approximately 0.329 indicates a small-to-moderate standardized effect.

The observed difference of approximately 15.34 ADR units could be relevant to hotel pricing decisions. However, management should also consider operating costs, seasonality, customer demand, occupancy rates and profitability.

Further analysis would be needed before making business decisions based on this result.

## 10. Conclusion

This study investigated whether average daily hotel rates differ between City Hotels and Resort Hotels using real-world booking data.

Welch's Independent Two-Sample T-Test identified a statistically significant difference between the two groups (t = 39.385, p < 0.001).

City Hotels demonstrated a higher average ADR than Resort Hotels in the analysed sample.

The findings demonstrate how statistical hypothesis testing can help transform observed differences into evidence-based conclusions. However, business decisions should also consider practical significance and the limitations of the dataset.

## 11. Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Google Colab
- Statistical hypothesis testing

**Project Outcome:** Successfully completed an independent two-sample hypothesis test, checked statistical assumptions, calculated effect size and confidence intervals, and interpreted the findings using a 5% significance level.
