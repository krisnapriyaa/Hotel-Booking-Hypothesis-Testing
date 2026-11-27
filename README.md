# 🏨 Hotel Booking Hypothesis Testing

## 📌 Project Overview

This project performs statistical hypothesis testing on the Hotel Booking Demand dataset to investigate whether the average daily rate (ADR) differs significantly between City Hotels and Resort Hotels.

The analysis uses Python and statistical techniques to identify differences between the two hotel categories and interpret their business significance.

## 🎯 Research Question

Does the average daily rate (ADR) differ significantly between City Hotels and Resort Hotels?

## 📊 Dataset

- **Dataset:** Hotel Booking Demand
- **Original Records:** 119,390
- **Original Features:** 32
- **City Hotel Records Analysed:** 45,149
- **Resort Hotel Records Analysed:** 28,270
- **Target Variable:** Average Daily Rate (ADR)

Cancelled bookings, missing ADR values, invalid values and zero or negative ADR values were excluded.

## 🧪 Hypothesis

**Null Hypothesis (H₀):**

There is no statistically significant difference in the average ADR between City Hotels and Resort Hotels.

**Alternative Hypothesis (H₁):**

There is a statistically significant difference in the average ADR between City Hotels and Resort Hotels.

**Significance Level:** α = 0.05

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Google Colab
- Statistical Hypothesis Testing

## 📈 Statistical Methodology

Welch's Independent Two-Sample T-Test was selected because the analysis compares the average of a continuous numerical variable across two independent groups.

The analysis includes:

1. Data loading and preprocessing.
2. Descriptive statistical analysis.
3. Normality testing using the Shapiro-Wilk test.
4. Equal variance testing using Levene's test.
5. Welch's Independent Two-Sample T-Test.
6. Confidence interval calculation.
7. Effect size calculation using Cohen's d.
8. Statistical and business interpretation.

## 📋 Key Findings

| Metric | City Hotel | Resort Hotel |
|---|---:|---:|
| Sample Size | 45,149 | 28,270 |
| Mean ADR | 108.27 | 92.93 |
| Median ADR | 100.20 | 74.00 |
| Standard Deviation | 37.60 | 58.33 |

### Hypothesis Test Results

| Metric | Result |
|---|---:|
| T-statistic | 39.384543 |
| Degrees of Freedom | 43,066.21 |
| P-value | < 0.001 |
| Mean Difference | 15.3387 |
| 95% Confidence Interval | [14.5753, 16.1020] |
| Cohen's d | 0.3285 |

## 🔍 Conclusion

The hypothesis test produced a p-value below the significance level of 0.05.

Therefore, the null hypothesis was rejected.

The results provide statistically significant evidence that average daily rates differ between City Hotels and Resort Hotels.

City Hotels recorded a higher average ADR of approximately 15.34 units compared with Resort Hotels.

Cohen's d of 0.3285 indicates a small-to-moderate standardized effect.

Although the difference is statistically significant, its practical business importance should also be evaluated using factors such as hotel operating costs, occupancy rates, customer demand and seasonal trends.

## 📁 Project Structure

```text
Hotel-Booking-Hypothesis-Testing/
│
├── README.md
├── hypothesis_testing_report.md
└── hypothesis_testing.ipynb
```

## 💡 Learning Outcomes

Through this project, I gained practical experience in:

- Formulating null and alternative hypotheses.
- Selecting appropriate statistical tests.
- Checking statistical assumptions.
- Performing hypothesis testing using SciPy.
- Interpreting p-values and confidence intervals.
- Understanding statistical versus practical significance.
- Communicating statistical findings in business-friendly language.

## 👩‍💻 Author

**K K Krisnapriyaa**

Information Technology Student  
Interests: Data Science | Data Analytics | Python | Machine Learning

---

⭐ This project was completed as part of a Data Science Internship learning milestone.

