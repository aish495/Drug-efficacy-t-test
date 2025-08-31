Drug Efficacy Analysis using Independent t-test

Project Overview

This project evaluates whether Drug A is more effective than Drug B in reducing systolic blood pressure (mmHg).
Using a simulated clinical trial dataset, we apply inferential statistics to test the hypothesis and measure effect size.

Dataset

Number of patients per group: 50

Drug A: Mean reduction = 12 mmHg (SD = 5)

Drug B: Mean reduction = 8 mmHg (SD = 5)

Dataset is simulated to mimic real clinical trial conditions.

Methods

Descriptive Statistics

Mean, Standard Deviation, Boxplots, Histograms

Inferential Statistics

Independent Samples t-test

95% Confidence Interval for mean difference

Effect size (Cohen’s d)

Visualization

Boxplot with individual patient outcomes

Distribution comparison


Results

t-test statistic ≈ X.XXX (see notebook for exact value)

p-value < 0.05 → statistically significant

Mean difference: ~4 mmHg (Drug A better)

95% CI: [Lower, Upper]

Cohen’s d: ~0.8 → large effect size


Interpretation

The results suggest that Drug A leads to a significantly greater reduction in systolic blood pressure compared to Drug B.
From a clinical perspective, this implies that Drug A may be the more effective treatment option.

Tools & Libraries

Python (NumPy, Pandas, SciPy)

Seaborn & Matplotlib (for visualization)
