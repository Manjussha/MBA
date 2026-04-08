# BUSINESS STATISTICS (62205) - COMPREHENSIVE EXAM STUDY GUIDE
## MBA 1st Semester BACKLOG
### Exam: April 27, 2026 | 2:00 PM - 5:00 PM | 3 Hours | 70 Marks

---

## EXAM PATTERN

| Section | Questions Given | Attempt | Marks Each | Total |
|---------|----------------|---------|------------|-------|
| A | 7 | 5 | 5 | 25 |
| B | 4 | 3 | 10 | 30 |
| C | 1 (compulsory) | 1 | 15 | 15 |
| **Total** | | | | **70** |

**Allowed:** Calculator, Statistical Tables (Z-table, Chi-Square table, F-table)

---

## PRIORITY RANKING (Appeared in BOTH 2024 and 2025)

1. Two-way ANOVA (ALWAYS Section C - 15 marks)
2. Index Numbers (Ideal Index, Time/Factor Reversal Tests) - 10 marks
3. Correlation and Regression - 10 marks
4. Decision Tree Analysis - 10 marks
5. Skewness (Karl Pearson + Bowley coefficients) - 5 marks
6. Trend Line by Least Squares - 5 marks
7. Asymmetric/Skewed Distribution - 5 marks
8. Importance of Statistics in Decision Making - 5 marks
9. Hypothesis Testing - 5 marks
10. Normal Distribution problems - 5 marks

---
---

# SECTION A TYPE QUESTIONS (5 Marks Each)

---

## Q1. ASYMMETRIC / SKEWED DISTRIBUTION (Repeated BOTH years - 5 marks)

### What is Skewness?
Skewness refers to the lack of symmetry in a frequency distribution. When a distribution is not symmetric about its central value, it is called a skewed or asymmetric distribution.

### Types of Skewness

**1. Positive Skewness (Right Skewed):**
- The tail extends more to the RIGHT
- Mean > Median > Mode
- The bulk of values are concentrated on the left
- Example: Income distribution in a developing country

```
        |
   *    |
  * *   |
 *   *  |
*     *  *  *
-----------------
Mode Median Mean
```

**2. Negative Skewness (Left Skewed):**
- The tail extends more to the LEFT
- Mean < Median < Mode
- The bulk of values are concentrated on the right
- Example: Age at retirement

```
              |
              |  *
              | * *
              |*   *
   *  *  *   *     *
-----------------
Mean Median Mode
```

**3. Zero Skewness (Symmetric):**
- The distribution is perfectly symmetric
- Mean = Median = Mode
- Example: Normal distribution (bell curve)

### How to Detect Skewness
- If Mean = Median = Mode --> Symmetric
- If Mean > Mode --> Positive skewness
- If Mean < Mode --> Negative skewness
- Karl Pearson's coefficient: Sk = 3(Mean - Median) / Standard Deviation
- Bowley's coefficient: Sk = (Q3 + Q1 - 2*Q2) / (Q3 - Q1)

### Importance of Studying Skewness
1. Helps in understanding the nature of variation in data
2. Helps in selecting appropriate statistical methods
3. Useful in quality control and business forecasting
4. Assists in comparing two or more distributions
5. Important for risk assessment in finance

---

## Q2. KARL PEARSON'S COEFFICIENT OF SKEWNESS (2025 - 5 marks)

### Formula

**First Formula (using Mode):**
```
Sk(P) = (Mean - Mode) / Standard Deviation
```

**Second Formula (using Median) -- more commonly used:**
```
Sk(P) = 3(Mean - Median) / Standard Deviation
```

**Range:** -3 to +3 (practically between -1 and +1)

### Interpretation
- Sk = 0 --> Symmetric distribution
- Sk > 0 --> Positive skewness
- Sk < 0 --> Negative skewness
- The larger the absolute value, the greater the skewness

### NUMERICAL EXAMPLE

**Problem:** The following data gives the marks of 6 students:
10, 15, 20, 25, 30, 35

**Step 1: Calculate Mean**
```
Mean = (10 + 15 + 20 + 25 + 30 + 35) / 6
Mean = 135 / 6 = 22.5
```

**Step 2: Calculate Median**
```
Arrange in order: 10, 15, 20, 25, 30, 35
n = 6 (even)
Median = (3rd value + 4th value) / 2
Median = (20 + 25) / 2 = 22.5
```

**Step 3: Calculate Standard Deviation**
```
x       (x - Mean)     (x - Mean)^2
10      -12.5          156.25
15      -7.5           56.25
20      -2.5           6.25
25       2.5           6.25
30       7.5           56.25
35      12.5           156.25
                       ----------
                Sum =  437.50

Variance = 437.50 / 6 = 72.917
SD = sqrt(72.917) = 8.54
```

**Step 4: Calculate Skewness**
```
Sk(P) = 3(Mean - Median) / SD
Sk(P) = 3(22.5 - 22.5) / 8.54
Sk(P) = 0 / 8.54
Sk(P) = 0
```

**Conclusion:** The distribution is perfectly symmetric (Sk = 0).

### ANOTHER EXAMPLE (with actual skewness)

**Problem:** For a distribution: Mean = 45, Median = 40, SD = 10. Find Karl Pearson's coefficient of skewness.

```
Sk(P) = 3(Mean - Median) / SD
Sk(P) = 3(45 - 40) / 10
Sk(P) = 3(5) / 10
Sk(P) = 15 / 10
Sk(P) = 1.5
```

**Conclusion:** The distribution is positively skewed (Sk = 1.5 > 0). The tail extends to the right.

---

## Q3. BOWLEY'S COEFFICIENT OF SKEWNESS (2024 - 5 marks)

### Formula
```
Sk(B) = (Q3 + Q1 - 2*Q2) / (Q3 - Q1)
```

Where:
- Q1 = First Quartile (25th percentile)
- Q2 = Second Quartile = Median (50th percentile)
- Q3 = Third Quartile (75th percentile)

**Range:** -1 to +1

### Interpretation
- Sk(B) = 0 --> Symmetric
- Sk(B) > 0 --> Positive skewness
- Sk(B) < 0 --> Negative skewness

### NUMERICAL EXAMPLE

**Problem:** Find Bowley's coefficient of skewness for the data:
12, 18, 20, 23, 25, 28, 30, 32, 35, 38, 40

**Step 1: Data is already arranged in ascending order. n = 11**

**Step 2: Find Q1**
```
Q1 = Value at (n+1)/4 th position
Q1 = Value at (11+1)/4 = 3rd position
Q1 = 20
```

**Step 3: Find Q2 (Median)**
```
Q2 = Value at (n+1)/2 th position
Q2 = Value at (11+1)/2 = 6th position
Q2 = 28
```

**Step 4: Find Q3**
```
Q3 = Value at 3(n+1)/4 th position
Q3 = Value at 3(11+1)/4 = 9th position
Q3 = 35
```

