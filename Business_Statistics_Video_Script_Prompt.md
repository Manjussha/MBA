# Business Statistics — Video Generation Prompt
## Use this prompt with: Sora, Runway, HeyGen, Synthesia, InVideo, or any AI video tool

---

## MASTER PROMPT (Copy this entire block)

```
Create a detailed educational video titled "Business Statistics Complete Revision for MBA Exam — All Topics Explained with Solved Numericals"

TARGET AUDIENCE: MBA students appearing for Business Statistics exam tomorrow. They need exam-focused, fast-paced, clear explanations with solved numerical examples.

TONE: Confident, encouraging, exam-focused. Like a professor doing a last-minute revision class. Use simple language. Avoid jargon without explanation.

DURATION: 45–60 minutes total (can be split into chapters)

VISUAL STYLE: Clean whiteboard/blackboard style. Blue and white color scheme. Formulas appear with animation. Tables are built step by step. Use red highlights for key terms and final answers.

---

CHAPTER 1 — INTRODUCTION (2 minutes)
Script: "Welcome to your Business Statistics complete revision. Today's exam has 3 sections — 5-mark short answers, 10-mark long answers, and a compulsory 15-mark Two-Way ANOVA case study. I will cover every guaranteed topic with solved examples. Let's start."
Show: Exam pattern table (Section A: 7 questions answer 5 × 5 = 25 marks | Section B: 4 questions answer 3 × 10 = 30 marks | Section C: compulsory ANOVA = 15 marks). Probability forecast table showing which topics appeared in 2024 and 2025.

---

CHAPTER 2 — SKEWNESS AND ASYMMETRIC DISTRIBUTION (6 minutes)
Script: "This question appeared in BOTH 2024 and 2025 — it is virtually guaranteed. Let me explain all three types clearly."

Explain: Symmetric distribution — bell curve, Mean = Median = Mode. Draw a bell curve. Positively Skewed (Right Skewed) — tail goes right, Mean greater than Median greater than Mode, example income distribution in India where most earn moderate income but few billionaires pull the mean up. Draw the right-skewed curve. Negatively Skewed (Left Skewed) — tail goes left, Mean less than Median less than Mode, example age at retirement where most retire at 58-60 but some retire early. Draw the left-skewed curve.

Show formulas: Karl Pearson's Coefficient = 3 times (Mean minus Median) divided by Standard Deviation. Bowley's Coefficient = (Q3 plus Q1 minus 2 times Q2) divided by (Q3 minus Q1). Range is negative 1 to positive 1.

Solved example: Mean = 50, Median = 48, SD = 10. Karl Pearson's Sk = 3(50-48)/10 = 6/10 = 0.6. Positively skewed. Interpretation: distribution is moderately positively skewed.

---

CHAPTER 3 — MEASURES OF CENTRAL TENDENCY (5 minutes)
Script: "Mean, Median, Mode — the three pillars. You must know their formulas and the relationship between them."

Arithmetic Mean: Sum of all values divided by n. For grouped data: Sum of (frequency times midpoint) divided by sum of frequencies. Affected by outliers.

Median: Middle value. For grouped data: L plus [(N/2 minus CF) divided by f] times h. Not affected by outliers.

Mode: Most frequent value. For grouped data: L plus [(f1 minus f0) divided by (2f1 minus f0 minus f2)] times h.

Relationship Table:
- Symmetric: Mean = Median = Mode
- Positive skew: Mean greater than Median greater than Mode
- Negative skew: Mean less than Median less than Mode
- Empirical formula: Mode = 3 Median minus 2 Mean

Solved example using grouped data to find mean, median, mode from a frequency table with 5 class intervals.

---

CHAPTER 4 — CORRELATION ANALYSIS (7 minutes)
Script: "Correlation appeared in both years. You need to know the theory AND be able to calculate r from a numerical table."

Types of Correlation:
- By direction: Positive (both increase together, example advertising and sales), Negative (one increases as other decreases, example price and demand), Zero (no relationship)
- By number: Simple (two variables), Multiple (one dependent, two or more independent), Partial (two variables controlling others)
- By linearity: Linear vs Curvilinear

Karl Pearson's Formula: r = [n times sum of XY minus sum of X times sum of Y] divided by square root of {[n times sum of X squared minus sum of X squared] times [n times sum of Y squared minus sum of Y squared]}

Interpretation scale: r = plus 1 means perfect positive, r = minus 1 means perfect negative, r = 0 means no correlation, absolute r between 0.7 and 1 means strong, between 0.3 and 0.7 means moderate, below 0.3 means weak.

Spearman's Rank Correlation: rs = 1 minus [6 times sum of d squared] divided by [n times (n squared minus 1)]. Used for ranked data.

CRITICAL WARNING: Correlation does NOT imply causation. Example: Ice cream sales and drowning rates are positively correlated — both caused by summer heat, not by each other.

Full Numerical Example:
X values: 2, 4, 6, 8, 10 (Advertising in thousands)
Y values: 5, 10, 12, 16, 17 (Sales in thousands)
Build the complete calculation table showing X, Y, X squared, Y squared, XY.
Sum of X = 30, Sum of Y = 60, Sum of X squared = 220, Sum of Y squared = 814, Sum of XY = 420, n = 5.
Calculate step by step: numerator = 5 times 420 minus 30 times 60 = 2100 minus 1800 = 300.
Denominator = square root of (200 times 470) = square root of 94000 = 306.6.
r = 300 divided by 306.6 = 0.978. Very strong positive correlation.

---

CHAPTER 5 — REGRESSION ANALYSIS (6 minutes)
Script: "Regression goes hand in hand with correlation. Correlation tells you the relationship exists. Regression tells you the exact equation so you can predict future values."

Simple Linear Regression: Y = a plus bX
b = [n times sum of XY minus sum of X times sum of Y] divided by [n times sum of X squared minus sum of X squared]
a = Y-bar minus b times X-bar

Coefficient of Determination R squared = r squared. Tells the percentage of variation in Y explained by X.

Difference table: Correlation measures degree and direction vs Regression establishes equation for prediction. Correlation is symmetric vs Regression is asymmetric. Correlation cannot predict vs Regression can predict.

Continuing the numerical from Chapter 4:
b = 300 divided by 200 = 1.5
X-bar = 6, Y-bar = 12
a = 12 minus 1.5 times 6 = 12 minus 9 = 3
Regression equation: Y = 3 plus 1.5X
Prediction: If advertising = 12 thousand, Sales = 3 plus 1.5 times 12 = 21 thousand rupees.

---

CHAPTER 6 — INDEX NUMBERS AND FISHER'S IDEAL INDEX (8 minutes)
Script: "Index numbers appeared in both 2024 and 2025. The numerical must include Laspeyres, Paasche, Fisher's, and verification of BOTH tests."

What are index numbers: Statistical measures showing relative change in price or quantity over time, expressed as percentage of base period.

Notation: P0 = base year price, P1 = current year price, Q0 = base year quantity, Q1 = current year quantity.

Laspeyres' Index (base year weights): Sum of P1Q0 divided by Sum of P0Q0 times 100. Tends to overstate price increases.

Paasche's Index (current year weights): Sum of P1Q1 divided by Sum of P0Q1 times 100. Tends to understate price increases.

Fisher's Ideal Index = square root of (Laspeyres times Paasche) times 100. Called Ideal for 4 reasons: geometric mean of both, satisfies TRT, satisfies FRT, free from bias.

Time Reversal Test: P01 times P10 must equal 1. Fisher's satisfies this.

Factor Reversal Test: Price index times Quantity index must equal value ratio (Sum of P1Q1 divided by Sum of P0Q0). Fisher's satisfies this.

Full Numerical: 4 commodities (Rice, Wheat, Dal, Oil) with base year and current year prices and quantities given. Build the 8-column table: Item, P0, Q0, P1, Q1, P1Q0, P0Q0, P1Q1, P0Q1. Calculate all four column totals. Find Laspeyres = 127.17, Paasche = 127.14, Fisher's = 127.15. Verify TRT: P01 times P10 = 1. Verify FRT: product equals value ratio. Conclude: prices have risen by 27.15 percent.

---

CHAPTER 7 — TREND ANALYSIS — LEAST SQUARES METHOD (5 minutes)
Script: "This appeared in both years. It is a straightforward numerical if you remember the coding trick."

Trend equation: Y = a plus bX where a = sum of Y divided by n and b = sum of XY divided by sum of X squared.

The key: Code X values so sum of X = 0. For odd n: middle year gets 0, previous years get minus 1, minus 2 etc, future years get plus 1, plus 2 etc. For even n: use minus 1, minus 3, minus 5 and plus 1, plus 3, plus 5.

Steps:
1. List years and Y values
2. Code X so sum of X = 0
3. Calculate XY and X squared for each row
4. Find column totals
5. Calculate a and b
6. Write equation
7. Forecast by substituting future X values

Full Numerical: 5 years of sales data (2019-2023). Build complete table. Calculate a = 100, b = 10. Equation: Y = 100 plus 10X. Forecast 2024 (X = 3): Y = 130 units. Forecast 2025 (X = 4): Y = 140 units.

---

CHAPTER 8 — PROBABILITY AND BAYES' THEOREM (5 minutes)
Script: "Bayes' Theorem updates probability based on new evidence. Always use the tabular method in exams."

Basic rules: Addition rule, Multiplication rule, Complementary rule, Conditional probability.

Bayes' Theorem: P(Ai given B) = P(B given Ai) times P(Ai) divided by sum of [P(B given Aj) times P(Aj)] for all j.

Prior probability = before evidence. Posterior probability = after evidence. Likelihood = probability of evidence given hypothesis.

Full Numerical (Classic Factory Example): Three machines A, B, C producing 30%, 45%, 25% of output. Defect rates 2%, 3%, 5%. A defective item is found. What is probability it came from Machine B?

Build table showing: Machine, P(Machine), P(Defect given Machine), Product. Sum products to get total P(Defective) = 0.032. P(B given Defective) = 0.0135 divided by 0.032 = 42.19%.

---

CHAPTER 9 — HYPOTHESIS TESTING (5 minutes)
Script: "Know the 6-step procedure, the two types of errors, and when to use Z versus t versus chi-square."

Null Hypothesis H0: no effect, assumed true. Alternative Hypothesis H1: contradicts H0.

Type I Error: Reject H0 when it is TRUE. Alpha. False Positive. Type II Error: Accept H0 when it is FALSE. Beta. False Negative. Trade-off: reducing one increases the other.

6 Steps: State hypotheses. Choose alpha (0.05 or 0.01). Choose test (Z, t, chi-square, F). Calculate test statistic. Find critical value. Compare and conclude.

Z-test: large sample n greater than 30. Z = (X-bar minus mu) divided by (sigma divided by square root of n). Critical values: plus minus 1.96 at 5%, plus minus 2.58 at 1%.

t-test: small sample n less than 30. t = (X-bar minus mu) divided by (s divided by square root of n). Degrees of freedom = n minus 1.

Chi-square test: categorical data. Chi-square = sum of [(O minus E) squared divided by E]. df = (rows minus 1) times (columns minus 1).

---

CHAPTER 10 — DECISION TREE ANALYSIS (6 minutes)
Script: "Decision trees appeared in both years. Draw the tree, assign probabilities, calculate EMV by rolling back from right to left."

Components: Decision Node shown as square where you make a choice. Chance Node shown as circle where outcomes occur. Branches with probabilities that must sum to 1. Terminal nodes with payoffs. EMV = sum of (probability times payoff) at each chance node.

Rollback Method: Always work from right (payoffs) to left (decisions). At chance nodes calculate EMV. At decision nodes select the highest EMV branch.

Full Numerical: Two options — Open Premium Showroom (cost 15 lakhs, 70% chance success earning 25 lakhs profit, 30% chance failure with sub-option of subletting: 80% chance earning 6 lakhs, 20% earning nothing) versus Factory Outlet (cost 2 lakhs, 50% chance earning 10 lakhs, 50% earning nothing).

Step by step:
Showroom failure EMV = (0.80 times 6 lakhs) + (0.20 times 0) = 4.8 lakhs.
Showroom total EMV = (0.70 times 25) + (0.30 times 4.8) minus 15 = 17.5 plus 1.44 minus 15 = 3.94 lakhs.
Outlet EMV = (0.50 times 10) + (0.50 times 0) minus 2 = 5 minus 2 = 3 lakhs.
Decision: Choose Showroom with higher EMV of 3.94 lakhs.

---

CHAPTER 11 — TWO-WAY ANOVA (12 minutes — the most important chapter)
Script: "This is ALWAYS the 15-mark compulsory case study. Never skip it. Follow these 11 steps exactly and you will get 12 to 14 marks."

What is ANOVA: Analysis of Variance. Tests whether means of 3 or more groups are significantly different. Logic: if groups truly differ, variation BETWEEN groups will be larger than variation WITHIN groups.

Two-Way ANOVA Without Replication: Tests two factors simultaneously. Rows = Factor 1, Columns = Factor 2.

HYPOTHESES (always write these first):
H0 for Columns: No significant difference between column means (Factor 1 has no effect).
H0 for Rows: No significant difference between row means (Factor 2 has no effect).
H1: Significant difference exists.

THE 11 STEPS:
Step 1: Set up data table with row totals, column totals, grand total T, N = rows times columns.
Step 2: CF = T squared divided by N.
Step 3: SST = sum of all values squared minus CF.
Step 4: SSR = sum of (Row Total squared divided by number of columns) minus CF.
Step 5: SSC = sum of (Column Total squared divided by number of rows) minus CF.
Step 6: SSE = SST minus SSR minus SSC.
Step 7: df(Rows) = r minus 1. df(Columns) = c minus 1. df(Error) = (r minus 1) times (c minus 1). df(Total) = N minus 1.
Step 8: MSR = SSR divided by df(Rows). MSC = SSC divided by df(Columns). MSE = SSE divided by df(Error).
Step 9: F(Rows) = MSR divided by MSE. F(Columns) = MSC divided by MSE.
Step 10: Draw complete ANOVA table with all sources, SS, df, MS, F-calculated, F-table.
Step 11: Compare F-calculated with F-table. If F-calculated greater than F-table: Reject H0 (significant difference). Write two conclusions — one for rows, one for columns.

Full Numerical: 3 regions × 4 advertising methods. Complete step by step calculation showing CF = 1633.33, SST = 58.67, SSR = 36.17, SSC = 20.67, SSE = 1.83. Complete ANOVA table. F(Regions) = 59.30 which is greater than F-table 5.14 so regions are significant. F(Methods) = 22.59 which is greater than F-table 4.76 so methods are significant.

---

CLOSING (2 minutes)
Script: "You now have everything you need for tomorrow's exam. Remember: Section A — choose 5, do skewness, trend line, index numbers, hypothesis, Bayes. Section B — choose 3, do Fisher's Index numerical, Decision Tree, and Correlation plus Regression. Section C — ANOVA is compulsory, spend 45 minutes on it, follow the 11 steps, show all calculations, write two conclusions. You will score 60 plus out of 70. All the best!"

Show: Final formula sheet with all key formulas. Time budget for the 3-hour exam.

---

END OF SCRIPT

PRODUCTION NOTES:
- Use green checkmark animations when a formula is correctly applied
- Use red X when showing common mistakes to avoid
- Add a progress bar showing chapter completion
- Show a running formula reference panel on the right side of screen
- Use slow reveal animations for calculation tables — build each row one by one
- Add a "EXAM TIP" banner for exam-specific advice
- Background music: soft, focused study music at low volume
- Narration speed: slightly slower than normal speech for numerical explanations
```

