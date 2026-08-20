# Bank Loan Analysis
Author: Faris Akram
Date: 14/12/2025

# Introduction
This report presents a comprehensive analysis of the loan portfolio for the period of FY2021, using data extracted and modeled in Microsoft Power BI. The analysis focuses on key credit risk indicators and performance metrics essential for strategic lending decisions and portfolio management.

# Case Scenario
The lending institution aims to optimize its credit portfolio and reduce exposure to high-risk segments. As a Junior Data Analyst, my goal is to provide actionable insights into loan performance by isolating variables that significantly contribute to loan default. This analysis supports the Head of Lending in making data-driven decisions on underwriting criteria, pricing, and resource allocation for collections.

# Main Goal
To leverage data visualization and financial modeling (DAX) to identify and quantify the primary drivers of Defaulted Loan Issuance and to calculate the bank’s Total Interest Income and Net Loan Loss across various borrower segments.

# Executive Summary
This report analyzes the credit performance of a synthetic loan portfolio comprising 38,576 total applications originated during 2021. The analysis focuses on key financial performance metrics and the Loan Performance Status (Good vs. Bad Loan) as categorized by several risk parameters, including Loan Classification Category, geographic State, Home Ownership status, loan term, and Applicant Job Tenure.

The analysis primarily aims to quantify the relationship between these parameters and the Total Principal Disbursed versus the Total Collections Value to inform strategic lending decisions.

# Key Findings
1) **Overall Financial Performance:** The portfolio generated $37.4 million in Total Interest Income (gross earnings). However, the total Loan Loss Amount (principal lost from defaults) was $65.53 million. The total The successful lending segment generated enough profit to fully absorb the losses from defaulted loans, resulting in a net profitable lending portfolio.

2) Defaulted Loan Issuance Rate: The overall default rate is 13.82%. This means that for every 100 loans completed, approximately 13 resulted in a total loss of principal. Highest Risk by Credit Use Case (Loan Purpose). The riskiest purpose is 'moving', with a staggering 51.37% Principal Loss Rate. This is followed by 'small business' (49.61%) and 'medical' (49.61%).
* Insight: The bank is severely underpricing the risk associated with small business lending, resulting in a disproportionate amount of losses.

3) Borrower Stability (Applicant Job Tenure):
The analysis of Applicant Job Tenure reveals that risk is high and relatively consistent across all groups, with the Principal Loss Rate hovering between 44% and 46%. Counter-Intuitive Risk: The highest loss rate is observed in the '4 Years' tenure group (46.39%), followed closely by the least tenured group, '<1 Years' (46.01%).
* Insight: Since sustained employment does not translate into significantly lower risk, the underwriting process should decrease its reliance on job duration as a primary stability factor and increase focus on more definitive financial risk metrics, such as the Debt-to-Income (DTI) Ratio.

