AuraRetail – Customer Churn, Revenue & Segmentation Analysis (BigQuery + Python)

End-to-end analysis of a retail customer dataset in Google BigQuery and Python: regional net revenue and churn, a churn prediction model, customer segmentation, and a 30-day revenue forecast baseline.

Built while following Part 1 of Google Cloud's Data & AI series ("A Day in the Life of an Agentic Data Scientist"), using the Gemini Data Science Agent and BigQuery Data Canvas.

Business Questions
Which regions earn the most net revenue, and which lose the most customers?
Which customers are most likely to churn?
What kinds of customer segments exist, and which are at risk?
Dataset

BigQuery dataset auraretail_ds:

Table	Rows
customers	5,000
orders	29,300
support_tickets	2,493
web_events	43,614

Plus sample_marketing_campaigns.csv (6 campaigns), joined to customers for channel-level churn analysis.

Key Findings
1. Net revenue and churn by region
Region	Net revenue (USD)	Share of total	Churn rate
North America	$2,411,865.89	41.1%	18.55%
Europe	$1,625,836.25	27.7%	19.35%
APAC	$1,177,958.18	20.1%	21.05%
LATAM	$652,188.13	11.1%	18.75%
Total	$5,867,848.45	100%	19.30% overall
North America is the largest market (about 41% of revenue) and has the lowest churn.
APAC has the highest churn (21.05%) and ranks third in revenue, so it is the clearest retention priority.
2. Churn prediction model (BigQuery DataFrames XGBClassifier)

Trained on 4,000 customers, tested on 1,000:

Accuracy	Precision	Recall	F1	ROC AUC
0.90	0.857	0.60	0.706	0.917

The model ranks customers by churn probability and groups them into Low, Medium and High risk. Recall is 0.60, so it misses some churners; lowering the decision threshold would catch more at the cost of precision.

3. Customer segments (K-Means, 4 clusters)
Segment	Customers	Avg lifetime value	Avg days since last order	Churn rate
0 – Core customers	3,001	$562.61	109.7	17%
1 – Lapsing	473	$588.56	136.1	55%
2 – Loyal high-value	1,121	$2,921.52	21.1	2%
3 – High-return buyers	405	$194.90	138.1	44% (68% return rate)

Segment 2 is the most valuable and almost never churns. Segments 1 and 3 have the highest churn and are the natural targets for retention campaigns.

4. Data quality issues found
3.88% of customers have a missing age_band
6.18% of support tickets have a missing csat_score
78 orders have a negative net amount
34 orders are above $3,000 (extreme outliers)
Columns such as cust_tier_cd, rev_adj_flg and chnl_src_id have no descriptions in the schema, which makes the data hard to interpret without documentation.
Methodology
Data discovery: checked row counts and schemas across the four tables.
Net revenue and churn by region: SQL in BigQuery (LEFT JOIN, SUM, COUNT(DISTINCT ...), SAFE_DIVIDE, GROUP BY), generated in BigQuery Data Canvas and reviewed.
EDA and data hygiene: Python (pandas, seaborn) for the data quality audit and churn by customer tier and campaign channel.
Churn model: feature engineering and an XGBClassifier trained inside BigQuery using BigQuery DataFrames (bigframes), evaluated on a held-out test set.
Segmentation: scikit-learn pipeline (imputation, scaling, PCA, K-Means with 4 clusters) on recency, orders, spend, returns, tickets and web activity.
Forecast baseline: per-region ARIMA(1,1,1) 30-day revenue forecast with statsmodels.
Limitations
The ARIMA forecast is a simple baseline. It flattens out after the first few days and its prediction intervals include negative values, so it should not be used for planning as is.
The notebook's feature-importance cell did not work with the BigQuery DataFrames model, so a permutation-importance approach was used instead.
Revenue figures include the 78 negative-amount orders, which may be refunds or data errors.
Repository Contents
File	Description
Untitled_canvas_dc.ipynb	BigQuery Data Canvas: net revenue and churn rate by region
01_day_in_the_life_dsa_walkthrough.ipynb	Full workflow: EDA, churn model, segmentation, forecast
sample_marketing_campaigns.csv	Sample marketing campaign data
Tech Stack

Google BigQuery · BigQuery Data Canvas · BigQuery DataFrames · Python (pandas, seaborn, matplotlib, scikit-learn, statsmodels) · XGBoost · Colab Enterprise / Jupyter

What Was Provided vs. My Work
Provided: the AuraRetail sample dataset and the walkthrough notebook structure from Google Cloud's Data & AI series (Part 1).
My work: ran the full workflow on my own Google Cloud project, reviewed the SQL and model outputs, replaced the Apache Spark stage with a free scikit-learn K-Means alternative, added the permutation-importance and ARIMA forecasting steps, and summarized the findings above.
How to Run
Open the notebook in BigQuery Studio / Colab Enterprise.
Authenticate with your Google account.
Replace PROJECT_ID in the first code cell with your own project ID.
Run the cells in order.

BigQuery usage can incur charges on your own project, so set a billing budget alert.

Author

Lohith Chinni · Aspiring Data Analyst (SQL, Python, Power BI) GitHub: chlohith06
