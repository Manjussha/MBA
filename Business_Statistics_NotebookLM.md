# BUSINESS STATISTICS — COMPLETE NOTEBOOKLM STUDY SOURCE
## MBA | Paper Code: 62205 | BACKLOG
## Exam Date: April 27, 2026 (Monday) | 2:00 PM – 5:00 PM | 3 Hours | 70 Marks

---

## EXAM PATTERN

| Section | Structure | Marks |
|---|---|---|
| Section A | 7 questions, answer any 5 × 5 marks | 25 marks |
| Section B | 4 questions, answer any 3 × 10 marks | 30 marks |
| Section C | 1 compulsory case study (Two-Way ANOVA) | 15 marks |
| **TOTAL** | | **70 marks** |

---

## TOPIC FREQUENCY ANALYSIS (2024 & 2025 Papers)

### GUARANTEED — Appeared BOTH Years:
1. Asymmetric / Skewed Distribution (types + explanation)
2. Skewness Coefficient — Karl Pearson & Bowley's formula
3. Trend Line — Least Squares Method (numerical)
4. Index Numbers — Fisher's Ideal Index, Time Reversal Test, Factor Reversal Test
5. Correlation — Karl Pearson's coefficient (numerical)
6. Regression Analysis (numerical)
7. Decision Tree Analysis (numerical with EMV)
8. Two-Way ANOVA — ALWAYS the 15-mark compulsory case study

### HIGH PROBABILITY — Appeared at Least Once:
9. Hypothesis Testing (null/alternative, Type I/II errors, Z-test, t-test)
10. Normal Distribution
11. Chi-Square Test
12. Measures of Central Tendency (Mean, Median, Mode)
13. Probability and Bayes' Theorem
14. Business Forecasting Techniques
15. Parametric vs Non-parametric Tests
16. Importance of Statistics in Business Decision Making

---

## UNIT 1 — STATISTICAL MEASURES

---

### TOPIC 1: Measures of Central Tendency (Mean, Median, Mode)

Central tendency measures the central or typical value in a dataset. There are three main measures.

**Arithmetic Mean** is the sum of all observations divided by the number of observations. For raw data: Mean = Sum of X / n. For grouped data: Mean = Sum of (f × X) / Sum of f, where f is frequency and X is the midpoint of each class interval. The arithmetic mean uses all data values and is suitable for further mathematical analysis. However, it is affected by extreme values or outliers.

**Median** is the middle value when data is arranged in ascending or descending order. For odd n, the median is the (n+1)/2 th value. For even n, it is the average of the n/2 th and (n/2 + 1) th values. For grouped data, the formula is: Median = L + [(N/2 − CF) / f] × h, where L is the lower boundary of the median class, N is total frequency, CF is cumulative frequency before the median class, f is frequency of median class, and h is class width. The median is not affected by extreme values and is suitable for skewed distributions.

**Mode** is the most frequently occurring value. For grouped data: Mode = L + [(f1 − f0) / (2f1 − f0 − f2)] × h, where f1 is frequency of modal class, f0 is frequency of class before modal class, f2 is frequency of class after modal class, and h is class width. Mode can be used for qualitative data and is not affected by extremes. A dataset can have no mode, one mode (unimodal), or multiple modes (bimodal, multimodal).

**Relationship between the three:**
- Symmetrical distribution: Mean = Median = Mode
- Positively skewed (right-skewed): Mean > Median > Mode
- Negatively skewed (left-skewed): Mean < Median < Mode
- Empirical Relationship: Mode = 3 Median − 2 Mean

**Measures of Dispersion** complement central tendency by measuring spread. Range = Maximum − Minimum. Variance = Sum of (X − Mean)² / n. Standard Deviation = square root of Variance. Coefficient of Variation = (Standard Deviation / Mean) × 100. A low coefficient of variation means data is more consistent.

---

### TOPIC 2: Asymmetric Distribution and Skewness

This topic appeared in BOTH 2024 and 2025 — it is virtually guaranteed.

**Asymmetric (Skewed) Distribution** is a probability distribution where data is not symmetrically distributed around the mean. Unlike a normal (bell-shaped) distribution, one tail is longer than the other.

**Positively Skewed Distribution (Right Skewed):**
The tail extends to the right side. Mean is greater than Median which is greater than Mode (Mean > Median > Mode). The majority of data values are on the left (lower side), while a few extremely high values pull the mean to the right. Example: Income distribution in India — most people earn moderate income, but a few extremely wealthy individuals pull the mean upward. Skewness coefficient is positive (greater than zero).