# Data Preparation Process & Source
This [dataset](https://drive.google.com/drive/folders/1wjjTBUg2SHXJQwVNjI5vHLk6DjI2W7y7) is made available by swapnjeet through his youtube channel Data Tutorials (@datatutorials1). The author choose to sort, organize, transform and manipulate dataset with MS SQL.

**Data Quality Exception:** The last_payment_date column was identified as containing potentially inaccurate or unverified date values. As a result, this field was excluded from all time-series and delinquency calculations to maintain the integrity of the risk metrics. All financial calculations (e.g., Total Interest Income, Principal Loss Rate) rely exclusively on the confirmed Total Collections Value and final Loan Performance Status, independent of the last payment date.

### Data Calculation using MS SQL 

```
-- View table
SELECT *
FROM financial_loan_data
;

-- Calculate Month over Month(MoM) total application volume, total lending value, total collection value and net interest income for FY2021
SELECT
	DATENAME(MONTH, issue_date) AS month,
	COUNT(id) AS total_loan_applications,
	SUM(loan_amount) AS total_principal_disbursed,
	SUM(total_payment) AS total_collection_value,
  (SUM(total_payment) - SUM(loan_amount)) AS total_interest_income
FROM
	financial_loan_data
GROUP BY
	DATENAME(MONTH, issue_date), 
	MONTH(issue_date)
ORDER BY
	MONTH(issue_date)
;

-- Calculate FY2021 average interest rate & average debt to income ratio
SELECT
	ROUND(AVG(int_rate) * 100, 2) AS average_interest_rate,
  ROUND(AVG(dti) * 100, 2) AS avg_dti
FROM financial_loan_data
;

-- Calculate Month over Month (MoM) interest rate and debt to income ratio
SELECT
	MONTH(issue_date) AS month_number,
	ROUND(AVG(int_rate) * 100, 2) AS average_interest_rate,
  ROUND(AVG(dti) * 100, 2) AS avg_dti
FROM financial_loan_data
GROUP BY
	MONTH(issue_date)
ORDER BY
	month_number
;

-- Calculate the successful loan issuance's lending value, collection value and loan loss amount
SELECT
	COUNT(id) AS total_successful_borrowers,
  SUM(loan_amount) AS good_total_principal_disbursed,
  SUM(total_payment) AS good_loan_total_collection_value
FROM
	financial_loan_data
WHERE
  loan_status IN ('Fully Paid', 'Current')
;

-- Calculate the successful loan issuance's percentage
SELECT
	(COUNT(CASE WHEN loan_status = 'Fully Paid' OR loan_status = 'Current' THEN id END)
		/ COUNT(id)) * 100 AS good_loan_percentage
FROM
	financial_loan_data
;

-- Calculate the defaulted loan issuance's percentage, lending value, collection value and loan loss amount
SELECT
  COUNT(CASE WHEN loan_status = 'Charged Off' THEN id END) AS defaulted_loan_borrowers,
  (COUNT(CASE WHEN loan_status = 'Charged Off' THEN id END) * 100.0) 
    / COUNT(id) AS bad_loan_percentage,
  SUM(CASE WHEN loan_status = 'Charged Off' THEN loan_amount END) AS defaulted_total_principal_disbursed,
  SUM(CASE WHEN loan_status = 'Charged Off' THEN total_payment END) AS defaulted_loan_collection_value,
  (SUM(CASE WHEN loan_status = 'Charged Off' THEN total_payment END) 
   - SUM(CASE WHEN loan_status = 'Charged Off' THEN loan_amount END)) AS loan_loss_amount
FROM
  financial_loan_data
;

-- Determine the highest loan category risk in defaulted loan
SELECT
	purpose AS loan_category,
	SUM(loan_amount) AS total_principal_disbursed, 
	SUM(total_payment) AS total_collection_value, 
	(SUM(loan_amount) - SUM(total_payment)) AS total_principal_lost, 
	ROUND(CAST( (SUM(loan_amount) - SUM(total_payment)) AS FLOAT) * 100.0 / SUM(loan_amount), 2) AS principal_loss_rate 
FROM
	financial_loan_data
WHERE
	loan_status = 'Charged Off'
GROUP BY
	purpose
ORDER BY
	principal_loss_rate DESC, total_principal_lost DESC
;

-- Deteremine the loan tenure percentage
SELECT
	term,
	COUNT(id) AS Total_Application_Volume,
	SUM(loan_amount) AS Total_Lending_Amount,
	SUM(total_payment) AS Total_Collection_Value
FROM
	financial_loan_data
GROUP BY
	term
;

-- Calculate the principal loss rate for each loan category
SELECT
	purpose AS loan_category,
	SUM(loan_amount) AS total_principal_disbursed, 
	SUM(total_payment) AS total_collection_value, 
	(SUM(loan_amount) - SUM(total_payment)) AS total_principal_lost, 
	ROUND(CAST( (SUM(loan_amount) - SUM(total_payment)) AS FLOAT) * 100.0 / SUM(loan_amount), 2) AS principal_loss_rate 
FROM
	financial_loan_data
WHERE
	loan_status = 'Charged Off'
GROUP BY
	purpose
ORDER BY
	principal_loss_rate DESC, total_principal_lost DESC
;

-- Calculate the riskiest employer duration
SELECT
	emp_length AS employer_duration,
	SUM(loan_amount) AS total_principal_disbursed, 
	SUM(total_payment) AS total_collection_value, 
	(SUM(loan_amount) - SUM(total_payment)) AS total_principal_lost, 
	ROUND(CAST( (SUM(loan_amount) - SUM(total_payment)) AS FLOAT) * 100.0 / SUM(loan_amount), 2) AS principal_loss_rate
FROM
	financial_loan_data
WHERE
	loan_status = 'Charged Off'
GROUP BY
	emp_length
ORDER BY
	principal_loss_rate DESC, total_principal_lost DESC
;
```
# Dashboard
[View Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNzg5ODI5OWUtZTlmNC00YWIyLTliYWQtZWI3NTkyOTczZWI1IiwidCI6ImEyN2YwOTRhLWQ2MGMtNDI4OS05YjAzLTRhMjMyMDcyYjJlOCJ9&pageName=d088d9d6c26648398457)

# Conclusion
The analysis conclusively demonstrates that the lending portfolio is highly effective at generating income, resulting in a Net Income from Lending of $37.3 million.

This profitability is directly driven by the successful 86.18% of the portfolio (Good Loans), which generated Total Interest Income of $65.6 million on $370.2 million in Total Principal Disbursed.

However, the portfolio's profitability is severely challenged by the 13.82% of loans classified as defaulted (Bad Loans). This segment incurred a Gross Financial Loss of $28.2 million (calculated from $65.5 million in Principal Disbursed vs. $37.3 million in Collections Value). The success of the "Good Loan" segment successfully cushioned this entire $28.2 million loss, but the exposure remains a significant drag on overall profitability.

**In summary:** The bank is profitable, but the significant and concentrated Gross Financial Loss must be mitigated to avoid future net losses and ensure sustainable growth.
