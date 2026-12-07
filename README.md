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

Aaron
For objective 4, we started by preparing the data. Because the raw MTA dataset reports both Peak and Off-Peak metrics separately, we first aggregated the data to one observation per route per month (df1) by summing "number_of_customers" and "passenger_hours_lost" across both service periods while preserving each route's borough and sorting chronologically.

And to help standard machine learning models capture patterns without data leakage, we engineered lag and seasonal features and a defined target variable. We also accounted for the major shift in data during COVID, as suggested by the TA.

And to test whether machine learning improves upon simple rules of thumb, we compared two regression algorithms, which were Linear Regression and Random Forest, against two historical trend baselines. We calculated the Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R^2. We found that Random Forest achieved the lowest overall average error, at 2,161.9 hours.

For objective 5, we forecasted next-month passenger time loss increases. We applied the trained Random Forest model to the most recent month in the dataset, which was October 2026, in order to forecast the passenger hours lost for every active route in November 2026. We found that the top projected increases are for the M15+, B6, B44, B1, and M15 bus routes. 

And to conclude, we suggest that the MTA should prioritize fixing the top high-volume corridors first. This includes the B6, BX12+, BX36, B35, and BX15. A "high volume corridor" refers to NYC's main, heavily traveled buses rather than a minor one. These five Brooklyn and Bronx routes account for the highest cumulative passenger-hours lost in the entire city. They all carry massive ridership along with frequent delays. And most of the lost time occurs while passengers wait at the bus stop, rather than during traffic. So this means that the MTA can focus on better bus spacing to prevent too many passengers on the same bus. 