**Step 5: Calculate Bowley's Coefficient**
```
Sk(B) = (Q3 + Q1 - 2*Q2) / (Q3 - Q1)
Sk(B) = (35 + 20 - 2*28) / (35 - 20)
Sk(B) = (55 - 56) / 15
Sk(B) = -1 / 15
Sk(B) = -0.067
```

**Conclusion:** The distribution is slightly negatively skewed (Sk = -0.067 < 0).

---

## Q4. TREND LINE BY LEAST SQUARES METHOD (Repeated BOTH years - 5 marks)

### Concept
The least squares method fits a straight line Y = a + bX to time series data such that the sum of squared deviations of actual values from the trend values is minimized.

### Formulas

**The trend line equation is: Y = a + bX**

**Normal Equations:**
```
Sum(Y) = na + b*Sum(X)
Sum(XY) = a*Sum(X) + b*Sum(X^2)
```

**Shortcut Method (when Sum(X) = 0, i.e., origin at middle year):**
```
a = Sum(Y) / n
b = Sum(XY) / Sum(X^2)
```

**To make Sum(X) = 0:**
- For ODD number of years: code middle year as 0, others as -3,-2,-1,0,1,2,3...
- For EVEN number of years: code as ...-5,-3,-1,1,3,5...

### NUMERICAL EXAMPLE

**Problem:** Fit a trend line by least squares method for the following data:

| Year | 2018 | 2019 | 2020 | 2021 | 2022 |
|------|------|------|------|------|------|
| Sales (Y) | 50 | 55 | 65 | 70 | 80 |

**Step 1: Since n = 5 (odd), code the middle year (2020) as 0**

| Year | Y | X | XY | X^2 |
|------|---|---|-----|-----|
| 2018 | 50 | -2 | -100 | 4 |
| 2019 | 55 | -1 | -55 | 1 |
| 2020 | 65 | 0 | 0 | 0 |
| 2021 | 70 | 1 | 70 | 1 |
| 2022 | 80 | 2 | 160 | 4 |
| **Total** | **320** | **0** | **75** | **10** |

**Step 2: Since Sum(X) = 0, use shortcut formulas**
```
a = Sum(Y) / n = 320 / 5 = 64
b = Sum(XY) / Sum(X^2) = 75 / 10 = 7.5
```

**Step 3: The trend equation is:**
```
Y = 64 + 7.5X    (Origin: 2020, Unit of X: 1 year)
```

**Step 4: Estimate trend values**
```
2018: Y = 64 + 7.5(-2) = 64 - 15 = 49
2019: Y = 64 + 7.5(-1) = 64 - 7.5 = 56.5
2020: Y = 64 + 7.5(0) = 64
2021: Y = 64 + 7.5(1) = 64 + 7.5 = 71.5
2022: Y = 64 + 7.5(2) = 64 + 15 = 79
```

**Step 5: Forecast for 2023 (X = 3):**
```
Y(2023) = 64 + 7.5(3) = 64 + 22.5 = 86.5
```

**Interpretation:** Sales are increasing at the rate of 7.5 units per year. The estimated sales for 2023 is 86.5 units.

---

## Q5. IMPORTANCE OF STATISTICS IN BUSINESS DECISION MAKING (Repeated BOTH years - 5 marks)

Statistics plays a vital role in modern business management. Its importance can be discussed as follows:

**1. Planning and Forecasting:**
- Statistical methods like trend analysis, regression, and time series help businesses forecast demand, sales, and market trends
- Enables proactive decision making rather than reactive

**2. Quality Control:**
- Statistical Process Control (SPC) uses control charts to monitor production quality
- Acceptance sampling helps in deciding whether to accept or reject a batch

**3. Marketing Research:**
- Surveys, sampling techniques, and hypothesis testing help understand consumer behavior
- Helps in market segmentation and targeting

**4. Financial Analysis:**
- Probability theory helps in risk assessment
- Portfolio analysis uses correlation and standard deviation
- Index numbers track price changes and inflation

**5. Human Resource Management:**
- Statistical tools help in performance appraisal, salary surveys, and workforce planning
- ANOVA is used to compare performance across groups

**6. Production Management:**
- Linear programming, inventory models, and queuing theory optimize operations
- Decision trees help in make-or-buy decisions

**7. Reducing Uncertainty:**
- Probability distributions help quantify risk
- Confidence intervals provide range estimates rather than point estimates
- Hypothesis testing validates assumptions

**8. Comparison and Benchmarking:**
- Statistical measures allow comparison between different time periods, products, or competitors
- Index numbers enable comparison of price levels over time

**9. Policy Making:**
- Government and corporate policies are framed based on statistical data
- Economic indicators (GDP, inflation, unemployment) are all statistical measures

**10. Presentation of Data:**
- Charts, graphs, and tables make complex data understandable
- Measures of central tendency summarize large datasets

---

## Q6. HYPOTHESIS TESTING - CONCEPTS (Repeated BOTH years - 5 marks)

### What is a Hypothesis?
A hypothesis is a tentative statement or assumption about a population parameter that is subject to verification through sample data.

### Types of Hypotheses

**1. Null Hypothesis (H0):**
- The hypothesis of "no difference" or "no effect"
- It is the hypothesis that is tested
- Example: H0: mu = 50 (population mean is 50)

**2. Alternative Hypothesis (H1 or Ha):**
- The hypothesis that contradicts the null hypothesis
- It is accepted when H0 is rejected
- Example: H1: mu != 50 (two-tailed), or H1: mu > 50 (right-tailed), or H1: mu < 50 (left-tailed)

### Type I and Type II Errors

| | H0 is TRUE | H0 is FALSE |
|---|---|---|
| **Reject H0** | Type I Error (alpha) | Correct Decision (Power) |
| **Accept H0** | Correct Decision | Type II Error (beta) |

**Type I Error (alpha):** Rejecting H0 when it is actually true.
- Also called "Producer's Risk" or "False Positive"
- Probability = alpha (significance level, usually 0.05 or 0.01)
- Example: Convicting an innocent person

**Type II Error (beta):** Accepting H0 when it is actually false.
- Also called "Consumer's Risk" or "False Negative"
- Probability = beta
- Example: Acquitting a guilty person

**Power of the Test = 1 - beta** (probability of correctly rejecting a false H0)

### Key Terms

**Level of Significance (alpha):**
- Maximum probability of Type I error we are willing to accept
- Common values: 0.05 (5%) and 0.01 (1%)

**Critical Region (Rejection Region):**
- The range of values for which H0 is rejected

**One-tailed vs Two-tailed Test:**
- One-tailed: Tests in one direction (H1: mu > 50 or mu < 50)
- Two-tailed: Tests in both directions (H1: mu != 50)

**p-value:**
- Probability of obtaining results as extreme as observed, assuming H0 is true
- If p-value < alpha, reject H0

### Steps in Hypothesis Testing
1. State H0 and H1
2. Choose significance level (alpha)
3. Select the appropriate test statistic (Z, t, F, chi-square)
4. Calculate the test statistic from sample data
5. Determine the critical value from tables
6. Compare test statistic with critical value
7. Make decision: Reject or Fail to Reject H0
8. State conclusion in context

---

