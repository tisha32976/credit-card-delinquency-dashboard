Business problem

A credit card portfolio loses money when customers move from paying on time to missing payments (SMA) and eventually to non-performing status (NPA). This project measures how big the problem is, what drives it, and how customers move between delinquency stages month to month, so collections can act earlier.

Dataset
Source: UCI Machine Learning Repository, "Default of Credit Card Clients"
Size: 30,000 customers, 25 columns, no missing values
Period: six months of history (April to September 2005), plus a flag for whether the customer defaulted the following month
Key fields: credit limit (LIMIT_BAL), demographics, monthly repayment status (PAY_0, PAY_2 to PAY_6), bill amounts (BILL_AMT1 to 6), payment amounts (PAY_AMT1 to 6) and the default flag

The first repayment column is named PAY_0 (September) and there is no PAY_1. PAY_0 is September, PAY_2 is August and PAY_6 is April.

Dashboard pages
Page	Question	What it shows
1. Credit Portfolio Health & Exposure	How big is the problem?	Customers, defaulters, default rate, NPA rate, average limit, exposure, default rate by stage, NPA rate by credit limit quartile
2. Behavioral Patterns & Customer Risk Drivers	Who defaults, and why?	Repayment ratio, utilization, chronic delinquents, default rate by months delayed, utilization, limit band, age, gender and education
3. Roll Rates, Stage Migration & Recovery Patterns	How do customers slide towards NPA?	Fresh slippage, SMA-to-NPA roll rate, cure rate, August-to-September migration matrix, default rate by stage

Page 2: Risk drivers Page 3: Stage migration

Stage definitions

Stages are approximated from the monthly repayment status code, not from actual days past due.

Stage	Page 1 (September status)	Page 3 (migration)
Standard	0 or below	0 or below
SMA-0 / SMA-1 / SMA-2	1 / 2 / 3 months delayed	SMA = 1 to 2 months delayed
NPA	4 or more months delayed	3 or more months delayed
Key measures (DAX)

Default Rate, NPA Rate, Repayment Ratio %, Avg Utilization, Chronic Delinquents %, Exposure at Risk %, Fresh Slippage %, SMA to NPA Roll %, Cure Rate % and Roll Rate %, plus calculated columns for age group, limit band, utilization band, months delayed and delinquency stage.

Key findings
1 in 5 customers defaults. 6,636 of 30,000 customers (22.12%) defaulted.
Risk climbs with each delinquency stage. Default rate is 13.83% for Standard, 33.95% for SMA-0, 69.14% for SMA-1 and 75.78% for SMA-2.
Stage alone misses half the defaulters. 3,207 of the 6,636 defaulters (48%) were still in the Standard stage.
Repayment behavior is the strongest driver. Default rate rises from 11.7% with no delayed months to 70.3% with six delayed months. Customers repay only 11.73% of what they are billed.
Utilization doubles the risk. Default rate is 16.6% below 30% utilization and 34.2% above 100%.
Low limits carry more risk. About 36% default rate under 50K against about 15% above 200K. NPA rate is 1.12% for limits up to 50k and 0.14% above 240k.
Demographics add little. Gender, education and marital status move default rate by only a few points, against about 58 points for months delayed.
Delinquency is sticky. 83% of SMA customers are still in SMA a month later, only 10% recover, and 7% roll into NPA. About 6 Standard customers slipped into SMA for every 1 delinquent customer who recovered.
The delinquent pool is growing. Customers in SMA or NPA rose from 14.8% of the portfolio in August to 22.7% in September.
Python notebook

notebook/credit_card_delinquency_analysis.ipynb reproduces the dashboard numbers in Pandas and adds a predictive model.

Load and check the data
Build the same features as the DAX (stages, months delayed, utilization, bands)
Validate the KPIs against the dashboard (default rate, repayment ratio, chronic delinquents, exposure)
Default rate by stage and by months delayed
August-to-September migration matrix
Logistic regression (AUC about 0.71) and random forest (AUC about 0.76), both with the latest repayment status (PAY_0) as the top predictor, which supports the dashboard finding that repayment behavior matters more than demographics
Recommendations

Start collection outreach at the first missed payment (SMA), before the account becomes chronic.
Monitor customers above 100% utilization and review limit increases for them.
Build early-warning scores on payment history and utilization, not on age, gender or education.
Watch Standard customers with weak repayment ratios, since nearly half of defaulters came from the Standard stage.

Limitations

The data is a single six-month snapshot, so migration is measured over one month only (August to September).
Stages are derived from repayment status codes, not actual days past due. NPA on page 3 (3 or more months delayed) includes SMA-2 and NPA from page 1.
The NPA group on page 1 has only 141 customers, so its default rate (63.12%) should not be read as a trend.


Repository structure


credit-card-delinquency-dashboard/
├── README.md
├── data/Credit_Card_Project_Workbook.xlsx
├── dashboard/Credit_Card_Delinquency.pbix
├── screenshots/
└── notebook/credit_card_delinquency_analysis.ipynb
