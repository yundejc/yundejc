# Hi, I’m Yunde Chen

I study agronomy and biostatistics at National Taiwan University. I’m interested in how schools use predictions to decide who gets support, especially when they can’t reach everyone.

## Featured research

### [Who gets an outreach slot?](https://github.com/yundejc/student-withdrawal-prediction)

If a university can contact **866 of 8,663 students**, should it rank everyone together or reserve some places for each course?

I compared both approaches using historical Open University data. Reserving 216 places across courses brought all seven courses into the outreach list, up from six. The share of places going to the two most represented courses fell from **93.53% to 84.64%**. The two rules identified similar numbers of students who later withdrew (331 vs. 334).

One result changed how I evaluate models: after I removed repeated activity records and retrained the model, **142 students were replaced** on the hybrid list. Both versions still identified 334 students who later withdrew. Looking only at that total would have hidden who changed places.

[Four-page study](https://github.com/yundejc/student-withdrawal-prediction/blob/main/reports/Withdrawal_Study.pdf) · [One-page brief](https://github.com/yundejc/student-withdrawal-prediction/blob/main/reports/MSEDS_Portfolio.pdf) · [Analysis notebook](https://github.com/yundejc/student-withdrawal-prediction/blob/main/analysis.ipynb)

## Other projects

- **[Airfare pricing and purchase timing](https://github.com/yundejc/airfare-pricing-analysis)** — I analyzed 300,153 Indian domestic fares and tested a random forest on flight numbers excluded from training. In a historical simulation, model-guided booking produced a 10.21% lower average fare than random timing. [Tableau dashboards](https://public.tableau.com/app/profile/.78083245)
- **[Graduate Program Intelligence Platform](https://github.com/yundejc/graduate-program-intelligence-platform)** — To compare programs that share prerequisites, I built a six-table SQLite database and wrote SQL queries to compare tuition and admissions requirements.

**Tools:** Python · R · SQL (SQLite) · Tableau
