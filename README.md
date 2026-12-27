MIS Analysis
Financial and operational analysis of management information system (MIS) data for a resource-based services business. The project uses exploratory data analysis, statistical inference and predictive modelling to identify business risks, evaluate performance and support data-driven decisions.
Project Objectives
- Evaluate revenue, resource costs, gross margin and budget variance.
- Identify profitable customers, customer concentration and loss-making assignments.
- Analyse resource utilization and attendance data quality.
- Investigate invoice issuance delays and historical delay patterns.
- Test hypotheses about utilization, profitability and invoice delays.
- Segment customers using transparent financial, invoicing and data-quality review rules.
- Assess the feasibility of predicting invoice issuance delays and customer payment delays.
- Compare gross margin forecasting methods against simple historical benchmarks.
- Design a prospective A/B experiment to evaluate improvements in the invoicing process.
Methodology
1. Data understanding and preprocessing: Data quality checks, missing-value handling, duplicate assessment, date conversion and financial reconciliation.
2. Exploratory data analysis: Financial trends, profitability, outliers, customer concentration and operational metrics.
3. Feature engineering: Customer-month aggregation, weighted utilization, invoice-delay indicators and historical lag features.
4. Statistical analysis: Descriptive statistics, Pareto analysis, customer-cluster bootstrap, Spearman rank correlation, paired sign test and Holm adjustment.
5. Predictive modelling: Logistic Regression for exploratory invoice-delay prediction; persistence, historical mean and Ridge Regression for gross margin forecasting.
6. Model evaluation: Chronological validation using Brier score, average precision and ROC-AUC where applicable, and MAE, RMSE and WAPE for forecasting.
7. Business recommendations: Interpret results, prioritize exceptions and identify opportunities for further analysis.
Key Findings
- Gross margin fell below the reported budget despite a higher margin percentage.
- Profit contribution was concentrated among a small number of customers, while profitable accounts also contained loss-making assignments.
- Invoice issuance delays and incomplete attendance records highlighted opportunities for operational review.
- The exploratory hypothesis tests did not establish statistically significant relationships or changes at the 5% level.
- Persistence outperformed Ridge Regression on the selected forecasting error metric.
- Invoice-delay classification requires further validation. Actual payment-delay prediction requires linked invoice due dates and payment receipts.
- A/B testing was designed as a future experiment; no randomized intervention was conducted.
Repository Structure
Mis_analysis/
├── README.md
├── MIS_Objective_Wise_Statistical_Analysis.ipynb
└── MIS_Project_Objective_Wise_Business_Report.docx
- [Jupyter Notebook](MIS_Objective_Wise_Statistical_Analysis.ipynb): Complete objective-wise analysis, visualizations, statistical tests and model evaluation.
- [Project Report](MIS_Project_Objective_Wise_Business_Report.docx): Business context, methodology, results, interpretations, limitations and actionable recommendations.
Technologies Used
Python, Pandas, NumPy, Matplotlib, SciPy, scikit-learn, openpyxl and Jupyter Notebook.