## Q7. NORMAL DISTRIBUTION (Repeated BOTH years - 5 marks)

### Properties of Normal Distribution
1. The curve is bell-shaped and symmetric about the mean
2. Mean = Median = Mode
3. Total area under the curve = 1
4. The curve extends from -infinity to +infinity (never touches X-axis)
5. It is defined by two parameters: mean (mu) and standard deviation (sigma)
6. About 68.27% of data lies within mu +/- 1*sigma
7. About 95.45% of data lies within mu +/- 2*sigma
8. About 99.73% of data lies within mu +/- 3*sigma

### Standard Normal Variable (Z)
```
Z = (X - mu) / sigma
```
Where: X = given value, mu = population mean, sigma = population SD

### NUMERICAL EXAMPLE

**Problem:** The marks of students in an exam are normally distributed with mean = 60 and SD = 10. Find:
(a) Probability that a student scores more than 75
(b) Probability that a student scores between 50 and 70

**Solution:**

**(a) P(X > 75)**
```
Z = (X - mu) / sigma = (75 - 60) / 10 = 1.5

P(X > 75) = P(Z > 1.5)
           = 0.5 - P(0 < Z < 1.5)
           = 0.5 - 0.4332    [from Z-table: Z=1.5 gives area 0.4332]
           = 0.0668

Answer: 6.68% of students score more than 75
```

**(b) P(50 < X < 70)**
```
Z1 = (50 - 60) / 10 = -1.0
Z2 = (70 - 60) / 10 = 1.0

P(50 < X < 70) = P(-1.0 < Z < 1.0)
                = P(0 < Z < 1.0) + P(0 < Z < 1.0)    [by symmetry]
                = 0.3413 + 0.3413    [from Z-table: Z=1.0 gives 0.3413]
                = 0.6826

Answer: 68.26% of students score between 50 and 70
```

---

## Q8. PARAMETRIC VS NON-PARAMETRIC TESTS (5 marks)

| Feature | Parametric Tests | Non-Parametric Tests |
|---------|-----------------|---------------------|
| **Assumption** | Assumes specific distribution (usually normal) | No assumption about distribution (distribution-free) |
| **Data Type** | Requires interval/ratio scale data | Works with nominal/ordinal data |
| **Sample Size** | Works best with larger samples | Can work with small samples |
| **Power** | More powerful (if assumptions are met) | Less powerful |
| **Central Tendency** | Tests based on mean | Tests based on median or ranks |
| **Examples** | Z-test, t-test, ANOVA, F-test | Chi-square, Mann-Whitney U, Kruskal-Wallis, Sign test, Wilcoxon test |
| **Population Parameters** | Tests about specific population parameters | Tests about general differences |
| **Computation** | More complex | Simpler calculations |

### When to Use Non-Parametric Tests:
1. When data is not normally distributed
2. When sample size is very small
3. When data is measured on nominal or ordinal scale
4. When population parameters are unknown
5. When outliers are present in the data

---

## Q9. BUSINESS FORECASTING (5 marks)

### Definition
Business forecasting is the process of estimating future business conditions based on past and present data using statistical techniques.

### Methods of Business Forecasting

**1. Qualitative Methods:**
- Expert opinion / Delphi method
- Market survey
- Sales force composite
- Executive judgment

**2. Quantitative Methods:**

**(a) Time Series Methods:**
- Moving Average Method
- Exponential Smoothing
- Trend Projection (Least Squares)

**(b) Causal Methods:**
- Regression Analysis
- Econometric Models
- Input-Output Analysis

### Components of Time Series
1. **Trend (T):** Long-term increase or decrease
2. **Seasonal Variation (S):** Regular fluctuations within a year
3. **Cyclical Variation (C):** Long-term wave-like fluctuations (business cycles)
4. **Irregular Variation (I):** Random, unpredictable fluctuations

### Models:
- **Additive Model:** Y = T + S + C + I
- **Multiplicative Model:** Y = T x S x C x I

### Importance of Business Forecasting
1. Helps in planning production and inventory
2. Aids in financial budgeting
3. Supports manpower planning
4. Reduces uncertainty in decision making
5. Helps in setting sales targets

---

## Q10. PROBABILITY - KEY CONCEPTS (5 marks)

### Definitions

**Classical Probability:**
```
P(A) = Number of favorable outcomes / Total number of equally likely outcomes
```

**Statistical (Relative Frequency) Probability:**
```
P(A) = Number of times A occurred / Total number of trials (as n approaches infinity)
```

### Key Rules

**Addition Rule:**
```
P(A or B) = P(A) + P(B) - P(A and B)
For mutually exclusive events: P(A or B) = P(A) + P(B)
```

**Multiplication Rule:**
```
P(A and B) = P(A) * P(B|A)
For independent events: P(A and B) = P(A) * P(B)
```

**Conditional Probability:**
```
P(A|B) = P(A and B) / P(B)
```

**Bayes' Theorem:**
```
P(A|B) = [P(B|A) * P(A)] / P(B)
```