---

## SHORTER PROMPTS BY CHAPTER (for individual topic videos)

### For Skewness Video:
```
Create a 6-minute educational video on "Skewness and Asymmetric Distribution for MBA Statistics Exam". Show three types: symmetric, positive skew, negative skew with animated curves. Explain Karl Pearson's formula Sk = 3(Mean-Median)/SD and Bowley's formula Sk = (Q3+Q1-2Q2)/(Q3-Q1). Include one solved numerical. Use blue-white whiteboard style. Exam-focused tone.
```

### For ANOVA Video:
```
Create a 15-minute step-by-step tutorial on "Two-Way ANOVA for MBA Statistics Exam". This is always the 15-mark compulsory case study. Show all 11 steps: stating hypotheses, correction factor CF=T²/N, SST, SSR, SSC, SSE, degrees of freedom, mean squares MSR/MSC/MSE, F-ratios, complete ANOVA table, and two conclusions. Solve a complete numerical example with 3 rows and 4 columns. Show each formula appearing and each arithmetic step. Whiteboard style. Slow narration for the numerical.
```

### For Fisher's Index Number Video:
```
Create an 8-minute video on "Fisher's Ideal Index Number for MBA Statistics Exam". Explain Laspeyres formula ΣP1Q0/ΣP0Q0×100, Paasche formula ΣP1Q1/ΣP0Q1×100, Fisher's = √(L×P)×100. Explain why it's called Ideal (4 reasons). Verify Time Reversal Test P01×P10=1 and Factor Reversal Test P01×Q01=ΣP1Q1/ΣP0Q0. Solve a complete 4-commodity numerical showing the 8-column table. Exam-focused, whiteboard style.
```

