# Bank Loan Analysis
Author: Faris Akram
Date: 11/12/2021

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

2) Defaulted Loan Issuance Rate: The overall default rate is 13.82%. This means that for every 100 loans completed, approximately 13 resulted in a total loss of principal. Highest Risk by Credit Use Case (Loan Purpose): The riskiest purpose is 'moving', with a staggering 51.37% Principal Loss Rate. This is followed by 'small business' (49.61%) and 'medical' (49.61%).
* Insight: The bank is severely underpricing the risk associated with small business lending, resulting in a disproportionate amount of losses.

3) Borrower Stability (Applicant Job Tenure):
The analysis of Applicant Job Tenure reveals that risk is high and relatively consistent across all groups, with the Principal Loss Rate hovering between 44% and 46%. Counter-Intuitive Risk: The highest loss rate is observed in the '4 Years' tenure group (46.39%), followed closely by the least tenured group, '<1 Years' (46.01%).
* Insight: Since sustained employment does not translate into significantly lower risk, the underwriting process should decrease its reliance on job duration as a primary stability factor and increase focus on more definitive financial risk metrics, such as the Debt-to-Income (DTI) Ratio.

# Data Preparation Process & Source
This [dataset](https://drive.google.com/drive/folders/1wjjTBUg2SHXJQwVNjI5vHLk6DjI2W7y7) is made available by swapnjeet through his youtube channel Data Tutorials (@datatutorials1). The author choose to sort, organize, transform and manipulate dataset with MS SQL




# Dashboard
[View Dashboard](https://app.powerbi.com/reportEmbed?reportId=ddf73cb8-70d1-4413-ac04-a0dd11c98124&autoAuth=true&ctid=a27f094a-d60c-4289-9b03-4a232072b2e8)
