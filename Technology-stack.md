_This section is about identifying the right technology for the project's goals_

**Table of Contents**
- [1. Visualization Technology Stacks](#1-visualization-technology-stacks)
  * [1.1. Shiny](#11-shiny)
  * [1.2. Dash](#12-dash)
  * [1.3. Angular Web App](#13-angular-web-app)
- [2. Pipelines](#2-pipelines)
  * [2.1. Batch](#21-batch)
  * [2.2. Streaming](#22-streaming)

# 1. Visualization Technology Stacks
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
* Frontend: Angular, Angular Material, Angular data visualization tools (see below), SCSS, HTML5
* Backend: Python app functionalities, Flask/Django Python Framework, PostgreSQL/MongoDB database, Nginx server, 

**Tutorials**

* For streaming data: https://www.udemy.com/course/django-python/
* 

**Angular data visualization tools**
1. [ngx-charts](https://swimlane.github.io/ngx-charts/#/ngx-charts/bar-vertical)
2. [Angular Bootstrap Charts](https://mdbootstrap.com/docs/angular/advanced/charts/)
3. [DlChart](https://chtau.github.io/dlChartDoc/)
4. [ng2-charts](https://valor-software.com/ng2-charts/)
5. [ngx-echarts](https://xieziyu.github.io/ngx-echarts/)
6. [canvasJS](https://canvasjs.com/angular-charts/)
7. [d3.js](https://medium.com/ag-grid/data-visualisation-for-enterprise-with-angular-and-d3-54165a2778a6)
***
**Reason for choosing ngx-charts**
* uses d3 for the excellent math functions, scales, axis and shape generators, etc
* uses Angular to render and animate the SVG elements with all of its binding and speed goodness
* allows to customize the styling using CSS
***
References
* [8 Best Angular Chart Libraries](https://www.ngdevelop.tech/best-angular-chart-libraries/)
* [10 best Angular chart libraries](https://www.dunebook.com/angular-chart-library)

# 2. Pipelines
## 2.1. Batch

## 2.2. Streaming
### Cron Job

### Apache Kafka

### Apache Spark
**for both: Further research might be necessary later in the project**