**Negatively Skewed Distribution (Left Skewed):**
The tail extends to the left side. Mean is less than Median which is less than Mode (Mean < Median < Mode). The majority of data values are on the right (higher side), while a few extremely low values pull the mean downward. Example: Age at retirement — most people retire around 58–60 years, but some retire very early at 40, pulling the mean down. Skewness coefficient is negative (less than zero).

**Symmetric Distribution (Zero Skew):**
Both tails are equal. Mean equals Median equals Mode. Example: Normal distribution (bell curve). Skewness coefficient equals zero.

**Measuring Skewness:**

Karl Pearson's Coefficient of Skewness: Sk = 3(Mean − Median) / Standard Deviation
This formula uses the relationship between mean and median. A value of 0 indicates symmetry. Positive value indicates right skew. Negative value indicates left skew.

Bowley's Coefficient of Skewness (Quartile Skewness): Sk = (Q3 + Q1 − 2Q2) / (Q3 − Q1)
Where Q1 is the first quartile (25th percentile), Q2 is the median (50th percentile), and Q3 is the third quartile (75th percentile). This measure ranges from −1 to +1. It is useful when data is open-ended or when outliers are present, as it uses quartiles instead of mean and standard deviation.

**Kurtosis** measures the peakedness of a distribution. Leptokurtic is more peaked than normal (heavy tails). Platykurtic is flatter than normal (light tails). Mesokurtic is the same as normal distribution. For normal distribution, kurtosis = 3.

---

### TOPIC 3: Normal Distribution

The Normal Distribution is a continuous, symmetric, bell-shaped probability distribution defined by its mean (μ) and standard deviation (σ). It is the most important distribution in statistics.

**Properties:**
The distribution is symmetric around the mean. Mean, Median, and Mode are all equal and located at the center. The total area under the curve equals 1 (or 100%). The distribution extends from negative infinity to positive infinity but approaches zero at extremes.

**Empirical Rule (68-95-99.7 Rule):**
Approximately 68% of data falls within one standard deviation of the mean (μ ± σ). Approximately 95% of data falls within two standard deviations (μ ± 2σ). Approximately 99.7% of data falls within three standard deviations (μ ± 3σ).

**Standard Normal Distribution (Z-distribution):**
Z = (X − μ) / σ
This standardizes any normal distribution to mean = 0 and standard deviation = 1. Z-scores tell how many standard deviations a value is from the mean. Z-tables give the probability of values falling below a given Z-score.

**Applications in Business:**
Quality control — identifying defective products outside acceptable limits. Financial risk assessment — calculating probability of loss. Sales forecasting — predicting likely sales ranges. HR — standardizing performance ratings.

---

## UNIT 2 — CORRELATION AND REGRESSION

---

### TOPIC 4: Correlation Analysis

Correlation measures the degree and direction of the linear relationship between two variables.

**Types of Correlation:**

Based on direction: Positive Correlation is when both variables move in the same direction, for example height and weight. Negative Correlation is when variables move in opposite directions, for example price and demand. Zero Correlation is when there is no relationship between variables.

Based on number of variables: Simple Correlation is between two variables. Multiple Correlation is between one dependent variable and two or more independent variables. Partial Correlation is between two variables while controlling for the effect of others.

Based on linearity: Linear Correlation is when the relationship follows a straight line. Non-linear or Curvilinear Correlation is when the relationship follows a curve.

**Karl Pearson's Coefficient of Correlation (r):**

Formula: r = [n(ΣXY) − (ΣX)(ΣY)] / √{[n(ΣX²) − (ΣX)²][n(ΣY²) − (ΣY)²]}

Properties: Value ranges from −1 to +1. r = +1 means perfect positive correlation. r = −1 means perfect negative correlation. r = 0 means no correlation. |r| between 0 and 0.3 indicates weak correlation. |r| between 0.3 and 0.7 indicates moderate correlation. |r| between 0.7 and 1 indicates strong correlation.

Assumptions: Both variables are measurable. The relationship between variables is linear. Data is from a bivariate normal distribution.

Limitations: Only measures linear relationships. Sensitive to outliers. Correlation does not imply causation.

