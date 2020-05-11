_This section is about identifying the right technology for the project's goals_

**Table of Contents**
  * [1. Shiny](#1-shiny)
    + [Flexdashboard](#flexdashboard)
    + [Shinydashboard](#shinydashboard)
  * [2. Dash](#2-dash)
  * [Streaming Data](#streaming-data)
    + [Apache Kafka](#apache-kafka)
    + [Apache Spark](#apache-spark)

# 1. Visualization Technologies 
## 1.1. Shiny
Shiny is an open source R package that provides an elegant web framework for building web applications and dashboards straight from R. It helps you turn your analyses into interactive web applications without requiring HTML, CSS or JavaScript knowledge. 

You have two package options for building Shiny dashboards: flexdashboard and shinydashboard. 

### Flexdashboard
The flexdashboard is an easy interactive dashboard for R that uses R Markdown to publish a group of related data visualizations as a dashboard. Is supports a wide variety of components, including htmlwidgets, base, lattice, grid graphics, tabular data, gauges, value boxes and text annotations. It can only run interactive code clientside (in embedded JavaScript). 

**Characteristics**
* Flexible: includes easy to specify row and column-based layouts with intelligent re-sizing to fill the browser
* Adapted for display on mobile devices
* Offer storyboard layouts for presenting sequences of visualizations 
* Static or dynamic 
* CSS flexbox layout

### Shinydashboard

The Shinydasboard is a more complex dashboard that uses Shiny UI code and offers a lot more functionality to your dashboard. It can implement any layout and contains more specific widgets designed to work in a dashboard layout.

**Characteristics**
* Uses Shiny UI code
* Dynamic
* Bootstrap grid layout 
* Not quite as easy 

## 1.2. Dash 

Dash is a productive Python framework for building web applications. Written on top of Flask, Plotly.js, and React.js, Dash is ideal for building data visualization apps with highly custom user interfaces in pure Python. It's particularly suited for anyone who works with data in Python.

**Characteristics**
* Dash apps are rendered in the web browser. You can deploy your apps to servers and then share them through URLs. 
* Since Dash apps are viewed in the web browser, Dash is inherently cross-platform and mobile ready. 
* Every aesthetic element of the app is customizable: The sizing, the positioning, the colors, the fonts. Dash apps are built and published in the Web, so the full power of CSS is available. 
* CSS and default styles are kept out of the core library for modularity, independent versioning, and to encourage Dash App developers to customize the look-and-feel of their apps. The Dash core team maintains a core style guide [here](https://codepen.io/chriddyp/pen/bWLwgP).
* While Dash apps are viewed in the web browser, you don’t have to write any Javascript or HTML. Dash provides a Python interface to a rich set of interactive web-based components.
* Dash ships with a Graph component that renders charts with plotly.js. Plotly.js is a great fit for Dash: it’s declarative, open source, fast, and supports a complete range of scientific, financial, and business charts.

## 1.3. Angular Web App 
* Frontend: Angular, Angular Material, ngxcharts, SCSS, HTML5
* Backend: Python app functionalities, Flask/Django Python Framework, PostgreSQL/MongoDB database, Nginx server, 

**Tutorials**

* For streaming data: https://www.udemy.com/course/django-python/
* 

## 2. Pipelines
## 2.1. Batch

## 2.2. Streaming
### Cron Job

### Apache Kafka

### Apache Spark
**for both: Further research might be necessary later in the project**