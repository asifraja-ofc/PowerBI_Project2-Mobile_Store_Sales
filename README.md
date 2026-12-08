📱 Mobile Sales Analysis Dashboard (Power BI)

1. Project Overview

This project is a single-page, interactive Power BI dashboard that analyzes mobile phone sales. It gives a business user one place to see how much is being sold, which mobile models and brands perform best, where sales come from, how customers pay, how happy they are, and how sales move across months and days of the week.

Business questions the dashboard answers

How much revenue are we making, and how many units and transactions does that come from?
Which mobile models and brands sell the most?
Which cities generate the most sales?
Which payment methods do customers prefer?
How satisfied are customers (ratings)?
How do sales change over time (month, day, and weekday)?

2. Key Performance Indicators (KPIs)

Four KPI cards sit at the top of the dashboard:

KPI	What it tells you
Total Sales	Total revenue generated
Total Quantity	Total number of mobile units sold
Transactions	Total number of sales transactions
Average Price	Average selling price per unit

4. Dashboard Components
#	Visual                      	Chart type                    	Fields used   :  	Purpose
1	Month slicer                	Slicer (tiles)                	Date → Month   :  	Filter the whole dashboard by month
2	Brand slicer                	Slicer (tiles)	                Brand (tooltip: Total Quantity, Transactions)   :	  Filter by brand and preview units and transactions on hover
3	KPI cards	                    Card (4 values)	                Total Sales, Total Quantity, Transactions, Average Price   :	  Headline business numbers
4	Sales by City	                Map	                            City, Total Sales (bubble size)   :	  Shows which locations sell the most
5	Units Sold trend              Line chart                    	Date → Month → Day, Units Sold   :	  Tracks sales volume over time, with drill-down from month to day
6	Top Selling Mobile Model    	Bar chart(Top 3 filter)        	Mobile Model, Total Sales   :	  Shows the 3 best-selling models by revenue
7	Payment Method split         	Pie chart (% of total labels)	  Payment Method, Transactions   :  	Shows how customers prefer to pay
8	Customer Rating	              Funnel chart                  	Customer Ratings   :	  Shows how ratings are distributed
9	Sales by Day of Week	        Area chart                    	Day Name, Total Sales   :  	Shows which weekdays are strongest
10	Design elements	            Shapes + logo image            	–	        :   Card-style layout and branding
   
Recommendations
Stock up on the top 3 models ahead of peak months so popular models do not run out.
Focus marketing on high-performing cities, and run local offers in low-performing ones.
Promote the preferred payment method (and offers such as cashback on cards or UPI) to speed up checkout.
Schedule promotions on the weakest weekdays and months to even out sales.
Follow up on low ratings to improve service and after-sales support.

5. Tools & Skills Demonstrated
Power BI Desktop: data modeling, DAX measures (Total Sales, Total Quantity, Transactions, Average Price), date hierarchy
Visualization: KPI cards, map, line, bar (Top N filter), pie, funnel and area charts
Dashboard design: slicers, cross-filtering, tooltips, card layout, custom theme
Business analysis: turning sales data into insights and recommendations

6. How to Use This Project
Download Dashboard.pbix from this repository.
Open it in Power BI Desktop (free from Microsoft).
Use the Month and Brand slicers to filter, and click any chart element to cross-filter the rest.

7. Acknowledgement
This project was created as part of the Skill Course by Mr. Satish Dhawale. Thank you for the guidance and learning material.

10. Author
Asif Raja 
LinkedIn link : https://www.linkedin.com/in/asif-raja-b9364324a/ 
Email : asifraja.ofc@gmail.com
