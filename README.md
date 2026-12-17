# PaySprint | Loan Portfolio Risk & Fraud Analysis

**FinTech Data Analytics Project | Group 4**

An end-to-end exploratory analysis of PaySprint's digital lending applications, repayment behavior, default risk, acquisition channels, and fraud flags. The goal is to turn lending data into actionable, fair, and measurable product recommendations.

## Presentation

**[View the project presentation on Gamma](https://gamma.app/docs/Loan-Portfolio-Risk-Fraud-Analysis-ij8z9xhy7aqi1mo)**

> The presentation is hosted on Gamma. Access to the link depends on the deck's sharing settings.

## Business Problem

PaySprint offers personal loans, buy-now-pay-later (BNPL) credit, credit lines, two-wheeler loans, and small-business loans through digital and partner channels.

Key questions:
- Where are loan rejection, non-disbursal, default, and fraud flags concentrated?
- Which applicant and loan characteristics are associated with repayment outcomes?
- Can better verification, early-warning systems, and responsible loyalty offers improve results without creating unfair lending outcomes?

## Dataset

**Source:** `group4_fintech_paysprint.csv` (course/project dataset)

- **Granularity:** one row per loan application
- **Coverage stated in brief:** 15 months of application-to-repayment data
- **Key fields:** application date, product, acquisition channel, employment, income, credit score, requested/approved amounts, application status, disbursal status, days past due, default and fraud flags, repeat borrowing

**Data note:** This is application-level data; default rates must be calculated only using eligible **disbursed loans** with observed default outcomes.

## Tools & Skills

- **Python:** pandas, NumPy, Matplotlib, Seaborn
- **Jupyter Notebook:** data cleaning and exploratory data analysis (EDA)
- **Power BI:** planned interactive lending analytics dashboard
- **Gamma:** presentation and storytelling
- **GitHub:** portfolio documentation and version control

## Data Preparation

The exploratory workflow involved:
1. Inspecting types, nulls, and exact duplicate rows.
2. Standardizing variants of `product_type`, `employment_type`, and `kyc_status` (including `BNPL` / `Buy Now Pay Later`).
3. Checking sanctioned amounts against requested amounts.
4. Validating income, age, and credit-score ranges (300–900 for credit scores).
5. Preserving **structural missing values** in approved amount, rejection reason, and repayment fields.
6. Creating a debt-to-income ratio: `existing_emi_inr / monthly_income_inr`.
7. Segmenting applications by status, channel, employment type, and repayment risk.

**Important quality checks before final submission:** Verify that all remaining employment/product label variants are merged, date formats are parsed consistently, and every cleaning change has a documented before/after count. Preserve reference IDs in the audit dataset even if excluded from model features.

## Selected Findings

The following figures come from the notebook outputs discussed during exploration. Re-run the final cleaned notebook to validate them before treating them as final results.

| Topic | Finding |
|---|---|
| Applications by channel | Mobile App: **2,772**; Partner Merchant: **1,273**; Website: **1,075**; DSA Agent: **556**; Referral: **426** |
| Portfolio default | Approximately **3.89%** among loans with recorded default outcomes |
| Approval-to-disbursal drop-off | **13.75%** of approved applications were not disbursed |
| Top rejection reason | **High existing obligations**, affecting **438** applications |
| Highest observed channel default rate | **Referral: ~5.3%** (vs. Mobile App: ~4.2%) |
| New borrowers | **~4.21%** default rate; **~₹1.22 lakh** average approved loan amount |
| Two previous loans | **~2.69%** default rate; **~₹1.45 lakh** average approved loan amount |
| Flagged fraud cases | **125** records in the reviewed output |

### Default correlations

- `days_past_due`: **+0.768**
- `credit_score`: **−0.185**
- `interest_rate_pct`: **+0.170**
- `dti`: **+0.047**
- `customer_nps`: **−0.065**

**Interpretation cautions:** Correlation is not causation. `days_past_due` is a repayment-stage indicator and can leak information if used to predict default at application time. A large share of fraud *flags* from Android or the Mobile App does not establish that these groups have higher fraud **rates** without comparing against their application volumes. Employment labels must be standardized before comparing risk by job type.

## Proposed Product: PaySprint Risk & Retention Layer

An integrated lending workflow with four connected components:

1. **Reliable verification:** Resolve KYC and validate income/cash-flow evidence with applicant consent.
2. **Responsible affordability:** Show a transparent EMI estimate using verified obligations and income; route uncertain cases for manual review.
3. **Early-warning collections:** Alert servicing teams to repayment distress before accounts enter severe delinquency, with respectful and compliant outreach.
4. **Disbursal completion:** Investigate the 13.75% approved-but-not-disbursed segment, record reasons for drop-off, and simplify legitimate customer follow-up.

A repeat-borrower loyalty experiment is worth testing, **not automatically adopting**: lower observed defaults do not by themselves prove that an interest-rate discount is profitable.

## Fairness & Responsible Lending

Decisions should not automatically penalize applicants because of gender, age group, city tier, employment category, or device type. The project should:

- Monitor approval rates, false declines, and default outcomes across demographic groups.
- Compare like-for-like applicants on verified affordability and credit characteristics.
- Check sample sizes and data quality before drawing conclusions.
- Provide explanations, manual review, and ways to correct inaccurate applicant information.
- Validate applicable lending, privacy, and consumer-protection requirements before live deployment.

## Proposed Dashboard Pages

1. **Executive Overview:** applications, approval rate, disbursal conversion, default rate, flagged fraud rate.
2. **Channel Performance:** volume, approval, average approved ticket, and disbursed-loan default rate.
3. **Credit Risk:** credit-score bands, DTI bands, product mix, and days-past-due buckets.
4. **Customer Segments:** employment, repeat borrowing, and fairness monitoring.
5. **Fraud Monitoring:** flag counts **and rates** by channel/device, with drilldowns.

## Reproducibility

Suggested repository contents (include only files actually available):

```text
PaySprint-Loan-Risk-Analysis/
├── README.md
├── Group4_Analysis.ipynb
├── Group4_Cleaned.csv
├── Group4_FinTech_Deck.pptx
└── dashboard/                 # Optional Power BI .pbix or screenshots
```

Run notebook cells top-to-bottom with the raw source CSV placed alongside the notebook, or update relative paths as needed. Export the cleaned data with:

```python
df.to_csv('Group4_Cleaned.csv', index=False)
```

**Privacy:** Do not publish real borrower identifiers or sensitive personal information to a public repository. Share only data you have permission to distribute, preferably anonymized or aggregated.

## Next Steps

- Finish and document outstanding cleaning validations.
- Recalculate final segment metrics after label normalization.
- Build the Power BI report and export clear, labeled visuals.
- Validate proposed changes with a controlled pilot and fairness review.

## Project Presentation

**[Loan Portfolio Risk & Fraud Analysis (Gamma)](https://gamma.app/docs/Loan-Portfolio-Risk-Fraud-Analysis-ij8z9xhy7aqi1mo)**

---

**Author:** Sridevi | **Project:** Group 4 · FinTech · PaySprint