**Spearman's Rank Correlation:**
Used for ordinal data or when data is not normally distributed.
Formula: rs = 1 − [6 × Σd²] / [n(n² − 1)]
Where d is the difference between ranks of corresponding pairs.
Useful when actual values cannot be determined but ranking is possible, such as judging competitions.

**Steps to Calculate Karl Pearson's r (Tabular Method):**
Step 1: List X and Y values. Step 2: Calculate X², Y², and XY for each pair. Step 3: Find ΣX, ΣY, ΣX², ΣY², ΣXY. Step 4: Substitute in formula. Step 5: Interpret the result.

---

### TOPIC 5: Regression Analysis

Regression establishes a mathematical relationship between a dependent variable (Y) and one or more independent variables (X). It is used for prediction and forecasting.

**Simple Linear Regression:**
Equation: Y = a + bX
Where Y is the dependent (predicted) variable, X is the independent (predictor) variable, a is the Y-intercept (value of Y when X = 0), b is the slope (change in Y for one unit change in X).

**Calculating a and b using Method of Least Squares:**
b = [n(ΣXY) − (ΣX)(ΣY)] / [n(ΣX²) − (ΣX)²]
a = Ȳ − b(X̄)
Where X̄ is the mean of X and Ȳ is the mean of Y.

**Coefficient of Determination (R²):**
R² = r² (square of correlation coefficient)
Ranges from 0 to 1.
R² = 0.85 means 85% of the variation in Y is explained by X. The remaining 15% is due to other factors.

**Two Regression Lines:**
Regression of Y on X: Y = a + bX (used to predict Y from X)
Regression of X on Y: X = a + bY (used to predict X from Y)
Both lines pass through the point (X̄, Ȳ).

**Difference Between Correlation and Regression:**
Correlation measures the degree of relationship. Regression establishes the mathematical equation for prediction. Correlation is symmetric — the correlation of X with Y equals the correlation of Y with X. Regression is asymmetric — predicting Y from X is different from predicting X from Y. Correlation cannot predict values. Regression can predict values of the dependent variable. Both require linear relationships and are affected by outliers.

---

## UNIT 3 — INDEX NUMBERS AND TIME SERIES

---

### TOPIC 6: Index Numbers

Index numbers are statistical measures showing changes in a variable or group of variables over time, expressed as a percentage of a base period value.

**Uses:** Measuring inflation (Consumer Price Index). Comparing economic performance across periods. Tracking stock market performance (Sensex, Nifty). Measuring changes in industrial production.

**Notation:** P0 = Base year price. P1 = Current year price. Q0 = Base year quantity. Q1 = Current year quantity.

**Types of Price Index Numbers:**

Laspeyres' Price Index (Base Year Weighted):
P01(L) = (ΣP1Q0 / ΣP0Q0) × 100
Uses base year quantities as weights. Easy to calculate but tends to overstate price increases because it uses old consumption patterns.

Paasche's Price Index (Current Year Weighted):
P01(P) = (ΣP1Q1 / ΣP0Q1) × 100
Uses current year quantities as weights. More up-to-date but tends to understate price increases. Requires new quantity data each period.

**Fisher's Ideal Index:**
P01(F) = √(Laspeyres' × Paasche's) = √[(ΣP1Q0/ΣP0Q0) × (ΣP1Q1/ΣP0Q1)] × 100
This is the geometric mean of Laspeyres' and Paasche's indices. Called "Ideal" because it satisfies both the Time Reversal Test and the Factor Reversal Test. It is free from the bias of both methods.

**Time Reversal Test (TRT):**
An index number formula satisfies TRT if: P01 × P10 = 1
This means: (Index for period 1 based on period 0) × (Index for period 0 based on period 1) = 1.
Fisher's Ideal Index satisfies TRT. Laspeyres' and Paasche's do NOT satisfy TRT individually.

**Factor Reversal Test (FRT):**
When prices and quantities are interchanged in the formula, the product of the price index and quantity index should equal the value ratio.
Test: P01 × Q01 = ΣP1Q1 / ΣP0Q0
Fisher's Ideal Index satisfies FRT.

**Why Fisher's is Ideal — Four Reasons:**
First, it is the geometric mean of two widely used indices, balancing their biases. Second, it satisfies the Time Reversal Test. Third, it satisfies the Factor Reversal Test. Fourth, it is free from upward or downward bias.