### For Decision Tree Video:
```
Create a 6-minute video on "Decision Tree Analysis and EMV for MBA Statistics Exam". Explain components: decision node (square), chance node (circle), branches, terminal nodes, EMV formula = Σ(Probability × Payoff). Show rollback method — work right to left. Solve a complete example with two options, multiple chance nodes. Animated tree drawing with probabilities appearing on branches. Show final comparison table and decision statement.
```

### For Correlation and Regression Video:
```
Create a 10-minute video on "Correlation and Regression Analysis for MBA Statistics Exam". Cover types of correlation, Karl Pearson's formula r = [nΣXY-ΣXΣY]/√{[nΣX²-(ΣX)²][nΣY²-(ΣY)²]}, interpretation scale from -1 to +1, Spearman's rank correlation rs=1-6Σd²/[n(n²-1)]. Then regression Y=a+bX, how to calculate a and b, R² interpretation. Solve one complete numerical for both r and regression equation from the same dataset. End with comparison table: Correlation vs Regression differences.
```

---

## RECOMMENDED AI VIDEO PLATFORMS

| Platform | Best For | Prompt Type |
|---|---|---|
| InVideo AI | Full lecture video | Use the master prompt above |
| HeyGen | Avatar teacher presenting | Use chapter-by-chapter prompts |
| Synthesia | Professional classroom feel | Use chapter-by-chapter prompts |
| Sora (OpenAI) | Visual animations + explanations | Use per-topic shorter prompts |
| Runway Gen-3 | Visual style, animations | Use for formula animation sections |
| Pictory AI | Converting text to video | Paste the script sections directly |

## HOW TO USE

1. Copy the **Master Prompt** (the big block) into your AI video tool
2. OR use individual **Chapter Prompts** for shorter topic-specific videos
3. For best results: generate one chapter at a time, then combine
4. Add your own voice narration over generated visuals for best quality
5. Use the formula sheet at the end as a thumbnail/cover slide
