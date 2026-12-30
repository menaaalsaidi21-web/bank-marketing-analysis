# Bank Marketing Campaign Analysis

Who subscribes to a term deposit, and how can a bank choose better customers to call?

![Preview](images/preview.jpg)

## Key findings
- 31,647 customers were called and **10.7%** subscribed.
- Customers who said yes in a previous campaign subscribe at **66.5%**, against 8.1% for those never contacted before.
- Students (27.0%), retired customers (21.7%) and customers aged 65+ (43.8%) respond most. Customers with a housing loan respond least (6.8% vs 15.8%).
- Results vary a lot by month. May has the most calls (9,685) and the lowest rate (6.0%).
- More calls do not help: the rate falls from 13.3% after one contact to 5.1% after six or more.
- A model that uses only information known before the call ranks customers reasonably well (ROC-AUC 0.79). Calling the top 20% of its list reaches about 62% of all subscribers.

## What I did
- Data quality checks, handling of the 82% missing `days_since_prev_campaign_contact` (customers never contacted before) with a flag instead of deleting rows
- Subscription rates by job, month, age, balance, loans, contact channel and call duration
- Logistic regression and gradient boosting models, compared with and without call duration (which is only known after the call)
- Recommendations for the bank and limitations of the analysis

## Project files
- `bank_marketing_analysis.ipynb`: the full analysis
- `data/Bank_Marketing_Campaign.csv`: the dataset
- `images/`: charts exported from the notebook

## How to run
```bash
pip install -r requirements.txt
jupyter notebook bank_marketing_analysis.ipynb
```

## Data
The dataset was provided in the data analysis course at Raya Higher Institute. It is used here for learning purposes only.

## Limitations
The analysis shows association, not cause. Some months have few calls, and the data has no cost or revenue per call.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Author
Mena Allah Alsaidi · [GitHub](https://github.com/menaaalsaidi21-web)
