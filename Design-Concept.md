_This page shows the design concept of the dashboard which is based mostly on the [5. section "user needs" of the project's User Research](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/User-research)._

**Table of Contents**

- [1. List of Dashboard Views](#1-list-of-dashboard-views)
  * [1.1. Important views](#11-important-views)
  * [1.2. Optional views](#12-optional-views)
- [2. Information Architecture](#2-information-architecture)
- [3. Design Mockup](#3-design-mockup)
- [4. Additional features](#4-additional-features)
  * [3.1. Customizable Dashboard](#31-customizable-dashboard)
  * [3.2. Email altert](#32-email-altert)

# 1. List of Dashboard Views
_These are the possible views of the dashboard:_
## 1.1. Important views 
1. Overview: collection of most important visualizations
2. Controlling: revenue, profit, vehicles capacity, fuel costs, maintenance costs, insurance costs, vehicles on down, vehicles with late deliveries
3. Downtimes: Average fleet downtime, maintained vehicles, idle (parked) vehicles, vehicles in traffic jams, vehicles in accidents, vehicles that (excessive acceleration, speeding, breaking, oldest vehicles (increased potential for problems), vehicles lifespan, vehicles' schedule, overview of maintenance status, average accidents

   3.1. Maintenance Calendar (future, past, show duration of maintenance service)

   3.2. Realtime Map (vehicle status, vehicle position, zooming feature)

4. Vehicles Table: vehicles-id, vehicle type, driver, build year, status, ...

   4.1. Drivers Table: name, driven vehicles, evaluation (speeding, acceleration, consumption, ...)

   4.2. Deliveries Table: delivery product, customer, scheduled time

## 1.2. Optional views
* Sustainability: excessive acceleration, speeding, breaking, carbon footprint, engine load
* Customer Service: most important customers, product delivery goals reached, late deliveries, vehicles on side routes

# 2. Information Architecture

Our User Research conclusion was that we have two Main Target Groups for using the dashboard. On one side the Fleet Manager and on the other side the decision Maker. This also means that both user groups need different representations to make business relevant decisions. That's why we thought about creating different views. This way, the decision maker can see all relevant controlling data such as cost, carbon footprint, revenue and profit on his home page. The Fleet Manager can see in the Downtimes View which status the vehicles in the fleet have and how likely they are to break down or when they have to be serviced and can then make his decisions. The vehicle view serves both target groups. There you can search for specific vehicles or drivers depending on the business case.

_This show the information architecture for the dashboard:_
![Data Science Project](https://user-images.githubusercontent.com/33202527/88210369-614d5a80-cc54-11ea-82c3-8fd53ce54ece.png)

# 3. Design Mockup
The design mockup was created with the mockup tool Balsamiq. It is based mostly on the [5. section "user needs" of the project's User Research](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/User-research).

_Note: During the programming process, individual views were adjusted a little bit, because we noticed during this process that we could reduce a view. We decided to turn the Controlling View into the Home View and to add important key figures to the top of the maps. This creates more efficiency and is easier to understand and use from a usability perspective._

The Balsamiq mockup can be found here: [Balsamiq Fleet Board Mockup](https://balsamiq.cloud/snuv5e3/pt023u/r790E)

**1. Overview**

![1  Overview](https://user-images.githubusercontent.com/33202527/83541727-51d64e80-a4fa-11ea-9780-f26948fc9eac.png)

**2. Controlling**

![2  Controlling ](https://user-images.githubusercontent.com/33202527/83534381-108d7100-a4f1-11ea-91fb-e598ec6f5538.png)

**3. Downtimes** 

![3  Downtimes](https://user-images.githubusercontent.com/33202527/83534387-12573480-a4f1-11ea-868e-a4d0948ca2ea.png)

**3.1. Maintenance Calendar**

![3 1  Realtime Map](https://user-images.githubusercontent.com/33202527/83534397-14b98e80-a4f1-11ea-92b6-72810f974ecb.png)

**3.2. Realtime Map**

![3 2  Maintenance Calendar](https://user-images.githubusercontent.com/33202527/83534402-15eabb80-a4f1-11ea-8114-87da62b1a734.png)

**4. Vehicles Table**

![4  Vehicles Table](https://user-images.githubusercontent.com/33202527/83534407-171be880-a4f1-11ea-94ec-9705c73facba.png)

**4.1. Drivers Table**

![4 1  Drivers Table](https://user-images.githubusercontent.com/33202527/83534416-1a16d900-a4f1-11ea-96ec-2152b5a9478a.png)

**4.2. Deliveries Table**

![4 2  Deliveries Table](https://user-images.githubusercontent.com/33202527/83534423-1be09c80-a4f1-11ea-9764-147912e0873f.png)

**Brainstorming**
_These diagrams were created at the start of the design mockup to have all possibilities laid out_

![Brainstorming 1](https://user-images.githubusercontent.com/33202527/83534437-1daa6000-a4f1-11ea-88c9-fb1342ab8923.png)

![Brainstorming 2](https://user-images.githubusercontent.com/33202527/83534444-1f742380-a4f1-11ea-87cf-ba9856972274.png)


# 4. Additional features
## 3.1. Customizable Dashboard
_It would be create if users could customize their dashboard based on their preferences. For example select, add, or delete certain data visualizations or create completely new views._
## 3.2. Email altert
_If there are problems, users automatically get an email (e.g. vehicle stolen)_