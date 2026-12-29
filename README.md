# Exploratory Data Analysis of Uber Trips

## Problem Statement
Analyse 50,000 Uber trip records to understand demand, pricing, cancellations, driver performance and time patterns, and turn the results into business recommendations.

**Approach:** data quality checks, feature engineering, then univariate, bivariate, multivariate and temporal analysis, supported by statistical tests, regression and K-Means clustering.

## Summary of Findings
- **Completion:** 85.1% of requests are completed, about 10% cancelled and 5% no-show. Failed requests carry 14.9% of total fare value.
- **Trips:** the median distance is 6.98 km and the median fare is 15.43. Only 25.2% of trips are under 5 km.
- **Pricing:** fare ≈ 2.98 + 1.85 × distance (R² = 0.76). Median cost per km falls from 4.45 (0-2 km) to 2.08 (12+ km).
- **City:** demand is evenly spread across six cities, with no significant difference in ride status (p = 0.74).
- **Payment:** UPI, Card, Wallet and Cash each hold about 25%, with no significant difference in fare (p = 0.75).
- **Drivers:** drivers average 4.7 completed trips, and the top 20% earn 34.8% of fares.
- **Time:** no hourly demand peak or significant revenue trend.

## Recommendations
1. Record cancellation reasons and driver arrival times to find why requests fail.
2. A/B test pickup reminders and a no-show fee.
3. Review drivers with high cancellation rates, allowing for their small number of trips.
4. Test short-trip pricing before changing the base fare.
5. Collect real GPS, timestamp and surge data.

## Data Limitations
The dataset appears to be synthetic:
- Every trip with a positive duration has a speed of exactly 20 km/h.
- Requests arrive exactly one minute apart.
- Pickup coordinates do not match the city names.

Congestion, peak-hour and location findings therefore show the method only. The data covers about five weeks and does not state a currency.

## Repository Contents
| File | Description |
|---|---|
| `Exploratory_Data_Analysis_of_Uber_Trips.pptx` | Project PPT |
| `README.md` | Project guide |
| `Uber_Trips_EDA.ipynb` | Analysis notebook |
| `uber_trips_dataset_50k.csv` | Original dataset |


## How to Run
1. Open the notebook in Google Colab or Jupyter.
2. Keep the CSV in the same folder. In Colab, you can instead select it when prompted.
3. Run all cells.

**Libraries:** pandas, numpy, matplotlib, seaborn, scipy, scikit-learn
