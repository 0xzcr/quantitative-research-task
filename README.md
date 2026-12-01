## JPMorgan Chase & Co. Quantitative Research Virtual Experience Program  
**May 2026**

Completed a job simulation focused on quantitative research, credit risk analysis, and predictive modeling in financial systems. Worked on analyzing a portfolio of loans to estimate customer probability of default (PD) using data-driven approaches commonly applied in quantitative finance and risk management.

### Key Work
- Performed exploratory analysis on loan and customer credit data to identify risk-related patterns and indicators  
- Estimated probability of default for borrowers based on financial and credit-related attributes  
- Applied dynamic programming techniques to optimize the conversion of continuous FICO credit scores into categorical risk segments  
- Developed logic for grouping credit scores into buckets that maximize predictive performance for default estimation  
- Utilized Python-based data analysis workflows for preprocessing, modeling, and evaluation  
- Worked with concepts related to credit risk modeling, financial analytics, and quantitative decision-making  

### Skills & Concepts
`Python` `Quantitative Research` `Credit Risk Modeling` `Probability of Default (PD)` `Dynamic Programming` `Data Analysis` `Financial Analytics` `Predictive Modeling`

### The tasks

| Task | My work | Reference answer | What it does |
|---|---|---|---|
| 1. Natural gas prices | [natural_gas_data.ipynb](natural_gas_data.ipynb) | [task1_sample.py](task1_sample.py) | fits a linear trend plus a yearly sine to monthly prices (Oct 2020 – Sep 2024), so a price can be estimated for any date and extrapolated a year ahead |
| 2. Storage contract pricing | [task_2_contracts.ipynb](task_2_contracts.ipynb) | | values a gas storage contract from injection and withdrawal dates, volumes, storage and injection costs |
| 3. Probability of default | [task_3_.ipynb](task_3_.ipynb) | [task3_solution.py](task3_solution.py) | logistic regression on debt-to-income, payment-to-income, credit lines, years employed and FICO; expected loss = PD × (1 − recovery) × exposure |
| 4. FICO bucketing | [task_4_solution.ipynb](task_4_solution.ipynb) | [task4_solution.py](task4_solution.py) | dynamic programming over FICO scores to pick 10 buckets that maximise the log-likelihood of the observed defaults |

The reference scripts run from any directory:

```bash
python3 -m venv .venv && .venv/bin/pip install pandas numpy scikit-learn matplotlib
.venv/bin/python task3_solution.py   # coefficients, error rate 0.37%, AUC 0.99 (in-sample)
.venv/bin/python task4_solution.py   # log-likelihood -4217.82, boundaries 850 753 752 732 696 649 611 580 552 520 300
```
