# **Machine Learning Case Studies: Regression & Clustering** 

## **Case 1 — What drives a graduate's starting salary? (Regression)** 

### **Background** 

The Corporate Relations cell of a business school in Greater Noida is preparing for the next placement season. Recruiters keep asking which profile deserves a higher offer. The Dean wants evidence to decide where the school should invest: more internships, certification programmes, communication training, or a push for Business Analytics and Finance seats. 

The cell has pulled records for 300 graduates of the last batch. Your job, as the cell's analyst, is to build a model of starting CTC and turn it into recommendations. 

### **Data dictionary (case1_placement_ctc.csv)** 

|Column|Type|Description|
|---|---|---|
|student_id|ID|S001–S300|
|specialization|Category|Marketing, Finance, HR, Business Analytics, Operations|
|cgpa|Number|Final CGPA on a 10-point scale|
|aptitude_score|Number|Placement aptitude test score, 0–100|
|internships|Count|Internships completed (0–3)|
|certifications|Count|Industry certifications (0–4), e.g. Google Analytics, NISM,<br>SHRM|
|communication_score|Number|Mock-interview communication rating, 1–10|
|work_exp_months|Number|Full-time work experience before the programme (0 =<br>fresher)|
|ctc_lpa|Number|**Target:**starting CTC in lakh per annum|



### **Questions** 

1. **Explore the target.** Report the mean, median, standard deviation and range of ctc_lpa. Is the distribution symmetric? What does that imply? 

2. **Outliers.** Use the 1.5 × IQR rule to flag outliers in ctc_lpa. Should all flagged students be removed before modelling? Justify. 

3. **Correlation.** Which numeric variable has the strongest correlation with CTC? Does correlation alone tell you what matters most? 

4. **Specialization.** Compare the average CTC by specialization. Which pays most and least? 

5. **Simple regression.** Regress ctc_lpa on cgpa alone. Interpret the slope and R². 

6. **Multiple regression.** Regress ctc_lpa on all predictors, using Marketing as the baseline specialization. Report the coefficients, their significance, R² and adjusted R². Interpret the internships and Business Analytics coefficients in plain language. 

7. **Relative importance.** Using standardized coefficients, rank the predictors by influence. 

8. **Multicollinearity.** Compute the VIF of each numeric predictor. Is multicollinearity a concern? 

9. **Prediction.** Predict the CTC, with a 95% prediction interval, for a Business Analytics student with CGPA 8.0, aptitude 70, 2 internships, 2 certifications, communication 7.5 and 12 months' experience. How much would a third internship add? 

10. **Validation.** Split the data 75/25 (random_state = 7). Report the test R², RMSE and MAE, and compare them with a baseline that always predicts the mean. 

11. **Recommendations.** What three actions should the placement cell take, based on the model? 

## **Case 2 — Who are our customers? (Clustering)** 

### **Background** 

“UrbanThread” is a fictional direct-to-consumer apparel brand selling through its app and website across Indian metros. Marketing currently sends the same offers to everyone. The CMO suspects that heavy discounting is wasted on loyal buyers while lapsed customers get no attention, and that a 15% discount budget is being spent blindly. 

The CRM team has exported 12 months of behaviour for 500 customers. There are no labels, so nobody knows the “right” segments. Your job is to find natural customer groups with K-means, describe them, and propose a marketing action for each. 

### **Data dictionary (case2_customers.csv)** 

|Column|Type|Description|
|---|---|---|
|customer_id|ID|C0001–C0500|
|recency_days|Number|Days since last purchase (1–365)|
|orders_12m|Count|Orders in the last 12 months|
|avg_order_value_inr|Number|Average order value (₹)|
|revenue_12m_inr|Number|orders_12m × avg_order_value_inr (₹); for profiling, not<br>clustering|
|discount_share_pct|Number|Share of order value bought on discount codes (%)|
|app_sessions_month|Count|Average app sessions per month|
|return_rate_pct|Number|Share of items returned (%)|
|age|Number|Customer age; for profiling, not clustering|



Cluster on the six behavioural variables: recency, orders, average order value, discount share, app sessions and return rate. Keep revenue and age aside to describe the segments afterwards. 

### **Questions** 

1. **Explore.** Summarize the six clustering variables. Which has by far the largest variance in raw units? 

2. **Scaling.** Why must the variables be standardized before K-means? Show what happens if you skip it. 

3. **Choosing k.** Run K-means for k = 2 to 8 (n_init = 20, random_state = 0). Plot inertia (the elbow) and the silhouette score. Which k would you choose, and why? 

4. **Profiling.** For your chosen k, report each cluster's size and the mean of every variable, including revenue and age. 

5. **Naming.** Give each cluster a business name that a marketing team would understand. 

6. **Value concentration.** What share of customers and of revenue does each segment hold? 7. **Actions.** Propose one marketing action and one KPI for each segment. Where should the discount budget go? 

8. **Scoring a new customer.** A new customer was last seen 20 days ago and has 8 orders, AOV ₹1,050, 42% discount share, 15 sessions a month and a 10% return rate. Which segment does she join, and what should the brand do? 

9. **Limitations.** What are the weaknesses of K-means here, and what would you try next? 

