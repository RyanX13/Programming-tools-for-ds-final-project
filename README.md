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
dataset and data cleaning
for this project I chose the MTA bus customer journey-focused metrics dataset. Before starting on any analysis I first performed data exploration and cleaning. First I checked for missing values, duplicates, incorrect data types, and other inconsistencies. 
First I converted the month column to datetime format and both the numbers of customers and customer journey time performance columns to numerical values so analysis can be done on them later. I also checked for exact duplicates and duplicate combinations of the columns that identify each record, and saw that none had any duplicates. I did however find one record with an unknown borough, a missing customer journey time performance value, and unusually negative additional waiting and riding times. Given those inconsistencies I decided to remove it from the dataset. 

I also looked at potential outliers in ridership, additional waiting time, and additional riding time, and while I noticed many extreme values, I also saw that they occurred repeatedly on specific routes as a pattern rather than isolated incidents. Since extreme delays/patterns are important to our analysis, I decided to retain these values rather than remove them automatically. Additionally, negative delay values were also retained since they represented time saves relative to scheduled service. 

Finally following the TA's advice, I checked for if our dataset included the covid months and noticed that it was missing 5 months from april to august 2020 due to COVID related disruptions, and we accounted for this gap in our analysis to avoid comparing non-consecutive months. After all this, our dataset had 70,708 records. 


Objective 1:
For objective 1, I needed to create a metric that accounts for both ridership and average delays. To do this, I first calculated the total additional journey time by adding the average additional waiting time and additional riding time. I then multiplied this value by the number of customers and divided by 60 to convert minutes into hours. The formula was Passenger Hours Lost = Number of Customers × (Additional Waiting Time + Additional Riding Time) / 60. 

After this I grouped the data by month and route to calculate the total passenger hours lost for each bus route each month. We believe that this metric is more important since it allows us to measure the overall impact of bus delays on passengers rather than solely looking at the average delay per passenger. For example, a route with relatively small delays but high ridership could have a greater overall impact than a route with significantly higher delays but low ridership.

Objective 2:
For objective 2, I wanted to investigate patterns in ridership, average delays, and total passenger time loss across months, boroughs, peak and off peak periods, and individual bus routes.

I first grouped the data by month to see how ridership, total passenger time loss, and average delay per passenger changed over time. <img width="1702" height="668" alt="image" src="https://github.com/user-attachments/assets/78786466-e64c-4cf2-89dd-ecb42e7a2d51" />


Aaron
For objective 4, we started by preparing the data. Because the raw MTA dataset reports both Peak and Off-Peak metrics separately, we first aggregated the data to one observation per route per month (df1) by summing "number_of_customers" and "passenger_hours_lost" across both service periods while preserving each route's borough and sorting chronologically.

And to help standard machine learning models capture patterns without data leakage, we engineered lag and seasonal features and a defined target variable. We also accounted for the major shift in data during COVID, as suggested by the TA.

And to test whether machine learning improves upon simple rules of thumb, we compared two regression algorithms, which were Linear Regression and Random Forest, against two historical trend baselines. We calculated the Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R^2. We found that Random Forest achieved the lowest overall average error, at 2,161.9 hours.

For objective 5, we forecasted next-month passenger time loss increases. We applied the trained Random Forest model to the most recent month in the dataset, which was October 2026, in order to forecast the passenger hours lost for every active route in November 2026. We found that the top projected increases are for the M15+, B6, B44, B1, and M15 bus routes. 

And to conclude, we suggest that the MTA should prioritize fixing the top high-volume corridors first. This includes the B6, BX12+, BX36, B35, and BX15. A "high volume corridor" refers to NYC's main, heavily traveled buses rather than a minor one. These five Brooklyn and Bronx routes account for the highest cumulative passenger-hours lost in the entire city. They all carry massive ridership along with frequent delays. And most of the lost time occurs while passengers wait at the bus stop, rather than during traffic. So this means that the MTA can focus on better bus spacing to prevent too many passengers on the same bus. 
