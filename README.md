💳 Credit Card Delinquency & Default Risk Dashboard

Which customers default, and how early can we see it coming? A 3-page Power BI report and a Python notebook built on 30,000 credit card customers.

Tools: Power BI (DAX, Power Query) • Python (Pandas, scikit-learn) • Excel

Page 1: Portfolio overview

🎯 Business Problem

A credit card portfolio loses money when customers slide from paying on time to missing payments (SMA) and finally to non-performing status (NPA). This project:

Measures how big the default problem is
Finds what drives defaults
Tracks how customers move between delinquency stages month to month
Highlights early-warning signals so collections can act sooner
📂 Dataset
Source: UCI Machine Learning Repository, "Default of Credit Card Clients"
Size: 30,000 customers, 25 columns, no missing values
Period: 6 months of history (April to September 2005), plus a flag for default in the following month
Key fields:
Credit limit (LIMIT_BAL) and demographics (age, gender, education, marital status)
Monthly repayment status (PAY_0, PAY_2 to PAY_6)
Bill amounts (BILL_AMT1 to 6) and payment amounts (PAY_AMT1 to 6)
Default flag (default payment next month)
Note: there is no PAY_1. The first repayment column is PAY_0 (September), then PAY_2 (August) down to PAY_6 (April).
📊 Dashboard Pages
1️⃣ Credit Portfolio Health & Exposure

How big is the problem?

Total customers, defaulters, default rate, NPA rate, average credit limit and exposure
Default rate and customer count by delinquency stage
NPA rate by credit limit quartile

Page 1

2️⃣ Behavioral Patterns & Customer Risk Drivers

Who defaults, and why?

Repayment ratio, average utilization, chronic delinquents and exposure at risk
Default rate by months delayed, utilization band, credit limit band and age group
Default rate by gender, education and marital status
Slicers for age group, limit band and education

Page 2

3️⃣ Roll Rates, Stage Migration & Recovery Patterns

How do customers slide towards NPA?

Fresh slippage, SMA-to-NPA roll rate, cure rate and NPA customers
August-to-September migration matrix (Standard, SMA, NPA)
Customers and default rate by stage
Slicers for limit band and age group

Page 3

🧮 Stage Definitions

Stages are approximated from the monthly repayment status code, not from actual days past due.

Page 1 (September status):
Standard: status 0 or below
SMA-0: 1 month delayed
SMA-1: 2 months delayed
SMA-2: 3 months delayed
NPA: 4 or more months delayed
Page 3 (migration):
Standard: status 0 or below
SMA: 1 to 2 months delayed
NPA: 3 or more months delayed (page 1's SMA-2 plus NPA)
🔑 Key Findings
Portfolio overview
1 in 5 customers defaults: 6,636 of 30,000 customers (22.12%)
Risk climbs at every stage: default rate is 13.83% (Standard), 33.95% (SMA-0), 69.14% (SMA-1) and 75.78% (SMA-2)
Stage alone misses half the defaulters: 3,207 of the 6,636 defaulters (48%) were still in the Standard stage
Risk drivers
Repayment behavior is the strongest signal: default rate rises from 11.7% with no delayed months to 70.3% with six delayed months
Customers repay little of what they owe: only 11.73% of billed amounts are repaid, and 12.48% of customers are chronically delinquent (3+ months delayed)
Utilization doubles the risk: 16.6% default rate below 30% utilization against 34.2% above 100%
Low limits carry more risk: about 36% default rate under 50K against about 15% above 200K, and an NPA rate of 1.12% against 0.14%
Demographics add little: gender, education and marital status move default rate by only a few points, against about 58 points for months delayed
Stage migration
11% of Standard customers slip into delinquency in a single month
SMA is sticky: 83% of SMA customers are still in SMA a month later, only 10% recover and 7% roll into NPA
About 6 customers slipped into SMA for every 1 delinquent customer who recovered
The delinquent pool is growing: SMA and NPA customers rose from 14.8% of the portfolio in August to 22.7% in September
Low-limit customers roll faster and recover less: SMA-to-NPA roll rate is 10.8% for limits under 50K against 4.2% for 100K-200K
🐍 Python Notebook

notebook/credit_card_delinquency_analysis.ipynb reproduces the dashboard numbers in Pandas and adds a predictive model.

Load and check the data
Build the same features as the DAX (stages, months delayed, utilization, bands)
Validate the KPIs against the dashboard (default rate, repayment ratio, chronic delinquents, exposure)
Default rate by stage and by months delayed
August-to-September migration matrix
Logistic regression (AUC about 0.71) and random forest (AUC about 0.76), with the latest repayment status (PAY_0) as the top predictor, which supports the dashboard finding that repayment behavior matters more than demographics


💡 Recommendations
Start collection outreach at the first missed payment (SMA), before the account becomes chronic
Monitor customers above 100% utilization and review limit increases for them
Build early-warning scores on payment history and utilization, not on age, gender or education
Watch Standard customers with weak repayment ratios, since nearly half of defaulters came from the Standard stage


🗂️ Repository Structure
credit-card-delinquency-dashboard/
├── README.md
├── data/Credit_Card_Project_Workbook.xlsx
├── dashboard/Credit_Card_Delinquency.pbix
├── screenshots/
└── notebook/credit_card_delinquency_analysis.ipynb