### Key Properties
- 0 <= P(A) <= 1
- P(S) = 1 (sample space)
- P(A') = 1 - P(A) (complement)

---
---

# SECTION B TYPE QUESTIONS (10 Marks Each)

---

## Q11. INDEX NUMBERS - IDEAL INDEX, TIME REVERSAL & FACTOR REVERSAL TESTS (Repeated BOTH years - 10 marks)

### What are Index Numbers?
Index numbers are statistical measures that show changes in a variable or group of variables over time, space, or other characteristics. They are expressed as percentages with reference to a base period.

### Types of Index Number Formulas

**1. Laspeyres Index (Base Year Quantity Weights):**
```
P01(L) = [Sum(p1*q0) / Sum(p0*q0)] x 100
```

**2. Paasche Index (Current Year Quantity Weights):**
```
P01(P) = [Sum(p1*q1) / Sum(p0*q1)] x 100
```

**3. Fisher's Ideal Index Number:**
```
P01(F) = sqrt[ P01(L) x P01(P) ]
P01(F) = sqrt{ [Sum(p1*q0)/Sum(p0*q0)] x [Sum(p1*q1)/Sum(p0*q1)] } x 100
```

**Why Fisher's Index is called "Ideal":**
1. It is the geometric mean of Laspeyres and Paasche indices
2. It satisfies BOTH the Time Reversal Test and the Factor Reversal Test
3. It is free from bias (Laspeyres has upward bias, Paasche has downward bias)

### TIME REVERSAL TEST

**Concept:** If we interchange the base year and current year, the product of the two index numbers should equal 1 (or 100 if expressed in percentages).

```
P01 x P10 = 1    (or P01 x P10 = 100 x 100 = 10000 when in %)
```

**Proof for Fisher's Index:**
```
P01(F) = sqrt{ [Sum(p1*q0)/Sum(p0*q0)] x [Sum(p1*q1)/Sum(p0*q1)] }

P10(F) = sqrt{ [Sum(p0*q1)/Sum(p1*q1)] x [Sum(p0*q0)/Sum(p1*q0)] }

P01(F) x P10(F) = sqrt{ [Sum(p1*q0)/Sum(p0*q0)] x [Sum(p1*q1)/Sum(p0*q1)] 
                        x [Sum(p0*q1)/Sum(p1*q1)] x [Sum(p0*q0)/Sum(p1*q0)] }

               = sqrt{ 1 x 1 }  = sqrt(1) = 1
```

Hence, Fisher's Index satisfies the Time Reversal Test.

### FACTOR REVERSAL TEST

**Concept:** If we interchange prices and quantities in the index formula, the product of the price index and quantity index should equal the value ratio.

```
P01 x Q01 = Sum(p1*q1) / Sum(p0*q0)    (Value Index)
```

Fisher's Index is the ONLY index that satisfies this test.

### NUMERICAL EXAMPLE

**Problem:** Compute Fisher's Ideal Index Number and verify that it satisfies the Time Reversal Test and Factor Reversal Test.

| Commodity | Base Year (p0) | Base Year (q0) | Current Year (p1) | Current Year (q1) |
|-----------|------|------|------|------|
| A | 4 | 10 | 6 | 12 |
| B | 6 | 15 | 7 | 20 |
| C | 8 | 5 | 10 | 8 |
| D | 10 | 8 | 12 | 10 |

**Step 1: Compute required sums**

| Commodity | p0*q0 | p1*q0 | p0*q1 | p1*q1 |
|-----------|-------|-------|-------|-------|
| A | 4x10=40 | 6x10=60 | 4x12=48 | 6x12=72 |
| B | 6x15=90 | 7x15=105 | 6x20=120 | 7x20=140 |
| C | 8x5=40 | 10x5=50 | 8x8=64 | 10x8=80 |
| D | 10x8=80 | 12x8=96 | 10x10=100 | 12x10=120 |
| **Sum** | **250** | **311** | **332** | **412** |

**Step 2: Calculate Laspeyres Index**
```
P01(L) = [Sum(p1*q0) / Sum(p0*q0)] x 100
       = (311 / 250) x 100
       = 124.40
```

**Step 3: Calculate Paasche Index**
```
P01(P) = [Sum(p1*q1) / Sum(p0*q1)] x 100
       = (412 / 332) x 100
       = 124.10
```

**Step 4: Calculate Fisher's Ideal Index**
```
P01(F) = sqrt(124.40 x 124.10)
       = sqrt(15434.04)
       = 124.25
```

**Step 5: Verify Time Reversal Test**

For P10, interchange base and current years:
```
P10(L) = [Sum(p0*q1) / Sum(p1*q1)] x 100 = (332/412) x 100 = 80.58
P10(P) = [Sum(p0*q0) / Sum(p1*q0)] x 100 = (250/311) x 100 = 80.39

P10(F) = sqrt(80.58 x 80.39) = sqrt(6478.22) = 80.49

Check: P01(F) x P10(F) = 124.25 x 80.49 = 10000.86 (approx 10000)
```
Hence, **Time Reversal Test is satisfied** (the small deviation is due to rounding).

**Step 6: Verify Factor Reversal Test**

Quantity Index (interchange p and q):
```
Q01(L) = [Sum(q1*p0) / Sum(q0*p0)] x 100 = (332/250) x 100 = 132.80
Q01(P) = [Sum(q1*p1) / Sum(q0*p1)] x 100 = (412/311) x 100 = 132.48

Q01(F) = sqrt(132.80 x 132.48) = sqrt(17593.34) = 132.64

Value Ratio = [Sum(p1*q1) / Sum(p0*q0)] x 100 = (412/250) x 100 = 164.80

Check: P01(F) x Q01(F) / 100 = 124.25 x 132.64 / 100 = 164.81 (approx 164.80)
```
Hence, **Factor Reversal Test is satisfied.**

---

## Q12. CORRELATION AND REGRESSION (Repeated BOTH years - 10 marks)

### PART A: KARL PEARSON'S CORRELATION COEFFICIENT

### Formula
```
r = [n*Sum(XY) - Sum(X)*Sum(Y)] / sqrt{[n*Sum(X^2) - (Sum(X))^2] * [n*Sum(Y^2) - (Sum(Y))^2]}
```

**Range:** -1 <= r <= +1

### Interpretation
- r = +1 --> Perfect positive correlation
- r = -1 --> Perfect negative correlation
- r = 0 --> No correlation
- 0 < r < 0.5 --> Low positive correlation
- 0.5 < r < 0.8 --> Moderate positive correlation
- 0.8 < r < 1 --> High positive correlation

### NUMERICAL EXAMPLE

**Problem:** Calculate Karl Pearson's correlation coefficient:

| X (Advertising) | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|
| Y (Sales) | 5 | 9 | 13 | 16 | 22 |

**Step 1: Prepare the computation table**

| X | Y | XY | X^2 | Y^2 |
|---|---|-----|-----|-----|
| 2 | 5 | 10 | 4 | 25 |
| 4 | 9 | 36 | 16 | 81 |
| 6 | 13 | 78 | 36 | 169 |
| 8 | 16 | 128 | 64 | 256 |
| 10 | 22 | 220 | 100 | 484 |
| **30** | **65** | **472** | **220** | **1015** |

n = 5

**Step 2: Apply formula**
```
r = [n*Sum(XY) - Sum(X)*Sum(Y)] / sqrt{[n*Sum(X^2) - (Sum(X))^2] * [n*Sum(Y^2) - (Sum(Y))^2]}

Numerator = 5(472) - 30(65)
          = 2360 - 1950
          = 410

Denominator = sqrt{[5(220) - (30)^2] x [5(1015) - (65)^2]}
            = sqrt{[1100 - 900] x [5075 - 4225]}
            = sqrt{200 x 850}
            = sqrt{170000}
            = 412.31

r = 410 / 412.31
r = 0.9944
```

**Conclusion:** There is a very high positive correlation (r = 0.9944) between advertising expenditure and sales. As advertising increases, sales increase almost proportionally.

### PART B: REGRESSION ANALYSIS

### Regression Equations

**Regression of Y on X (used to estimate Y from X):**
```
Y - Y_bar = byx * (X - X_bar)

where byx = [n*Sum(XY) - Sum(X)*Sum(Y)] / [n*Sum(X^2) - (Sum(X))^2]
```

**Regression of X on Y (used to estimate X from Y):**
```
X - X_bar = bxy * (Y - Y_bar)

where bxy = [n*Sum(XY) - Sum(X)*Sum(Y)] / [n*Sum(Y^2) - (Sum(Y))^2]
```

### Key Relationships
```
r = sqrt(byx * bxy)
r^2 = byx * bxy    (coefficient of determination)
byx = r * (Sy/Sx)
bxy = r * (Sx/Sy)
```

### NUMERICAL EXAMPLE (continuing from above)

**Step 3: Calculate means**
```
X_bar = Sum(X)/n = 30/5 = 6
Y_bar = Sum(Y)/n = 65/5 = 13
```

**Step 4: Regression coefficient of Y on X**
```
byx = [n*Sum(XY) - Sum(X)*Sum(Y)] / [n*Sum(X^2) - (Sum(X))^2]
    = [5(472) - 30(65)] / [5(220) - (30)^2]
    = (2360 - 1950) / (1100 - 900)
    = 410 / 200
    = 2.05
```

**Step 5: Regression equation of Y on X**
```
Y - Y_bar = byx(X - X_bar)
Y - 13 = 2.05(X - 6)
Y - 13 = 2.05X - 12.3
Y = 2.05X + 0.7
```

**Step 6: Regression coefficient of X on Y**
```
bxy = [n*Sum(XY) - Sum(X)*Sum(Y)] / [n*Sum(Y^2) - (Sum(Y))^2]
    = (2360 - 1950) / (5075 - 4225)
    = 410 / 850
    = 0.4824
```

**Step 7: Regression equation of X on Y**
```
X - X_bar = bxy(Y - Y_bar)
X - 6 = 0.4824(Y - 13)
X - 6 = 0.4824Y - 6.27
X = 0.4824Y - 0.27
```

**Step 8: Verify r**
```
r = sqrt(byx * bxy) = sqrt(2.05 * 0.4824) = sqrt(0.9889) = 0.9944   [matches!]
```

**Step 9: Estimate sales when advertising = 7**
```
Y = 2.05(7) + 0.7 = 14.35 + 0.7 = 15.05
```

### Regression from Summary Statistics

**Problem:** Given: n = 10, X_bar = 50, Y_bar = 40, Sx = 5, Sy = 8, r = 0.6. Find both regression equations.

```
byx = r * (Sy/Sx) = 0.6 * (8/5) = 0.6 * 1.6 = 0.96
bxy = r * (Sx/Sy) = 0.6 * (5/8) = 0.6 * 0.625 = 0.375

Regression of Y on X:
Y - 40 = 0.96(X - 50)
Y = 0.96X - 48 + 40
Y = 0.96X - 8

Regression of X on Y:
X - 50 = 0.375(Y - 40)
X = 0.375Y - 15 + 50
X = 0.375Y + 35
```

---

## Q13. DECISION TREE ANALYSIS (Repeated BOTH years - 10 marks)

### What is a Decision Tree?
A decision tree is a graphical representation of the decision-making process that shows various alternatives, states of nature (events), and their payoffs. It helps in choosing the best course of action using the Expected Monetary Value (EMV) criterion.

### Key Symbols
- **Square node (Decision Node):** Represents a point where a decision must be made
- **Circle node (Chance Node):** Represents a point where outcomes depend on chance/probability
- **Branch lines:** Represent different alternatives or outcomes

### Expected Monetary Value (EMV)
```
EMV = Sum of (Probability of each outcome x Payoff of that outcome)
```

### Decision Rule
Choose the alternative with the **HIGHEST EMV** (for profit/gain problems) or **LOWEST EMV** (for cost/loss problems).

### NUMERICAL EXAMPLE

**Problem:** A company is considering launching a new product. They have two options:

**Option 1: Launch the product**
- High demand (probability 0.4): Profit = Rs. 5,00,000
- Medium demand (probability 0.35): Profit = Rs. 2,00,000
- Low demand (probability 0.25): Loss = Rs. -1,00,000

**Option 2: Sell the patent**
- Guaranteed income: Rs. 1,50,000

**Option 3: Do nothing**
- Payoff = Rs. 0

**Step 1: Draw the Decision Tree**

```
                              High Demand (0.4) --> Rs. 5,00,000
                    /------O
                   /         Medium Demand (0.35) --> Rs. 2,00,000
                  /            Low Demand (0.25) --> Rs. -1,00,000
    Decision     /
   [Square]-----+--- Sell Patent --> Rs. 1,50,000
                 \
                  \--- Do Nothing --> Rs. 0
```

**Step 2: Calculate EMV for each alternative**

**EMV (Launch Product):**
```
= (0.4 x 5,00,000) + (0.35 x 2,00,000) + (0.25 x (-1,00,000))
= 2,00,000 + 70,000 + (-25,000)
= Rs. 2,45,000
```

**EMV (Sell Patent):**
```
= 1 x 1,50,000
= Rs. 1,50,000
```

**EMV (Do Nothing):**
```
= Rs. 0
```

**Step 3: Decision**
```
Since EMV(Launch) = Rs. 2,45,000 is the HIGHEST,
the company should LAUNCH THE PRODUCT.
```

### MORE COMPLEX EXAMPLE (Two-Stage Decision Tree)

**Problem:** A company must decide whether to build a large plant (cost Rs. 6 lakhs) or a small plant (cost Rs. 3 lakhs).

If a LARGE plant is built:
- High demand (P=0.6): Revenue Rs. 12 lakhs
- Low demand (P=0.4): Revenue Rs. 4 lakhs

If a SMALL plant is built:
- High demand (P=0.6): Revenue Rs. 8 lakhs, then decide:
  - Expand (cost Rs. 2.5 lakhs, additional revenue Rs. 3 lakhs)
  - No expansion
- Low demand (P=0.4): Revenue Rs. 4 lakhs

**Step 1: Solve from RIGHT to LEFT (backward induction)**

**If small plant + high demand, decision to expand:**
```
Net from expanding = 8 + 3 - 2.5 = Rs. 8.5 lakhs (net after subtracting small plant cost later)
Net from not expanding = Rs. 8 lakhs
Decision: EXPAND (8.5 > 8)
```

**Step 2: EMV of Large Plant:**
```
EMV = 0.6(12) + 0.4(4) - 6
    = 7.2 + 1.6 - 6
    = Rs. 2.8 lakhs (net profit)
```

**Step 3: EMV of Small Plant (using expand decision for high demand):**
```
EMV = 0.6(8.5) + 0.4(4) - 3
    = 5.1 + 1.6 - 3
    = Rs. 3.7 lakhs (net profit)
```

**Decision:** Build the SMALL plant (EMV Rs. 3.7 lakhs > Rs. 2.8 lakhs).

---

## Q14. CHI-SQUARE TEST (10 marks)

### What is Chi-Square Test?
The Chi-Square test is a non-parametric test used to determine whether there is a significant difference between expected and observed frequencies. It tests the "goodness of fit" or "independence" of attributes.

### Formula
```
Chi^2 = Sum[(O - E)^2 / E]
```
Where: O = Observed frequency, E = Expected frequency

### Degrees of Freedom
- Goodness of fit: df = k - 1 (where k = number of categories)
- Contingency table: df = (r - 1)(c - 1) (where r = rows, c = columns)

### Expected Frequency (for contingency tables)
```
E = (Row Total x Column Total) / Grand Total
```

### Conditions for Chi-Square Test
1. Observations must be independent
2. Sample size should be reasonably large (n > 50)
3. No expected frequency should be less than 5 (combine categories if needed)
4. Data should be in the form of frequencies

### NUMERICAL EXAMPLE: Test of Independence

**Problem:** A survey of 200 people was conducted to study the relationship between gender and preference for a product.

|  | Like | Dislike | No Opinion | Total |
|--|------|---------|------------|-------|
| Male | 50 | 30 | 20 | 100 |
| Female | 40 | 40 | 20 | 100 |
| **Total** | **90** | **70** | **40** | **200** |

**H0:** Gender and product preference are independent (no relationship)
**H1:** Gender and product preference are NOT independent
**alpha = 0.05**

**Step 1: Calculate Expected Frequencies**
```
E = (Row Total x Column Total) / Grand Total

E(Male, Like) = (100 x 90)/200 = 45
E(Male, Dislike) = (100 x 70)/200 = 35
E(Male, No Opinion) = (100 x 40)/200 = 20
E(Female, Like) = (100 x 90)/200 = 45
E(Female, Dislike) = (100 x 70)/200 = 35
E(Female, No Opinion) = (100 x 40)/200 = 20
```

**Step 2: Calculate Chi-Square**

| Cell | O | E | O-E | (O-E)^2 | (O-E)^2/E |
|------|---|---|-----|---------|-----------|
| Male, Like | 50 | 45 | 5 | 25 | 0.556 |
| Male, Dislike | 30 | 35 | -5 | 25 | 0.714 |
| Male, No Opinion | 20 | 20 | 0 | 0 | 0.000 |
| Female, Like | 40 | 45 | -5 | 25 | 0.556 |
| Female, Dislike | 40 | 35 | 5 | 25 | 0.714 |
| Female, No Opinion | 20 | 20 | 0 | 0 | 0.000 |
| | | | | | **2.540** |

```
Chi^2(calculated) = 2.540
```

**Step 3: Find Critical Value**
```
df = (r-1)(c-1) = (2-1)(3-1) = 2
Chi^2(table) at alpha=0.05, df=2 = 5.991
```

**Step 4: Decision**
```
Chi^2(calculated) = 2.540 < Chi^2(table) = 5.991
Therefore, FAIL TO REJECT H0.
```

**Conclusion:** At 5% significance level, there is no significant relationship between gender and product preference. The attributes are independent.

---

## Q15. HYPOTHESIS TESTING - Z-TEST EXAMPLE (10 marks)

### Z-Test for Single Mean
```
Z = (X_bar - mu) / (sigma / sqrt(n))
```

### Z-Test for Difference Between Two Means
```
Z = (X1_bar - X2_bar) / sqrt(sigma1^2/n1 + sigma2^2/n2)
```

### NUMERICAL EXAMPLE: Z-Test for Single Mean

**Problem:** A manufacturer claims that the average life of a bulb is 1200 hours. A random sample of 100 bulbs has a mean life of 1180 hours with a standard deviation of 90 hours. Test the claim at 5% significance level.

**Step 1: State Hypotheses**
```
H0: mu = 1200 (manufacturer's claim is true)
H1: mu != 1200 (two-tailed test)
alpha = 0.05
```

**Step 2: Calculate Test Statistic**
```
Z = (X_bar - mu) / (sigma / sqrt(n))
Z = (1180 - 1200) / (90 / sqrt(100))
Z = -20 / (90/10)
Z = -20 / 9
Z = -2.22
```

**Step 3: Critical Value**
```
For two-tailed test at alpha = 0.05:
Z(critical) = +/- 1.96
```

**Step 4: Decision**
```
|Z(calculated)| = 2.22 > Z(critical) = 1.96
Therefore, REJECT H0.
```

**Conclusion:** At 5% significance level, the manufacturer's claim that the average bulb life is 1200 hours is rejected. The sample provides sufficient evidence that the true mean life is significantly different from 1200 hours.

### NUMERICAL EXAMPLE: Z-Test for Two Means

**Problem:** Two machines produce bolts. Machine A: n1=50, mean=10.2mm, SD=0.5mm. Machine B: n2=60, mean=10.5mm, SD=0.6mm. Test whether there is a significant difference at 5% level.

```
H0: mu1 = mu2 (no difference)
H1: mu1 != mu2 (two-tailed)

Z = (X1_bar - X2_bar) / sqrt(sigma1^2/n1 + sigma2^2/n2)
Z = (10.2 - 10.5) / sqrt(0.25/50 + 0.36/60)
Z = -0.3 / sqrt(0.005 + 0.006)
Z = -0.3 / sqrt(0.011)
Z = -0.3 / 0.1049
Z = -2.86

|Z| = 2.86 > 1.96

REJECT H0. There is a significant difference between the two machines.
```

---
---

# SECTION C - COMPULSORY CASE STUDY (15 Marks)

---

## Q16. TWO-WAY ANOVA - COMPLETE WORKED EXAMPLE (ALWAYS appears as 15-mark case study!)

### What is ANOVA?
ANOVA (Analysis of Variance) is a statistical technique used to test whether there are significant differences between the means of three or more groups. Two-way ANOVA examines the effect of TWO factors simultaneously.

### Assumptions of ANOVA
1. Populations are normally distributed
2. Populations have equal variances (homogeneity)
3. Observations are independent
4. Data is measured on interval/ratio scale

### Two-Way ANOVA Model
```
Xij = mu + Ri + Cj + Eij

Where:
mu = grand mean
Ri = effect of i-th row factor
Cj = effect of j-th column factor
Eij = random error
```

### COMPLETE NUMERICAL EXAMPLE

**Problem:** The following data shows the sales (in Rs. lakhs) of 4 products in 3 different regions. Test whether there is a significant difference in (a) sales among products and (b) sales among regions at 5% significance level.

|  | Region 1 | Region 2 | Region 3 | Row Total |
|--|----------|----------|----------|-----------|
| Product A | 12 | 14 | 10 | 36 |
| Product B | 15 | 18 | 16 | 49 |
| Product C | 10 | 12 | 8 | 30 |
| Product D | 20 | 22 | 18 | 60 |
| **Col Total** | **57** | **66** | **52** | **175** |

Here: r = 4 (rows/products), c = 3 (columns/regions), N = r x c = 12

**Step 1: Calculate Correction Factor (CF)**
```
CF = (Grand Total)^2 / N
CF = (175)^2 / 12
CF = 30625 / 12
CF = 2552.083
```

**Step 2: Calculate Total Sum of Squares (SST)**
```
SST = Sum of (each value)^2 - CF
SST = (12^2 + 14^2 + 10^2 + 15^2 + 18^2 + 16^2 + 10^2 + 12^2 + 8^2 + 20^2 + 22^2 + 18^2) - CF
SST = (144 + 196 + 100 + 225 + 324 + 256 + 100 + 144 + 64 + 400 + 484 + 324) - 2552.083
SST = 2761 - 2552.083
SST = 208.917
```

**Step 3: Calculate Sum of Squares Between Rows (SSR) - Products**
```
SSR = [Sum of (Row Total)^2 / c] - CF
SSR = [(36)^2/3 + (49)^2/3 + (30)^2/3 + (60)^2/3] - CF
SSR = [1296/3 + 2401/3 + 900/3 + 3600/3] - 2552.083
SSR = [432 + 800.333 + 300 + 1200] - 2552.083
SSR = 2732.333 - 2552.083
SSR = 180.250
```

**Step 4: Calculate Sum of Squares Between Columns (SSC) - Regions**
```
SSC = [Sum of (Column Total)^2 / r] - CF
SSC = [(57)^2/4 + (66)^2/4 + (52)^2/4] - CF
SSC = [3249/4 + 4356/4 + 2704/4] - 2552.083
SSC = [812.25 + 1089 + 676] - 2552.083
SSC = 2577.25 - 2552.083
SSC = 25.167
```

**Step 5: Calculate Sum of Squares Error (SSE)**
```
SSE = SST - SSR - SSC
SSE = 208.917 - 180.250 - 25.167
SSE = 3.500
```

**Step 6: Calculate Degrees of Freedom**
```
df(Rows) = r - 1 = 4 - 1 = 3
df(Columns) = c - 1 = 3 - 1 = 2
df(Error) = (r-1)(c-1) = 3 x 2 = 6
df(Total) = N - 1 = 12 - 1 = 11

Check: 3 + 2 + 6 = 11  [correct]
```

**Step 7: Calculate Mean Sum of Squares**
```
MSR = SSR / df(Rows) = 180.250 / 3 = 60.083
MSC = SSC / df(Columns) = 25.167 / 2 = 12.583
MSE = SSE / df(Error) = 3.500 / 6 = 0.583
```

**Step 8: Calculate F-Ratios**
```
F(Rows) = MSR / MSE = 60.083 / 0.583 = 103.05
F(Columns) = MSC / MSE = 12.583 / 0.583 = 21.58
```

**Step 9: Prepare the ANOVA Table**

| Source of Variation | SS | df | MS | F-calculated | F-critical (5%) |
|---|---|---|---|---|---|
| Between Rows (Products) | 180.250 | 3 | 60.083 | 103.05 | F(3,6) = 4.76 |
| Between Columns (Regions) | 25.167 | 2 | 12.583 | 21.58 | F(2,6) = 5.14 |
| Error (Residual) | 3.500 | 6 | 0.583 | | |
| **Total** | **208.917** | **11** | | | |

*Note: F-critical values from F-distribution table at alpha = 0.05*

**Step 10: Decisions**

**(a) For Products (Rows):**
```
H0: There is no significant difference in sales among products
H1: There is a significant difference

F(calculated) = 103.05 > F(critical) = 4.76

REJECT H0. There IS a significant difference in sales among the four products at 5% level.
```

**(b) For Regions (Columns):**
```
H0: There is no significant difference in sales among regions
H1: There is a significant difference

F(calculated) = 21.58 > F(critical) = 5.14

REJECT H0. There IS a significant difference in sales among the three regions at 5% level.
```

### SUMMARY OF TWO-WAY ANOVA FORMULAS

```
CF = T^2 / N                          (T = Grand Total, N = total observations)
SST = Sum(Xij^2) - CF                 (Total Sum of Squares)
SSR = [Sum(Ri^2)/c] - CF              (Row Sum of Squares)
SSC = [Sum(Cj^2)/r] - CF              (Column Sum of Squares)
SSE = SST - SSR - SSC                 (Error Sum of Squares)

MSR = SSR / (r-1)
MSC = SSC / (c-1)
MSE = SSE / (r-1)(c-1)

F(rows) = MSR / MSE
F(columns) = MSC / MSE

Reject H0 if F(calculated) > F(critical)
```

### SECOND ANOVA EXAMPLE (for extra practice)

**Problem:** Three workers operate on 4 different machines. Output per day:

|  | Machine 1 | Machine 2 | Machine 3 | Machine 4 | Row Total |
|--|-----------|-----------|-----------|-----------|-----------|
| Worker A | 10 | 12 | 14 | 8 | 44 |
| Worker B | 8 | 10 | 12 | 6 | 36 |
| Worker C | 12 | 15 | 16 | 10 | 53 |
| **Col Total** | **30** | **37** | **42** | **24** | **133** |

r = 3, c = 4, N = 12

**Step 1: CF**
```
CF = 133^2 / 12 = 17689 / 12 = 1474.083
```

**Step 2: SST**
```
SST = (10^2+12^2+14^2+8^2+8^2+10^2+12^2+6^2+12^2+15^2+16^2+10^2) - CF
    = (100+144+196+64+64+100+144+36+144+225+256+100) - 1474.083
    = 1573 - 1474.083
    = 98.917
```

**Step 3: SSR (Workers)**
```
SSR = (44^2/4 + 36^2/4 + 53^2/4) - CF
    = (1936/4 + 1296/4 + 2809/4) - 1474.083
    = (484 + 324 + 702.25) - 1474.083
    = 1510.25 - 1474.083
    = 36.167
```

**Step 4: SSC (Machines)**
```
SSC = (30^2/3 + 37^2/3 + 42^2/3 + 24^2/3) - CF
    = (900/3 + 1369/3 + 1764/3 + 576/3) - 1474.083
    = (300 + 456.333 + 588 + 192) - 1474.083
    = 1536.333 - 1474.083
    = 62.250
```

**Step 5: SSE**
```
SSE = 98.917 - 36.167 - 62.250 = 0.500
```

**Step 6: ANOVA Table**

| Source | SS | df | MS | F-calc |
|--------|--------|-----|--------|--------|
| Workers (Rows) | 36.167 | 2 | 18.083 | 18.083/0.083 = 217.87 |
| Machines (Cols) | 62.250 | 3 | 20.750 | 20.750/0.083 = 250.00 |
| Error | 0.500 | 6 | 0.083 | |
| **Total** | **98.917** | **11** | | |

```
F(2,6) at 5% = 5.14    F(calc for workers) = 217.87 > 5.14 --> REJECT H0
F(3,6) at 5% = 4.76    F(calc for machines) = 250.00 > 4.76 --> REJECT H0
```

**Conclusion:** Both workers and machines have a significant effect on output.

---
---

# ADDITIONAL IMPORTANT TOPICS

---

## Q17. MEASURES OF CENTRAL TENDENCY - QUICK FORMULAS

### Arithmetic Mean
```
For individual data:      Mean = Sum(X) / n
For frequency data:       Mean = Sum(fX) / Sum(f)
For grouped data:         Mean = A + [Sum(fd)/Sum(f)] x h    (step deviation method)
    where A = assumed mean, d = (X-A)/h, h = class width
```

### Median
```
For individual data:    Middle value when arranged in order
For grouped data:       Median = L + [(N/2 - CF) / f] x h
    where L = lower limit of median class
          N = total frequency
          CF = cumulative frequency before median class
          f = frequency of median class
          h = class width
```

### Mode
```
For grouped data:    Mode = L + [(f1 - f0) / (2f1 - f0 - f2)] x h
    where L = lower limit of modal class
          f1 = frequency of modal class
          f0 = frequency of class before modal class
          f2 = frequency of class after modal class
          h = class width
```

### Relationship: Mode = 3*Median - 2*Mean (approximate, for moderately skewed data)

---

## Q18. MEASURES OF DISPERSION - QUICK FORMULAS

### Range
```
Range = Largest value - Smallest value
```

### Quartile Deviation (Semi-Interquartile Range)
```
QD = (Q3 - Q1) / 2
Coefficient of QD = (Q3 - Q1) / (Q3 + Q1)
```

### Mean Deviation
```
MD(about Mean) = Sum(f * |X - Mean|) / Sum(f)
MD(about Median) = Sum(f * |X - Median|) / Sum(f)
```

### Standard Deviation
```
SD (sigma) = sqrt[Sum(f*(X-Mean)^2) / N]

Shortcut: SD = sqrt[(Sum(fX^2)/N) - (Sum(fX)/N)^2]

Step deviation: SD = h * sqrt[(Sum(fd^2)/N) - (Sum(fd)/N)^2]
```

### Coefficient of Variation
```
CV = (SD / Mean) x 100
```
Higher CV = more variability. Used to compare variability between two datasets with different units or means.

---

## Q19. COMMON F-TABLE VALUES (for ANOVA)

You will be given F-tables in the exam. Here are commonly needed critical values at alpha = 0.05:

| df1 \ df2 | 2 | 3 | 4 | 5 | 6 | 8 | 10 | 12 |
|-----------|-----|-----|-----|-----|-----|-----|------|------|
| 1 | 18.51 | 10.13 | 7.71 | 6.61 | 5.99 | 5.32 | 4.96 | 4.75 |
| 2 | 19.00 | 9.55 | 6.94 | 5.79 | 5.14 | 4.46 | 4.10 | 3.89 |
| 3 | 19.16 | 9.28 | 6.59 | 5.41 | 4.76 | 4.07 | 3.71 | 3.49 |
| 4 | 19.25 | 9.12 | 6.39 | 5.19 | 4.53 | 3.84 | 3.48 | 3.26 |
| 5 | 19.30 | 9.01 | 6.26 | 5.05 | 4.39 | 3.69 | 3.33 | 3.11 |
| 6 | 19.33 | 8.94 | 6.16 | 4.95 | 4.28 | 3.58 | 3.22 | 2.99 |

---

## Q20. COMMON Z-TABLE VALUES (for Normal Distribution)

| Z | Area (0 to Z) |
|---|---|
| 0.5 | 0.1915 |
| 1.0 | 0.3413 |
| 1.28 | 0.3997 |
| 1.5 | 0.4332 |
| 1.645 | 0.4500 |
| 1.96 | 0.4750 |
| 2.0 | 0.4772 |
| 2.33 | 0.4901 |
| 2.5 | 0.4938 |
| 2.58 | 0.4951 |
| 3.0 | 0.4987 |

Key critical values:
- Two-tailed 5%: Z = 1.96
- Two-tailed 1%: Z = 2.58
- One-tailed 5%: Z = 1.645
- One-tailed 1%: Z = 2.33

---

## Q21. CHI-SQUARE CRITICAL VALUES

| df | alpha=0.05 | alpha=0.01 |
|----|-----------|-----------|
| 1 | 3.841 | 6.635 |
| 2 | 5.991 | 9.210 |
| 3 | 7.815 | 11.345 |
| 4 | 9.488 | 13.277 |
| 5 | 11.070 | 15.086 |
| 6 | 12.592 | 16.812 |
| 8 | 15.507 | 20.090 |
| 10 | 18.307 | 23.209 |

---
---

# QUICK REVISION FORMULAS SHEET

## Skewness
```
Karl Pearson:  Sk = 3(Mean - Median) / SD       Range: -3 to +3
Bowley:        Sk = (Q3 + Q1 - 2Q2)/(Q3 - Q1)  Range: -1 to +1
```

## Trend Line (Least Squares)
```
Y = a + bX
a = Sum(Y)/n           (when Sum(X) = 0)
b = Sum(XY)/Sum(X^2)   (when Sum(X) = 0)
```

## Correlation
```
r = [n*Sum(XY) - Sum(X)*Sum(Y)] / sqrt{[n*Sum(X^2)-(Sum(X))^2][n*Sum(Y^2)-(Sum(Y))^2]}
```

## Regression
```
byx = [n*Sum(XY) - Sum(X)*Sum(Y)] / [n*Sum(X^2) - (Sum(X))^2]
bxy = [n*Sum(XY) - Sum(X)*Sum(Y)] / [n*Sum(Y^2) - (Sum(Y))^2]
Y - Y_bar = byx(X - X_bar)
X - X_bar = bxy(Y - Y_bar)
r = sqrt(byx * bxy)
```

## Index Numbers
```
Laspeyres:    P01 = [Sum(p1q0)/Sum(p0q0)] x 100
Paasche:      P01 = [Sum(p1q1)/Sum(p0q1)] x 100
Fisher:       P01 = sqrt(Laspeyres x Paasche)
Time Reversal:   P01 x P10 = 1
Factor Reversal: P01 x Q01 = Value Ratio
```

## ANOVA (Two-Way)
```
CF = T^2/N
SST = Sum(Xij^2) - CF
SSR = Sum(Ri^2)/c - CF
SSC = Sum(Cj^2)/r - CF
SSE = SST - SSR - SSC
F(rows) = MSR/MSE
F(cols) = MSC/MSE
```

## Decision Tree
```
EMV = Sum(Pi x Vi)
Choose HIGHEST EMV for profit, LOWEST for cost
Solve RIGHT to LEFT (backward induction)
```

## Hypothesis Testing
```
Z = (X_bar - mu) / (sigma/sqrt(n))               [single mean]
Z = (X1_bar - X2_bar) / sqrt(s1^2/n1 + s2^2/n2)  [two means]
Chi^2 = Sum[(O-E)^2/E]                            [chi-square]
F = MSbetween / MSwithin                           [ANOVA]
```

## Normal Distribution
```
Z = (X - mu) / sigma
68.27% within mu +/- 1*sigma
95.45% within mu +/- 2*sigma
99.73% within mu +/- 3*sigma
```

---

# EXAM STRATEGY

1. **Section A (25 marks):** You must answer 5 out of 7. Start with the ones you know best. Time: ~45 minutes.

2. **Section B (30 marks):** You must answer 3 out of 4. Show ALL working -- marks are given for steps, not just the answer. Time: ~75 minutes.

3. **Section C (15 marks):** COMPULSORY. This is almost certainly Two-Way ANOVA. Practice the ANOVA table format thoroughly. Time: ~50 minutes.

4. **Remaining ~10 minutes:** Review and check calculations.

5. **Key tips:**
   - ALWAYS write the formula before substituting values
   - Show calculation tables neatly
   - State your conclusion in words after every test
   - Label your ANOVA table clearly with all components
   - For decision trees, draw the tree first, then calculate EMV
   - For regression, always find BOTH regression equations unless asked for only one
   - For index numbers, show the computation table with all four columns (p0q0, p1q0, p0q1, p1q1)

---

**GOOD LUCK ON YOUR EXAM!**
**Subject: Business Statistics (62205) | Date: April 27, 2026 | Time: 2:00 PM - 5:00 PM**