**Steps to Solve Numericals:**
Step 1: Create a table with columns for Items, P0, Q0, P1, Q1, P1Q0, P0Q0, P1Q1, P0Q1.
Step 2: Calculate column totals: ΣP1Q0, ΣP0Q0, ΣP1Q1, ΣP0Q1.
Step 3: Laspeyres' = (ΣP1Q0 / ΣP0Q0) × 100.
Step 4: Paasche's = (ΣP1Q1 / ΣP0Q1) × 100.
Step 5: Fisher's = √(Laspeyres' × Paasche's).
Step 6: Verify TRT: P01 × P10 = 1.
Step 7: Verify FRT: P01 × Q01 = Value Ratio.

---

### TOPIC 7: Trend Analysis — Least Squares Method

Time series analysis studies data collected over time to identify patterns. The four components are: Trend (T) — long-term direction, Seasonal (S) — regular fluctuations within a year, Cyclical (C) — fluctuations over multiple years, and Irregular (I) — random unpredictable variations.

**Least Squares Method for Trend Line:**
This method fits a straight line Y = a + bX to time series data such that the sum of squared deviations between actual and estimated values is minimized.

Where Y is the trend value, X is the coded time period, a is the Y-intercept (mean of Y when ΣX = 0), and b is the slope (average change per period).

**Normal Equations:**
ΣY = na + bΣX
ΣXY = aΣX + bΣX²

**Shortcut when X is coded so ΣX = 0:**
a = ΣY / n
b = ΣXY / ΣX²

**Coding X values:**
For odd number of periods (n is odd): Assign 0 to the middle period, then −1, −2... going backward and +1, +2... going forward.
For even number of periods (n is even): Assign −1, −3, −5... to the first half and +1, +3, +5... to the second half.

**Steps to Solve:**
Step 1: List years and Y values.
Step 2: Code X values so ΣX = 0.
Step 3: Calculate XY and X² for each row.
Step 4: Sum all columns to get ΣY, ΣXY, ΣX².
Step 5: Calculate a = ΣY/n and b = ΣXY/ΣX².
Step 6: Write trend equation: Y = a + bX.
Step 7: Substitute X values to find trend values (Ŷ).
Step 8: Forecast future periods by extending X coding.

**Example:** If sales data for 5 years (2019–2023) gives ΣY = 500, ΣXY = 60, ΣX² = 10, then a = 500/5 = 100, b = 60/10 = 6. Trend equation: Y = 100 + 6X. For 2024 (X = 3): Y = 100 + 6(3) = 118 units.

---

## UNIT 4 — PROBABILITY AND DECISION ANALYSIS

---

### TOPIC 8: Probability

**Basic Probability:** P(Event) = Number of favorable outcomes / Total number of outcomes. Range: 0 (impossible) to 1 (certain).

**Types of Events:**
Mutually Exclusive Events: Cannot occur simultaneously. P(A and B) = 0.
Independent Events: Occurrence of one does not affect the other. P(A and B) = P(A) × P(B).
Exhaustive Events: Together cover all possible outcomes. P(A) + P(B) + ... = 1.

