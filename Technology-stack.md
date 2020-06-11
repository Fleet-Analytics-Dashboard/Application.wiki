_This section is about identifying the right technology for the project's goals_

**Table of Contents**
- [1. Solution approach](#1-solution-approach)
- [2. Web applications stacks](#2-web-applications-stacks)
- [3. Data pipelines](#3-data-pipelines)
- [4. Database Management Systems](#4-database-management-systems)
- [5. Data Science Tools](#5-data-science-tools)
- [6. Distributed Computing Systems](#6-distributed-computing-systems)

# 1. Solution approach
_First, a minimum viable product will be build. If there is enough time left, more and more features will be implemented:_

## 1.1. Local solution (Minimum viable product)
_A minimum viable product will be build with just enough features to satisfy early customers and provide feedback for future product. It should preferably be technically scalable and will consists of:_

* [Dash](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python frontend framework for building web dashboards (facilitates Flask, Plotly.js, and React.js)
* [Batch processing of the telematic data with Pandas](https://realpython.com/python-data-cleaning-numpy-pandas/): for data cleaning


## 1.2. Solution deployed on VM
* [Dash](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python frontend framework for building web dashboards (facilitates Flask, Plotly.js, and React.js)
* [Batch processing of the telematic data with Pandas](https://realpython.com/python-data-cleaning-numpy-pandas/): for data cleaning
* **[Flask](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python backend framework**
* **[WSGI HTTP Server](https://datasciencecampus.github.io/deploy-dash-with-gcp/)**
* **[Google Cloud App Engine](https://cloud.google.com/appengine)**

## 1.3. Solution with database connection and analytics
_The optimal dashboard should have the following technology (the more difficult technology will be implemented step by step):_

* [Dash](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python frontend framework for building web dashboards (facilitates Flask, Plotly.js, and React.js)
* [Flask](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python backend framework
* [WSGI HTTP Server](https://datasciencecampus.github.io/deploy-dash-with-gcp/)
* [Google Cloud App Engine](https://cloud.google.com/appengine)
* **[Data science with Pandas and Numpy](https://towardsdatascience.com/beginners-guide-to-data-science-libraries-in-python-4b1a9326b712): for providing deeper insights into data**

## 1.4. Solution whose data gets computed distributively
* [Dash](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python frontend framework for building web dashboards (facilitates Flask, Plotly.js, and React.js)
* [Flask](https://datasciencecampus.github.io/deploy-dash-with-gcp/): Python backend framework
* [WSGI HTTP Server](https://datasciencecampus.github.io/deploy-dash-with-gcp/)
* [Google Cloud App Engine](https://cloud.google.com/appengine)
* [Data science with Pandas and Numpy](https://towardsdatascience.com/beginners-guide-to-data-science-libraries-in-python-4b1a9326b712): for providing deeper insights into data
* **[Apache Spark with PhySpark or Modin with Ray](https://medium.com/@tomaspeluritis/war-of-data-frames-i-r-a-p-read-aggregate-and-print-cd37b8f8849c): for the distribution of data analysis and streaming processing**
* **[PredictionIO, TensorFlow or Leaf](https://stackshare.io/stackups/leaf-vs-predictionio-vs-tensorflow): for training data for forecasting certain outcomes**

# 2. Web applications stacks
_The **Python Dash web application stack** was chosen for this project. It is easier to scale and provides more complex and dynamic data visualizations than the stack with the **Angular dashboard with Python analytics tools**. Most team members want to work with Python, therefore the Shiny was discarded._

## 2.1. Python Dash
_Dash is a productive Python framework for building web applications. Written on top of Flask, Plotly.js, and React.js, Dash is ideal for building data visualization apps with highly custom user interfaces in pure Python. It's particularly suited for anyone who works with data in Python_

* python framework Dash for building web dashboards (facilitates Flask, Plotly.js, and React.js)
* batch processing of the telematic data (leaving the option open to implement streaming processing later)

**Characteristics**
* Dash apps are rendered in the web browser. You can deploy your apps to servers and then share them through URLs. 
* Since Dash apps are viewed in the web browser, Dash is inherently cross-platform and mobile ready. 
* Every aesthetic element of the app is customizable: The sizing, the positioning, the colors, the fonts. Dash apps are built and published in the Web, so the full power of CSS is available. 
* CSS and default styles are kept out of the core library for modularity, independent versioning, and to encourage Dash App developers to customize the look-and-feel of their apps. The Dash core team maintains a core style guide [here](https://codepen.io/chriddyp/pen/bWLwgP).
* While Dash apps are viewed in the web browser, you don’t have to write any Javascript or HTML. Dash provides a Python interface to a rich set of interactive web-based components.
* Dash ships with a Graph component that renders charts with plotly.js. Plotly.js is a great fit for Dash: it’s declarative, open source, fast, and supports a complete range of scientific, financial, and business charts.

## 2.2. Angular dashboard with Python analytics tools
* Python web framework with Flask or Django
* Python data analytics tool (e.g. Pandas)
* dashboard with Angular, Angular Material UI components, and a respective data visualization tool (e.g. ngxchart)

**Python Libraries for Data Science**
1. Pandas
2. NumPy
3. SciPy
4. Matplotlib 
5. TensorFlow

Reference: [Top 10 Python Libraries for Data Science](https://towardsdatascience.com/top-10-python-libraries-for-data-science-cd82294ec266)

**Angular data visualization tools**
1. [ngx-charts](https://swimlane.github.io/ngx-charts/#/ngx-charts/bar-vertical)
2. [Angular Bootstrap Charts](https://mdbootstrap.com/docs/angular/advanced/charts/)
3. [DlChart](https://chtau.github.io/dlChartDoc/)
4. [ng2-charts](https://valor-software.com/ng2-charts/)
5. [ngx-echarts](https://xieziyu.github.io/ngx-echarts/)
6. [canvasJS](https://canvasjs.com/angular-charts/)
7. [d3.js](https://medium.com/ag-grid/data-visualisation-for-enterprise-with-angular-and-d3-54165a2778a6)
***
References
* [8 Best Angular Chart Libraries](https://www.ngdevelop.tech/best-angular-chart-libraries/)
* [10 best Angular chart libraries](https://www.dunebook.com/angular-chart-library)

## 2.3. Shiny
_Shiny is an open source R package that provides an elegant web framework for building web applications and dashboards straight from R. It helps you turn your analyses into interactive web applications without requiring HTML, CSS or JavaScript knowledge. You have two package options for building Shiny dashboards: **flexdashboard** and **shinydashboard**:_

### 2.3.1. Flexdashboard
The flexdashboard is an easy interactive dashboard for R that uses R Markdown to publish a group of related data visualizations as a dashboard. Is supports a wide variety of components, including htmlwidgets, base, lattice, grid graphics, tabular data, gauges, value boxes and text annotations. It can only run interactive code clientside (in embedded JavaScript). 

**Characteristics**

* Flexible: includes easy to specify row and column-based layouts with intelligent re-sizing to fill the browser
* Adapted for display on mobile devices
* Offer storyboard layouts for presenting sequences of visualizations 
* Static or dynamic 
* CSS flexbox layout

### 2.3.2. Shinydashboard
The Shinydasboard is a more complex dashboard that uses Shiny UI code and offers a lot more functionality to your dashboard. It can implement any layout and contains more specific widgets designed to work in a dashboard layout.

**Characteristics**

* Uses Shiny UI code
* Dynamic
* Bootstrap grid layout 
* Not quite as easy 

# 3. Data pipelines
_For this project, data needs to be gathered from various sources and made available for analysis and visualization. Data can either processed (retrieved, transformed, and classified) only once in a batch or as continuously in a stream. This project will use first batch processing. If there is enough time left, stream processing will be implemented. The reference of this article and further information can be found here: (Big Data Battle: Batch Processing vs Stream Processing)[https://medium.com/@gowthamy/big-data-battle-batch-processing-vs-stream-processing-5d94600d8103]

A all-in-one solution to build data pipelines is (Apache Hadoop)[https://subscription.packtpub.com/book/application_development/9781788995092/1/ch01lvl1sec14/overview-of-the-hadoop-ecosystem]. It is a collection of open-source software utilities that facilitate using a network of many computers to solve problems involving massive amounts of data and computation. This diagram shows a brief overview of the Hadoop ecosystem in the Apache technology stack: ![image](https://user-images.githubusercontent.com/33202527/82122957-07816d80-9797-11ea-90cd-ba170ce9d384.png)

### 3.1. Batch
Batch processing is where the processing happens of blocks of data that have already been stored over a period of time. For example, processing all the transaction that have been performed by a major financial firm in a week. This data contains millions of records for a day that can be stored as a file or record etc.

**Possible solutions**

* Spark (Apache Spark - quick start guide)[https://spark.apache.org/docs/latest/quick-start.html]
* Ignite
* direct solution: uploading a csv file with the data into the source code of the application
* Hadoop MapReduce ![image](https://user-images.githubusercontent.com/33202527/82120315-6342fb00-9785-11ea-9a7f-a3c6666e334c.png)

### 3.2. Streaming
Stream processing allows to get analytics results in real time. It enables to process data in real time as they arrive. Thereby, data cam be fed into an analytics tools as soon as they get generated. Apache Spark enables the distribution of data analysis (also in the cloud) The following figure gives you a detailed explanation how Spark process data in real time: ![image](https://user-images.githubusercontent.com/33202527/82120372-ca60af80-9785-11ea-8972-cabd3d0d49d4.png)

**Possible solution**

* Cron Job (manually fetching the data every x seconds
* Delta lake (Databricks): costs too much (Apache HBase alternatively)
* A virtual machine like (Google Cloud)[https://console.cloud.google.com/getting-started?pli=1] for the data simulation and streaming of the data to the application. Possible streaming solutions are:  
   * Apache Kafka
   * Apache Flink
   * Apache Storm

# 4. Database Management Systems
_PostgreSQL was chosen from these options: PostgreSQL, SQLite, MySQL. The reason for this is that it has a better support than MySQL for Python. Further, SQLite ist not supported by the Google Cloud Database Service._

**Resources:**

* [Why is PostgreSQL a good database choice](https://www.fullstackpython.com/postgresql.html)
* [Which database engine to choose for Django app?](https://stackoverflow.com/questions/9540154/which-database-engine-to-choose-for-django-app)
* [Why it is not possible to setup a SQLite database on a Google Cloud VM](https://stackoverflow.com/questions/28184630/open-sqlite-database-on-google-app-engine)

# 5. Data Science Tools
_Due to the previous team's knowledge, Pandas and NumPy was choosen as data science Python libraries. If we want more performance, Modin in combination with Ray could be a great option._
* [Pandas](https://towardsdatascience.com/beginners-guide-to-data-science-libraries-in-python-4b1a9326b712): library for data analysis and manipulation in Python
* [NumPyy](https://towardsdatascience.com/beginners-guide-to-data-science-libraries-in-python-4b1a9326b712): provides all of the basic functions in scientific computing and is able to process lots of data quickl
* [Modin](https://towardsdatascience.com/get-faster-pandas-with-modin-even-on-your-laptops-b527a2eeda74)): enables working with large data sets while writing with the Pandas syntax
* [Wget](https://medium.com/analytics-vidhya/python-libraries-for-data-science-other-than-pandas-and-numpy-95da30568fad): utility for non-interactive download of files from the Web. 
* [Pendulum](https://medium.com/analytics-vidhya/python-libraries-for-data-science-other-than-pandas-and-numpy-95da30568fad): Python package to ease datetimes manipulations

Resource: [Beginner’s Guide to Data Science Libraries in Python](https://towardsdatascience.com/beginners-guide-to-data-science-libraries-in-python-4b1a9326b712)

# 6. Distributed Computing Systems
_If there is enough time left, one of these solution will be implemented for faster computation of data_
* [Ray](https://github.com/ray-project/ray): framework for building and running distributed applications
* [Dataproc with PySpark](https://cloud.google.com/dataproc/docs/tutorials): provides tools for batch processing, querying, streaming, and machine learning