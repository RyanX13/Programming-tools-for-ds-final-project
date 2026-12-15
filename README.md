# Programming-tools-for-ds-final-project
forecasting passenger time loss on NYC bus routes
Bus delays affect millions of passengers across New York City. However, routes with the highest average delays do not necessarily have the greatest overall impact on passengers due to differences in ridership.
The goal of our project is to analyze NYC bus performance by considering both ridership and average delays, and to predict which routes will experience the greatest increases in passenger time loss in the following month.

Objectives : 
1. Calculate estimated monthly passenger hours lost for each bus route.
2. Investigate patterns across routes, boroughs, months, and peak and off-peak periods, and compare average delay rankings with total passenger time loss rankings.
3. Analyze month-to-month changes and identify routes experiencing the greatest increases in passenger time loss.
4. Develop and evaluate machine learning models against historical baselines.
5. Recommend routes for further investigation based on historical passenger time loss and predicted increases.

Ryan portion:
dataset/retrieval
For this project, I chose the MTA Bus Customer Journey-Focused Metrics dataset, which contains monthly data on bus ridership, additional waiting time, and additional travel time across NYC bus routes. I downloaded the dataset as a CSV file from the NY Open Data website and imported it into Python using pandas.
[MTA Bus Customer Journey-Focused Metrics dataset](https://data.ny.gov/d/8mkn-d32t)

data cleaning and preprocessing
Before starting on any analysis I first performed data exploration and cleaning. First I checked for missing values, duplicates, incorrect data types, and other inconsistencies. 

First I converted the month column to datetime format and both the numbers of customers and customer journey time performance columns to numerical values so analysis can be done on them later. I also checked for exact duplicates and duplicate combinations of the columns that identify each record, and saw that none had any duplicates. I did however find one record with an unknown borough, a missing customer journey time performance value, and unusually negative additional waiting and riding times. Given those inconsistencies I decided to remove it from the dataset. 

I also looked at potential outliers in ridership, additional waiting time, and additional riding time, and while I noticed many extreme values, I also saw that they occurred repeatedly on specific routes as a pattern rather than isolated incidents. Since extreme delays/patterns are important to our analysis, I decided to retain these values rather than remove them automatically. Additionally, negative delay values were also retained since they represented time saves relative to scheduled service. 

Finally following the TA's advice, I checked for if our dataset included the covid months and noticed that it was missing 5 months from april to august 2020 due to COVID related disruptions, and we accounted for this gap in our analysis to avoid comparing non-consecutive months. After all this, our dataset had 70,708 records. 


Objective 1:
For objective 1, I needed to create a metric that accounts for both ridership and average delays. To do this, I first calculated the total additional journey time by adding the average additional waiting time and additional riding time. I then multiplied this value by the number of customers and divided by 60 to convert minutes into hours. The formula was Passenger Hours Lost = Number of Customers × (Additional Waiting Time + Additional Riding Time) / 60. 

After this I grouped the data by month and route to calculate the total passenger hours lost for each bus route each month. We believe that this metric is more important since it allows us to measure the overall impact of bus delays on passengers rather than solely looking at the average delay per passenger. For example, a route with relatively small delays but high ridership could have a greater overall impact than a route with significantly higher delays but low ridership.

Objective 2:
For objective 2, I wanted to investigate patterns in ridership, average delays, and total passenger time loss across months, boroughs, peak and off peak periods, and individual bus routes.

I first grouped the data by month to see how ridership, total passenger time loss, and average delay per passenger changed over time. <img width="1702" height="668" alt="image" src="https://github.com/user-attachments/assets/78786466-e64c-4cf2-89dd-ecb42e7a2d51" />
<img width="1704" height="652" alt="image" src="https://github.com/user-attachments/assets/df57c382-0988-4bb7-92f2-5bf274994af5" />
<img width="1708" height="636" alt="image" src="https://github.com/user-attachments/assets/778e4813-b529-46a6-8a2b-e351de47538c" />
so from these we can see that as expected, both ridership and total passenger time loss decreased significantly during COVID before gradually increasing again. While ridership eventually returned to similar levels as before COVID, several months in 2025 and 2026 experienced higher total passenger time loss than any month before COVID. I also noticed a significant spike in average delay in early 2026, reaching approximately 5.8 minutes per passenger.

for boroughs, I grouped the data by borough to compare total passenger time loss and average delay per passenger across the five boroughs.
<img width="1374" height="782" alt="image" src="https://github.com/user-attachments/assets/54d1c5d6-3461-4d80-bda8-eec41708786e" />
<img width="1378" height="776" alt="image" src="https://github.com/user-attachments/assets/cbad6696-277d-440e-a6e7-5d8c8ce7b820" />
from this we found that queens had the highest total passenger time loss despite brooklyn and the bronx having higher average delays. This can be explained by queens having higher total ridership, and this also further shows the importance of accounting for both ridership and average delays in our analysis.

I also wanted to see whether the differences in average delays across boroughs were statistically significant. To do this, I performed a one way ANOVA test and obtained a p-value of approximately 0.0353. Since this is below 0.05, we reject the null hypothesis, suggesting that at least one borough has a different mean route-level delay.

I then compared total passenger time loss and average delay per passenger during peak and off peak periods. Although off peak periods accounted for approximately 60% of the total passenger time loss in our dataset, both periods had very similar average delays of around 3.2 minutes per passenger. This suggests that the difference in total passenger time loss is primarily due to higher cumulative ridership during off peak periods.

I also performed a one sample t test on the differences between peak and off peak delays for each matched route. Although the difference was statistically significant, I found that peak delays were only about 0.43 minutes higher on average across routes.

I also grouped the data by route to identify the top 10 routes based on total passenger time loss and average delay per passenger. 
<img width="1706" height="766" alt="image" src="https://github.com/user-attachments/assets/9c2398c5-c1fc-451f-8450-2fb4ed8cf036" />
<img width="1690" height="786" alt="image" src="https://github.com/user-attachments/assets/bd127b16-40d5-4fea-9893-8f7aab3b49c1" />
After comparing the two graphs, we can see that none of the top 10 routes by average delay appeared in the top 10 routes by total passenger time loss. This shows that routes with the highest average delays do not necessarily have the greatest overall impact on passengers, especially if they have relatively low ridership. Since we also noticed several routes with unusually high average delays, I performed a normality test to better understand their distribution. The p value was well below 0.05, suggesting that average delays across routes do not follow a normal distribution. This is consistent with what we noticed earlier during our analysis.

Overall, we found that both ridership and average delays play an important role in determining total passenger time loss across NYC bus routes. We should also keep in mind that we did not fully verify the underlying assumptions of our ANOVA and t-test, so these results should be interpreted with some caution.

Objective 3:
I wanted to analyze month to month changes in passenger time loss and identify which routes experienced the greatest increases. To do this, I first grouped the data by route and month and calculated the change in passenger time loss by subtracting the previous month's value from the current month's value. I also made sure to only compare consecutive months to avoid comparing across missing months. With this i was able to then identify the 10 largest monthly increases in passenger time loss throughout our dataset.
<img width="1706" height="868" alt="image" src="https://github.com/user-attachments/assets/4ea9a3f2-d9c3-471e-bea6-c0949275c1c2" />
From this graph, we can see that five of the ten largest monthly increases occurred in February 2026, which is consistent with the spike in average delays we noticed earlier in objective 2. We also found that BX36 experienced the largest monthly increase in passenger time loss throughout our dataset.

I then wanted to focus specifically on the most recent month in our dataset to identify which routes were currently experiencing the largest increases in passenger time loss.
<img width="1716" height="750" alt="image" src="https://github.com/user-attachments/assets/929f6313-a13e-4a0f-a5ed-75b5afebd0bb" />
From this, we found that BX12+ experienced the largest increase in passenger time loss in October 2026. So the routes shown in this graph may be worth investigating further due to their recent increases in passenger time loss. Lastly, I also wanted to see if there were any seasonal patterns in passenger time loss. To account for the potential impact of COVID, I compared the average passenger time loss for each calendar month across all years, both including and excluding 2020.

<img width="1692" height="772" alt="image" src="https://github.com/user-attachments/assets/8f72e734-69b6-47de-9cd9-35c93dbc2e10" />
We can see that both lines follow a similar trend, with average passenger time loss being highest around September and October and the largest increase between monthly averages occurring from August to September. The two lines overlap from April to August since these months are missing in 2020. This suggests that there may be seasonal patterns in passenger time loss, which would be worth accounting for when developing our predictive models in objective 4.

Aaron

For objective 4, we started by preparing the data. The goal is to evaluate whether our model makes better predictions than simply looking at historical trends. Because the raw MTA dataset reports both Peak and Off-Peak metrics separately, we first aggregated the data to one observation per route per month (df1) by summing "number_of_customers" and "passenger_hours_lost" across both service periods while preserving each route's borough and sorting chronologically.

And to help standard machine learning models capture patterns without data leakage, we engineered lag and seasonal features and a defined target variable. We also accounted for the major shift in data during COVID, as suggested by the TA. We also standardized the input features for Ridge Regression using the training data to account for differences in feature scales.

And to test whether machine learning improves upon simple rules of thumb, we compared five regression algorithms, which were Linear Regression, Ridge Regression, Decision Tree, Random Forest, and Gradient Boosting, with three historical baselines. We calculated the Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), R^2, and Top-10 Hit Rate. We found that Gradient Boosting achieved the lowest overall average absolute error, at approximately 2049 hours. Although Linear Regression and Ridge Regression had slightly higher top-10 hit rates, we chose Gradient Boosting because it performed better at predicting the magnitude of passenger time loss. These images showcase that.