**Probability Rules:**
Addition Rule: P(A or B) = P(A) + P(B) − P(A and B). For mutually exclusive: P(A or B) = P(A) + P(B).
Multiplication Rule: P(A and B) = P(A) × P(B|A). For independent: P(A and B) = P(A) × P(B).
Complementary Rule: P(A') = 1 − P(A).

**Conditional Probability:**
P(A|B) = P(A and B) / P(B)
This is the probability of A occurring given that B has already occurred.

**Bayes' Theorem:**
P(A|B) = [P(B|A) × P(A)] / P(B)
Expanded form: P(Ai|B) = [P(B|Ai) × P(Ai)] / Σ[P(B|Aj) × P(Aj)]

Where P(A) is the prior probability (before observing evidence), P(B|A) is the likelihood (probability of evidence given hypothesis), and P(A|B) is the posterior probability (updated probability after evidence).

**Classic Bayes' Example:**
A factory has three machines A, B, C producing 30%, 45%, 25% of total output. Defect rates: A = 2%, B = 3%, C = 5%. A randomly selected item is defective. What is the probability it came from Machine B?

P(B|Defective) = (0.03 × 0.45) / [(0.02 × 0.30) + (0.03 × 0.45) + (0.05 × 0.25)]
= 0.0135 / [0.006 + 0.0135 + 0.0125]
= 0.0135 / 0.032
= 0.4219 = 42.19%

---

### TOPIC 9: Decision Tree Analysis

A Decision Tree is a graphical tool for decision-making under uncertainty. It maps decision points, chance events, probabilities, and outcomes in a tree-like structure.

**Components:**
Decision Node (Square box): A point where a manager must make a choice between alternatives.
Chance Node (Circle): A point where different outcomes can occur, each with an associated probability.
Branches: Lines connecting nodes, representing either alternatives chosen (from decision nodes) or outcomes that occur (from chance nodes).
Terminal Node (Triangle or end of branch): Shows the final payoff or outcome.
Expected Monetary Value (EMV): The weighted average outcome at a chance node, calculated as Σ(Probability × Payoff).

**Steps to Solve:**
Step 1: Draw the decision tree from left (decisions) to right (outcomes).
Step 2: Write probabilities on chance branches (must sum to 1.0 at each chance node).
Step 3: Write payoffs at terminal nodes.
Step 4: Work BACKWARDS from right to left (called "rollback" or "folding back").
Step 5: At each chance node, calculate EMV = Σ(Probability × Payoff).
Step 6: At each decision node, select the branch with the HIGHEST EMV.
Step 7: State the optimal decision clearly.

**Full Worked Example:**
A company considers two options: Open a Showroom (cost ₹10,00,000) or Set up a Factory Outlet (cost ₹1,00,000).

Showroom: 60% chance of high success earning ₹20,00,000 profit per year. 40% chance of failure, but then they can try to rent the space. If they rent, there is 75% chance of earning ₹5,00,000 and 25% chance of earning nothing.

Factory Outlet: 40% chance of good sales earning ₹7,50,000. 60% chance of poor sales earning nothing.

**Solution:**
Showroom Failure Branch EMV = (0.75 × 5,00,000) + (0.25 × 0) = 3,75,000
Showroom Total EMV = (0.60 × 20,00,000) + (0.40 × 3,75,000) − 10,00,000
= 12,00,000 + 1,50,000 − 10,00,000 = ₹3,50,000

Factory Outlet EMV = (0.40 × 7,50,000) + (0.60 × 0) − 1,00,000
= 3,00,000 − 1,00,000 = ₹2,00,000

Decision: Choose the Showroom (EMV ₹3,50,000 > ₹2,00,000).

---

## UNIT 5 — HYPOTHESIS TESTING

---

### TOPIC 10: Hypothesis Testing

Hypothesis Testing is a formal statistical procedure for making decisions about population parameters based on sample data.

**Key Terms:**
Null Hypothesis (H0): The statement of no effect, no difference, or the status quo. It is what we assume to be true until evidence proves otherwise. Example: H0: Mean sales = ₹50,000.
Alternative Hypothesis (H1 or Ha): The statement that contradicts H0, representing what we want to prove. Example: H1: Mean sales ≠ ₹50,000.
Level of Significance (α): The probability of rejecting H0 when it is actually true. Commonly set at 0.05 (5%) or 0.01 (1%).
p-value: The probability of obtaining the observed result if H0 is true. If p-value < α, reject H0.

**Type I and Type II Errors:**
Type I Error (α): Rejecting H0 when it is actually TRUE. Also called False Positive. Example: Concluding a new drug works when it actually does not.
Type II Error (β): Failing to reject H0 when it is actually FALSE. Also called False Negative. Example: Concluding a new drug does not work when it actually does.

The relationship: Reducing α (less tolerant of false positives) increases β (more false negatives). There is a trade-off.

**Steps in Hypothesis Testing:**
Step 1: State the null hypothesis (H0) and alternative hypothesis (H1).
Step 2: Select the level of significance (α = 0.05 or 0.01).
Step 3: Choose the appropriate test statistic (Z, t, Chi-square, F).
Step 4: Calculate the test statistic from sample data.
Step 5: Determine the critical value from statistical tables.
Step 6: Compare and decide: If |calculated| > |critical|, reject H0. If |calculated| < |critical|, fail to reject H0.
Step 7: State the conclusion in plain language.

**Z-Test (Large Samples, n > 30, known variance):**
Z = (X̄ − μ) / (σ / √n)
Used for testing population mean when sample size is large.
Critical value at α = 0.05 (two-tailed): ±1.96.
Critical value at α = 0.01 (two-tailed): ±2.58.

**t-Test (Small Samples, n < 30, unknown variance):**
t = (X̄ − μ) / (s / √n)
Degrees of freedom = n − 1.
Critical value depends on degrees of freedom — look up t-table.

**Chi-Square Test (Categorical Data):**
χ² = Σ[(O − E)² / E]
O = Observed frequency, E = Expected frequency.
Used for: Goodness of fit test (does observed match expected?) and Test of independence (are two categorical variables related?).
Degrees of freedom = (rows − 1)(columns − 1) for independence test.

**One-Tailed vs Two-Tailed Tests:**
One-tailed test checks if parameter is greater than OR less than a value (directional). Two-tailed test checks if parameter is simply different from a value (non-directional). Two-tailed is more conservative and more commonly used.

---

### TOPIC 11: Parametric vs Non-Parametric Tests

**Parametric Tests** assume that data follows a specific distribution (usually normal) and use parameters like mean and variance.
Examples: Z-test, t-test, ANOVA, Pearson's correlation.
Conditions: Data is quantitative (interval or ratio scale). Population distribution is known (usually normal). Sample size is adequate.

**Non-Parametric Tests** make no assumptions about the population distribution. They are distribution-free tests.
Examples: Mann-Whitney U test, Kruskal-Wallis test, Spearman's rank correlation, Chi-square test, Sign test.
Conditions: Data is ordinal, nominal, or non-normally distributed. Sample size is small. Population distribution is unknown.

**When to Use Non-Parametric:**
Data is ranked or categorical. Sample is small (n < 30) and non-normal. Outliers are present that would distort parametric tests. Assumptions of parametric tests are violated.

**Advantage of Parametric:** More powerful (more likely to detect real effects) when assumptions are met.
**Advantage of Non-Parametric:** Applicable to a wider range of situations, more robust to outliers.

---

## UNIT 6 — ANOVA (ANALYSIS OF VARIANCE)

---

### TOPIC 12: Two-Way ANOVA — The 15-Mark Case Study Topic

ANOVA is a statistical technique to test whether there are significant differences between the means of three or more groups. It is ALWAYS the 15-mark compulsory case study in Business Statistics.

**Logic of ANOVA:**
If groups truly differ, the variation BETWEEN groups will be much larger than variation WITHIN groups. The F-ratio compares these two sources of variation.

**One-Way ANOVA:** Tests differences based on ONE factor (e.g., which training method gives best results?).
**Two-Way ANOVA (Without Replication):** Tests differences based on TWO factors simultaneously (e.g., which advertising method AND which store gives best sales?). This is the exam version.

**Hypotheses for Two-Way ANOVA:**
H0(Columns): There is no significant difference between column means (Factor 1 — e.g., advertising methods have no effect).
H0(Rows): There is no significant difference between row means (Factor 2 — e.g., stores have no effect).
H1: There IS a significant difference.

**Complete Step-by-Step Solution:**

Step 1: Set up the data table with rows as Factor 1 and columns as Factor 2.

Step 2: Calculate Row Totals (Ri), Column Totals (Cj), and Grand Total (T).

Step 3: Calculate the Correction Factor (CF):
CF = T² / N, where N = total number of observations = rows × columns.

Step 4: Calculate Total Sum of Squares (SST):
SST = Σ(each value²) − CF
Square every individual data value, sum them all, then subtract CF.

Step 5: Calculate Row Sum of Squares (SSR):
SSR = Σ(Ri² / c) − CF
Square each row total, divide by number of columns, sum them all, subtract CF.

Step 6: Calculate Column Sum of Squares (SSC):
SSC = Σ(Cj² / r) − CF
Square each column total, divide by number of rows, sum them all, subtract CF.

Step 7: Calculate Error Sum of Squares (SSE):
SSE = SST − SSR − SSC

Step 8: Calculate Degrees of Freedom:
df(Rows) = r − 1 (r = number of rows)
df(Columns) = c − 1 (c = number of columns)
df(Error) = (r − 1)(c − 1)
df(Total) = N − 1

Step 9: Calculate Mean Squares:
MSR = SSR / df(Rows)
MSC = SSC / df(Columns)
MSE = SSE / df(Error)

Step 10: Calculate F-Ratios:
F(Rows) = MSR / MSE
F(Columns) = MSC / MSE

Step 11: Draw the ANOVA Table:

| Source of Variation | SS | df | MS | F-calculated | F-table |
|---|---|---|---|---|---|
| Rows (Factor 1) | SSR | r−1 | MSR | MSR/MSE | F(α, r−1, (r−1)(c−1)) |
| Columns (Factor 2) | SSC | c−1 | MSC | MSC/MSE | F(α, c−1, (r−1)(c−1)) |
| Error (Residual) | SSE | (r−1)(c−1) | MSE | — | — |
| Total | SST | N−1 | — | — | — |

Step 12: Decision Rule:
If F-calculated > F-table critical value: REJECT H0 (significant difference exists).
If F-calculated < F-table critical value: FAIL TO REJECT H0 (no significant difference).
State the conclusion clearly: "There is [no] significant difference between [rows/columns] at 5% level of significance."

**Worked Example (Typical Exam Format):**

Four stores tested three advertising methods. Sales data (₹ thousands):

| | Method A | Method B | Method C | Row Total |
|---|---|---|---|---|
| Store 1 | 10 | 14 | 12 | 36 |
| Store 2 | 8 | 11 | 9 | 28 |
| Store 3 | 12 | 16 | 14 | 42 |
| Store 4 | 6 | 9 | 7 | 22 |
| Col Total | 36 | 50 | 42 | T = 128 |

N = 12, CF = 128² / 12 = 16384 / 12 = 1365.33

SST = (10²+14²+12²+8²+11²+9²+12²+16²+14²+6²+9²+7²) − 1365.33
= (100+196+144+64+121+81+144+256+196+36+81+49) − 1365.33
= 1468 − 1365.33 = 102.67

SSR = (36²/3 + 28²/3 + 42²/3 + 22²/3) − 1365.33
= (432 + 261.33 + 588 + 161.33) − 1365.33
= 1442.67 − 1365.33 = 77.33

SSC = (36²/4 + 50²/4 + 42²/4) − 1365.33
= (324 + 625 + 441) − 1365.33
= 1390 − 1365.33 = 24.67

SSE = 102.67 − 77.33 − 24.67 = 0.67

| Source | SS | df | MS | F-calc |
|---|---|---|---|---|
| Rows (Stores) | 77.33 | 3 | 25.78 | 25.78/0.11 = 234.4 |
| Columns (Methods) | 24.67 | 2 | 12.33 | 12.33/0.11 = 112.1 |
| Error | 0.67 | 6 | 0.11 | |
| Total | 102.67 | 11 | | |

Since both F-calculated values are very large (> F-table critical values), we REJECT both H0.
Conclusion: There is a significant difference between both stores and advertising methods.

---

## KEY FORMULAS QUICK REFERENCE

| Formula | What It Calculates |
|---|---|
| r = [nΣXY − ΣXΣY] / √{[nΣX²−(ΣX)²][nΣY²−(ΣY)²]} | Karl Pearson's Correlation Coefficient |
| rs = 1 − 6Σd²/[n(n²−1)] | Spearman's Rank Correlation |
| b = [nΣXY − ΣXΣY] / [nΣX²−(ΣX)²] | Regression slope |
| a = Ȳ − bX̄ | Regression intercept |
| Sk = 3(Mean − Median) / SD | Karl Pearson's Skewness |
| Sk = (Q3 + Q1 − 2Q2) / (Q3 − Q1) | Bowley's Skewness |
| Fisher's = √(Laspeyres' × Paasche's) | Ideal Index Number |
| a = ΣY/n, b = ΣXY/ΣX² | Least Squares Trend |
| EMV = Σ(Probability × Payoff) | Decision Tree |
| F = MS(Between) / MS(Within) | ANOVA F-ratio |
| χ² = Σ[(O−E)²/E] | Chi-Square Test |
| Z = (X̄ − μ) / (σ/√n) | Z-Test |
| t = (X̄ − μ) / (s/√n) | t-Test |
| P(A|B) = P(B|A)×P(A) / P(B) | Bayes' Theorem |

---

## STUDY STRATEGY

For Section A: Master skewness, index numbers, correlation, regression, trend line, and hypothesis testing. Each 5-mark answer needs a definition, 4–6 key points, formula, and one example. Target 20–23/25.

For Section B: Focus on Decision Tree (with full numerical), Index Numbers (with TRT and FRT verification), Regression (full calculation), and Hypothesis Testing (step-by-step). Target 25–28/30.

For Section C (ANOVA): Always Two-Way ANOVA. Practice the complete 12-step procedure. Write all hypotheses, show every calculation, draw the full ANOVA table, and state a clear conclusion. Target 12–14/15.

Total target: 57–65/70.
