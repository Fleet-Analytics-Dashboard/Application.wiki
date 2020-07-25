_The solution was build based on [CRISP-DM](https://en.wikipedia.org/wiki/Cross-industry_standard_process_for_data_mining). Not only the data, but also the business and user goals were evaluated during the "Evaluation" stage.  

# 1. Busines and Data Understanding
1. Research: Conduct [research](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Research) for identifying the business needs, user needs, competitors the respective target groups
2. [Research data foundation](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Data-Foundation): evaluate different data sets and choosen the best fit for our business and user goals
3. Create [design concept](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Design-Concept): create information architecture and design mockup using Balsamiq

# 2. Data Preparation and Modeling
1. [Data Preperation](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Data-Science): batch processing of the telematic automotive fleet data with [Pandas](https://realpython.com/python-data-cleaning-numpy-pandas/)
2. [Data Modeling](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Data-Science): create conceptual data models for the data to be stored in the database
3. With the prepared data, create CSV files based on the data models for the Dash visualizations

# 3. Data Preparation and MVP
_A minimum viable product is build with just enough features to satisfy early customers, provide feedback for the future solution_
1. Familiarizing with the functionalities and possibitilies of the Dash framework on the basis of the [official documentation](https://dash.plotly.com/)
2. [Familiarize with Data science libaries Pandas and Numpy](https://towardsdatascience.com/beginners-guide-to-data-science-libraries-in-python-4b1a9326b712)
3. [Setting up initial Dash project](https://datasciencecampus.github.io/deploy-dash-with-gcp/): setup the dashboard and using the CSV files to create the first data visualizationsx

# 4. Setup Deployable Solution
1. [Prepare application for application](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Setup up a Gunicorn HTTP Server in the app.yaml, creating requirements.txt with necessary dependencies, as well as optimizing the main.py for deployment
2. Setup Dash application on Virtual Machine of the Google Cloud Compute Engine [see app.yaml and app.main in repository](https://github.com/Fleet-Analytics-Dashboard/Application)
3. [Deploy application](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Lessons-Learned#5-deploying-dash-application-on-google-compute-engine): based on instructions

# 5. Create Dash views with a PostgreSQL database connection
1. [Setup PostgreSQL database on Google CLoud SQL](https://cloud.google.com/sql/docs)
2. [Stimulate needed data points](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Data-Science): due to the need of additional data for visualizations, data points were simulated using NumPy's random functions
3. [Create tables with adequate attributes based on the data models](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Data-Science)
4. [Creating maintenance prediction using XGBoost](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Data-Science): based on simulated sensor data, the team predicted the time left until next maintenance 
5. [Create Dash views based on Design Mockup](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Dashboard-Explanation): Home, Downtimes, and Vehcile Overview pages were created, which consist of data visualizations for the respective target groups (fleet managers, controllers, and financial officers). The necessary data were shifted from the CSV files to a connection with the tables of the PostgreSQL database.
6. [Deploy new version of the dashboard](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/Lessons-Learned#5-deploying-dash-application-on-google-compute-engine): based on instructions

