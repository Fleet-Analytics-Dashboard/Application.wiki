_This page consists all of the research done to decide on the right data foundation for this project_

# 1. Batch data
_Processing and analysing blocks of data that have already been stored over a period of time. For example, all the transaction that have been performed by a major financial firm in a week. This data contains millions of records for a day that can be stored as a file. Tools for processing data in batches are for example Hadoop or MapReduce._

Reference: [Batch Processing vs Stream Processing
 ](https://medium.com/@gowthamy/big-data-battle-batch-processing-vs-stream-processing-5d94600d8103)

## 1.1. NREL Fleet DNA project Truck Platooning Data
_This data represents fleet DNA data collected between 07/2008 to 07/2014 by NREL. Commercial fleet vehicle operating data including vehicle speed distribution, starts, stops, braking, idling time, kinetic intensity, etc., are collected from 486 vehicles over a span of 4705 days._

The raw data can be found here: [NREL Fleet DNA project Truck Platooning Data](https://data.world/smartcolumbusos/636302d3-1197-4d38-9abf-9ffef44d4570)

**Truck Platooning Explanation**

Truck platooning is the linking of two or more trucks in convoy, using connectivity technology and automated driving support systems. These vehicles automatically maintain a set, close distance between each other when they are connected for certain parts of a journey, for instance on motorways.
The truck at the head of the platoon acts as the leader, with the vehicles behind reacting and adapting to changes in its movement – requiring little to no action from drivers.

Resource: [Truck platooning explanation](https://www.acea.be/uploads/publications/Platooning_roadmap.pdf)

**Data Set Explanation**

Information regarding the generation of the Dataset can be found here: [Fleet DNA Project – Data Dictionary for Public Download Files](https://www.nrel.gov/docs/fy14osti/62572.pdf)

Overview of all attributes and rough summary can be viewed in this excel file: [NREL data overview](https://hdmstuttgartde-my.sharepoint.com/:x:/g/personal/ts170_hdm-stuttgart_de/EQ8tYxWNVxlGuELcVNVNVLcBjXW0F0mFaVj2zhUwEodKwQ?e=z76tbz)

**Findings**
- Every column represents one day for one vehicle + driver
- Everything in American units
- No explanation for the calculation of some values

- Speed analysis
  - Time and distance spend in different speed ranges
  - Analysis for the fastest and most efficient route
  - Reduce downtimes
  - Speed in miles per hour
- Acceleration and deceleration events
  - Feet per second squared
  - Acceleration/deceleration events per mile
  - Reduce for less fuel consumption
- Number of stops
  - Filtered by duration of stops
  - Stops per mile
- Vehicle elevation
  - Elevation gained/lost
  - Height change on the track
  - Could be used to optimise the route and fuel consumption
- Power density
  - Kinetic power density
  - Aerodynamic power density
  - Rolling power density
  - Potential energy
- Comparison with road data
  - Different category of roads
    - C1 (80 mph + speed limit)
    - C2 (70 - 80 mph speed limit)
    - C3 (60 - 70 mph speed limit)
    - C4 (50 - 60 mph speed limit)
    - C5 (40 - 50 mph speed limit)
  - Acceleration, Speed and Distance covered on different categories

# 2. Real-time data
_Stream processing is a golden key if you want analytics results in real time.  Stream processing allows you to feed data into analytics tools as soon as they get generated and get instant analytics results. There are multiple open source stream processing platforms such as Apache Kafka, Apache Flink, Apache Storm, WSO2 Stream Processor. These are possible solutions for doing real-time data analytics are:_

Reference: https://medium.com/@gowthamy/big-data-battle-batch-processing-vs-stream-processing-5d94600d8103

## 2.1. SUMO (Simulation of Urban MObility)
[SUMO website](https://sumo.dlr.de/docs/index.html)
SUMO is a traffic simulation package. It is meant to be used to simulate networks of a city's size, but you can of course use it for smaller networks and larger, too, if your computer power is large enough.
**Usage Examples**
Since 2001, the SUMO package has been used in the context of several national and international research projects. The applications included:
- traffic lights evaluation
- route choice and re-routing
- evaluation of traffic surveillance methods
- simulation of vehicular communications
- traffic forecast

### 2.1.1. "TAPAS Cologne" Scenario
[SourceForge repository](https://sourceforge.net/projects/sumo/)
or
[TAPAS Cologne Information in SUMO documentation](https://sumo.dlr.de/docs/Data/Scenarios/TAPASCologne.html)

The TAPAS Cologne scenario is assumed to be one of the largest - if not THE largest - freely available traffic simulation data set. Regarding the scenario size, both the road network and the traffic demand are given in a good quality. Nonetheless, much important information is missing or wrong and much further effort is needed to make the scenario realistic and complete.

### 2.1.2. Simulation/Output
[reference](https://sumo.dlr.de/docs/Simulation/Output.html)
All output files written by SUMO are in XML-format by default. However, with the python tool xml2csv.py you can convert any of them to a flat-file (CSV) format which can be opened with most spread-sheet software. If you need a more compressed but still "standardized" binary version, you can use xml2protobuf.py. Furthermore all files can use a custom binary format which is triggered by the file extension .sbx.
**Available Outputs:**
- **raw vehicle positions dump:** all vehicle positions over time contains: positions and speeds for all vehicles for all simulated time steps used for: obtaining movements of nodes (V2V, for ns-2)
- **fcd output:** Floating Car Data includes name, position, angle and type for every vehicle
- **trajectories output:** Trajectory Data following includes name, position, speed and acceleration for every vehicle following the Amitran standard
- **surrogate safety measures (SSM):** Output of safety related measures, headway, brake rates, etc
- **vehivle-based information:**
  - **trip information:** aggregated information about each vehicle's journey (optionally with emission data)
  - **vehicle routes information:** information about each vehicle's routes over simulation run
  - **stop output:** information about vehicle stops and loading/unloading of persons and containers
  - **battery usage:** information about battery state for electric vehicles

**Summary**
Sumo might be a bit of an overkill for our project since can do way more than we need. We would need some time just for the setup of the simulation even if we decide to use the Cologne scenario. As described above the Data-Output of the Simulation is quite informative and could be very useful for our project. Setting up the Simulation with the Colone Scenario could produce realistic and rich Data-Outputs, if we can master the setup in time.

## 2.2. CARLA Simulator
CARLA has been developed from the ground up to support development, training, and validation of autonomous driving systems. In addition to open-source code and protocols, CARLA provides open digital assets (urban layouts, buildings, vehicles) that were created for this purpose and can be used freely. The simulation platform supports flexible specification of sensor suites, environmental conditions, full control of all static and dynamic actors, maps generation and much more.

CARLA is designed as a client-server system. The server runs and renders the CARLA world. The client provides an interface for users to interact with the simulator by controlling the agent vehicle and certain properties of the simulation.
**Measurements and sensor readings** 
The client receives from the server the following information about the world and the player’s state:
- **Player Position:** The 3D position of the player with respect to the world coordinate system.
- **Player Speed:** The player’s linear speed in kilometres per hour.
- **Collision:** Cumulative impact from collisions with three different types of objects: cars, pedestrians, or static objects.
- **Opposite Lane Intersection:** The current fraction of the player car footprint that overlaps the opposite lane.
- **Sidewalk Intersection:** The current fraction of the player car footprint that overlaps the sidewalk.
- **Time:** The current in-game time.
- **Player Acceleration:** A 3D vector with the agent’s acceleration with respect to the world coordinate system.
- **Player Orientation:** A unit-length vector corresponding to the agent car orientation.
- **Sensor readings:** The current readings from the set of camera sensors.
- **Non-Client-Controlled agents information:** The positions, orientations and bounding boxes for all pedestrians and cars present in the environment.
- **Traffic Lights information:** The position and state of all traffic lights.
- **Speed Limit Signs information:** Position and readings from all speed limit signs.
[Reference](http://proceedings.mlr.press/v78/dosovitskiy17a/dosovitskiy17a.pdf) Page 11

## Low key solution
* Import data via cron job