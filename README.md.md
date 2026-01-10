\# Causal Impact of Minimum Wage on Unemployment 🇺🇸

\### 📊 A Causal Inference Project using Two-Way Fixed Effects (TWFE)

\![Python\](https://img.shields.io/badge/Python-3.9%2B-blue)
\![Status\](https://img.shields.io/badge/Status-Completed-success)

\## 📝 Abstract This project estimates the causal effect of minimum wage
increases on state-level unemployment rates in the US (2000--2020).
Using a \*\*Two-Way Fixed Effects (TWFE)\*\* model to control for
unobserved state heterogeneity and national economic shocks, we find a
statistically significant but economically small impact: a \*\*\$1 wage
increase\*\* is associated with a \*\*0.0496 percentage point
increase\*\* in unemployment.

\## 👥 Contributors This project was a collaborative effort focusing on
rigorous causal methodology.

\| Team Member \| Role & Contributions \|
\|\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|
\| \*\*\[Your Name\]\*\* \| \*\*Lead Modeler & Causal Design:\*\*
Defined the Causal DAG, implemented the Fixed Effects estimation, and
conducted sensitivity checks. \| \| \*\*\[Partner Name\]\*\* \| \*\*Data
Engineer & Visualization:\*\* Built the ETL pipeline to merge disparate
government datasets and developed the Parallel Trends validation plots.
\|

\## 🛠️ Methodology We followed a strict causal inference framework: 1.
\*\*DAG Construction:\*\* Mapped confounders (GDP, Population) to
identify open backdoor paths. 2. \*\*Panel Data Construction:\*\* Merged
State Minimum Wage history with BLS Unemployment data (\$N \\approx
1000\$). 3. \*\*Identification Strategy:\*\* \* \*\*Naive OLS:\*\*
Baseline for comparison. \* \*\*Fixed Effects (TWFE):\*\* \$Y\_{it} =
\\beta T\_{it} + \\alpha_i + \\delta_t + \\epsilon\_{it}\$ 4.
\*\*Validation:\*\* Checked Parallel Trends assumption visually.

\## 📉 Key Results \| Model \| Coefficient (Impact of \$1 Hike) \|
Interpretation \|
\|\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|
\| \*\*Naive OLS\*\* \| \`+0.XXXX\` (Biased) \| Likely confounded by
state wealth. \| \| \*\*Fixed Effects\*\* \| \*\*\`+0.0496\`\*\* \|
\*\*Causal Estimate.\*\* Small but positive impact. \|

\> \*Interpretation:\* The disemployment effect of minimum wage is
present but modest. A \$1 hike does not lead to catastrophic job loss,
aligning with Card & Krueger (1994) and Dube et al. (2010).

\## 🚀 How to Run 1. Clone the repo: \`\`\`bash git clone
https://github.com/yourusername/minimum-wage-causal-impact.git
