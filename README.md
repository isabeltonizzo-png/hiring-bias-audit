# Auditing Algorithmic Bias in Hiring: Humans vs. Algorithms

A bias audit comparing one human recruiter and four hiring algorithms on age and gender, using a simulated dataset where each candidate's true value to the company is known.

![Equal opportunity chart](equal_opportunity.png)

## Key findings
- The **human expert** was the only decision-maker that was both accurate and fair across age and gender.
- **Algorithm A3** strongly favours candidates under 30: qualified under-30s were hired 94% of the time, qualified over-30s only 49% (Fisher p < 0.001).
- **Algorithm A4**, designed to favour women, overcorrects: 33% of qualified men hired vs. 87% of qualified women (p < 0.001).
- **The four-fifths rule alone is misleading:** even hiring purely on merit would fail it. Equal selection rates do not mean fairness, and unequal rates do not mean discrimination.

## Why it matters
Under the EU AI Act, AI systems used in recruitment are classified as high-risk (Annex III) and must be examined for bias (Art. 10). This project shows what such an examination looks like in practice, and why the choice of fairness metric matters.

## What I did
1. **Verified the data documentation:** the definition of merit was stricter than described (expected profit ≥ €5,000, not just "positive value").
2. **Measured fairness with several metrics:** selection rates and disparate impact (four-fifths rule), true positive rates (equal opportunity), false positive rates (equalized odds).
3. **Tested statistical significance** with Fisher's exact test, discussing statistical power and multiple comparisons.
4. **Drew governance implications** for organisations deploying hiring algorithms.

## Files
- `bias_audit_hiring.ipynb` – full analysis (Python, pandas, matplotlib, SciPy)
- `equal_opportunity.png` – summary chart
- `Bias_audit_hiring.pdf` – printable version

## Data
[Fairness Recruitment Dataset](https://www.kaggle.com/datasets/ictinstitute/utrecht-fairness-recruitment-dataset/data), Utrecht University (Kaggle). The dataset is not included in this repository: download it from Kaggle and upload `2025-fairness-recruitment-dataset.csv` to run the notebook.

## Limitations
Simulated data, small sample (225 candidates, 75 qualified), and merit defined only as profit. See section 6 of the notebook.

## Author
**Isabel Tonizzo Rodriguez** – background in recruitment and personnel selection, now focusing on AI governance and responsible AI in HR.
[LinkedIn](https://www.linkedin.com/in/isabel-tonizzo)
