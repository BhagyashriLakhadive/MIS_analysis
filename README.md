# Financial & Operational MIS Analysis

An objective-wise study of management information system (MIS) data for a resource-based services business, covering financial performance, statistical inference and predictive feasibility.

## Objectives and methods

| Objective | Approach |
| --- | --- |
| Financial performance | Revenue, resource cost, weighted gross margin and budget variance |
| Customer profitability | Pareto analysis and margin erosion |
| Resource utilization | Weighted attendance and data coverage |
| Invoice issuance | Observed delay frequency and customer-cluster bootstrap |
| Statistical inference | Spearman correlation, paired sign test and Holm adjustment |
| Customer review | Transparent financial, invoice and data-quality flags |
| Invoice delay likelihood | Chronological Logistic Regression evaluation against prevalence |
| Payment delay likelihood | Data requirements and proposed modelling approach |
| Margin forecasting | Persistence, historical mean and Ridge Regression |
| A/B testing | Prospective invoicing experiment design and illustrative power planning |

## Key findings

- Gross margin was below the reported budget despite a higher margin percentage.
- Customer concentration and negative-margin assignments highlighted review priorities.
- The exploratory statistical tests did not reject their null hypotheses at 5%.
- Persistence outperformed Ridge Regression on the selected development forecast metric (MAE).
- The invoice-delay classifier requires validation on additional mature positive and negative events. Payment-delay modelling needs invoice-linked due dates and receipts.
- The A/B test is a prospective design, not an executed intervention.

## Deliverables

- [Executed Jupyter notebook](Financial_MIS_Statistical_Analysis.ipynb) — data preparation, EDA, models, evaluation and interpretation.
- [Business report](MIS_Project_Objective_Wise_Business_Report.docx) — objective-wise findings, limitations and decision recommendations.

## Reproduce

Create a virtual environment and install the dependencies:

```bash
python -m pip install -r requirements.txt
jupyter notebook Financial_MIS_Statistical_Analysis.ipynb
```

An authorized copy of `MIS Report 25-26.xlsx` is required beside the notebook. The original workbook is not distributed. Existing notebook outputs describe the original reporting snapshot; they are not independently reproducible without the source workbook and must not be treated as conclusions about a different dataset.

A separate [synthetic financial MIS dashboard case study](https://github.com/BhagyashriLakhadive/projects/tree/main/portfolio-case-studies/mis-predictive-analytics-dashboard/) demonstrates forecasting and decision support without confidential records; it is not a reproduction of the original MIS results.

## Data and limitations

The raw workbook is excluded for confidentiality. Reported values are internal MIS measures, not audited financial statements. Issuance delay is not actual payment delay. Forecasting and classification results are exploratory; no causal effect, production deployment or actual A/B test is claimed.

**Author:** Bhagyashri Lakhadive
