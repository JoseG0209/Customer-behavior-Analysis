Customer Behavior Analysis Dashboard
Overview

This project presents an end-to-end data analysis solution focused on customer shopping behavior. Its objective is to transform raw transactional data into meaningful and actionable business insights through a structured data pipeline.

The workflow integrates data extraction, processing, storage, and visualization. Data is sourced from a CSV file, processed using Python, stored in PostgreSQL, and visualized through an interactive Power BI dashboard.

Objectives
Analyze customer purchasing behavior and trends
Identify top-selling products and categories
Evaluate revenue distribution across different customer segments
Detect patterns in customer activity and preferences
Compare key metrics such as purchase amount, frequency, and discount usage
Support data-driven decision-making through visual analytics
Tools and Technologies
Power BI (Data visualization and dashboard development)
Power Query (Data transformation)
DAX (Measures and calculated metrics)
Python (Pandas for data processing and cleaning)
PostgreSQL (Relational database management)
SQL (Data querying and analysis)
CSV (Raw data source)
Dataset

The dataset contains customer shopping behavior information, including the following attributes:

Customer ID
Age
Gender
Category
Item Purchased
Purchase Amount
Discount Applied
Subscription Status
Previous Purchases
Shipping Type
Payment Method
Review Rating
Location
Data Pipeline
1. Data Source

The project begins with a CSV file containing raw customer transaction data.

2. Data Processing (Python)

Data is cleaned and transformed using Python and the Pandas library. This stage includes handling missing values, standardizing column formats, and preparing the dataset for database integration.

3. Data Storage (PostgreSQL)

The processed data is loaded into a PostgreSQL database using Python libraries such as SQLAlchemy and psycopg2. This allows structured storage and efficient querying.

4. Data Analysis (SQL)

SQL queries are used to perform aggregations, generate metrics, and derive insights. This includes ranking products, analyzing revenue distribution, and segmenting customers.

5. Data Visualization (Power BI)

Power BI is connected to PostgreSQL to build an interactive dashboard. Data modeling is performed using Power Query and DAX, enabling the creation of dynamic visualizations and business metrics.

Key Insights
Revenue contribution by customer segments
Identification of top-performing products and categories
Analysis of discount impact on purchasing behavior
Comparison between subscribed and non-subscribed customers
Customer segmentation based on purchase frequency
Influence of shipping type on purchase behavior
Revenue distribution across different age groups
Conclusion

This project demonstrates a complete data analysis workflow, from raw data ingestion to the generation of business insights. It highlights the integration of multiple technologies and the application of data analysis techniques to support informed decision-making.