<img width="1706" height="630" alt="image" src="https://github.com/user-attachments/assets/facd0cb1-60f8-476d-849a-267477933ce1" />

The purpose of objective 5 was to utilize machine learning to predict which routes will experience the biggest increase in passenger time loss the following month. Here, we forecasted the data for November 2026, based on the data from October 2026, which is the last month in the data-set. We found that the MTA bus route with the largest predicted increase in passenger time lost is the B6 route in Brooklyn. The predicted increase in passenger time lost is 5,916 hours. Since Gradient Boosting achieved the lowest overall prediction error, we retrained it on all available historical training data before forecasting November 2026, as suggested by the TA. Some of the other MTA routes with the highest projected increases include the M101, Q53+, B100, and Q23.

<img width="990" height="540" alt="image" src="https://github.com/user-attachments/assets/9bb4bd3e-c2ea-46c0-b566-41981337a006" />

And to conclude, we suggest that the MTA should prioritize investigating routes with high historical passenger time loss and large predicted increases. The B6 and M101 should be considered priorities given their projected increases in passenger time loss for November 2026. The MTA could further investigate whether additional waiting time or additional riding time is contributing more to delays on these routes before determining whether improvements such as better bus spacing or dedicated bus lane enforcement would be appropriate.

Conclusion and Limitations

Overall, through this project, we found that accounting for both ridership and average delays gives us a better understanding of which bus routes have the greatest overall impact on passengers. We were also able to use historical data to predict future changes in passenger time loss, with gradient boosting performing the best in terms of overall prediction error. By considering both historical passenger time loss and predicted future increases, we believe that the MTA could better identify which routes should be prioritized for further investigation and improvements.

However, there are still some limitations to our analysis. Routes that have been operating for longer may naturally accumulate more total passenger time loss, and our models were only able to correctly identify around two to three of the actual top 10 routes experiencing the largest monthly increases on average. If we were to continue this project, we could incorporate additional data such as weather, traffic conditions, construction, and service disruptions to see if these factors could improve our predictions.
