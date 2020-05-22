_This page shows the design concept of the dashboard, which was made with the mockup tool Balsamiq. It is based mostly on the [5. section "user needs" of the project's User Research](https://github.com/Fleet-Analytics-Dashboard/Application/wiki/User-research)._

The Balsamiq mockup can be found here: [Balsamiq Fleet Board Mockup](https://balsamiq.cloud/snuv5e3/pt023u/r790E)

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

# 2. Sitemap
_This show the information architecture for the dashboard:_
![image](https://user-images.githubusercontent.com/33202527/82690632-dc968e00-9c5c-11ea-9858-a5031ed8265d.png)

# 3. Additional features
## 3.1. Customizable Dashboard
_It would be create if users could customize their dashboard based on their preferences. For example select, add, or delete certain data visualizations or create completely new views._
## 3.2. Email altert
_If there are problems, users automatically get an email (e.g. vehicle stolen)_