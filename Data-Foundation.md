_This page consists all of the research done to decide on the right data foundation for this project_

# 1. Batch analysis
_Processing and analysing blocks of data that have already been stored over a period of time. For example, every 20 minutes all the transaction that have been performed by a major financial firm in a week is processed and analysed. This data contains millions of records for a day that can be stored as a file. Tools for processing data in batches are for example Hadoop MapReduce._

Reference: https://medium.com/@gowthamy/big-data-battle-batch-processing-vs-stream-processing-5d94600d8103

## Possible Data Sources
### Data Set from the Master Thesis

### NREL Fleet DNA project Truck Platooning Data [Link](https://data.world/smartcolumbusos/636302d3-1197-4d38-9abf-9ffef44d4570)
This data represents fleet DNA data collected between 07/2008 to 07/2014 by NREL. Commercial fleet vehicle operating data including vehicle speed distribution, starts, stops, braking, idling time, kinetic intensity, etc., are collected from 486 vehicles over a span of 4705 days.

Huge Data Set with 4,705 rows, 372 columns. Columns also Contain information like percentiles, mean values, ...


# 2. Real-time analysis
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

## 2.2 "TAPAS Cologne" Scenario
[sourceforge repository](https://sourceforge.net/projects/sumo/)
or
[TAPAS Cologne Information in SUMO documentation](https://sumo.dlr.de/docs/Data/Scenarios/TAPASCologne.html)

The TAPAS Cologne scenario is assumed to be one of the largest - if not THE largest - freely available traffic simulation data set. Regarding the scenario size, both the road network and the traffic demand are given in a good quality. Nonetheless, many important information is missing or wrong and much further effort is needed to make the scenario realistic and complete.

## 2.3. Summary
I was unable to find any sample data of a SUMO simulation. Sumo might be a bit of an overkill for our project since can do way more than we need. We would need some time just for the setup of the simulation even if we decide to use the Cologne scenario.
I was unable to find any sample Data so far.
## Low key solution
* Import data via cron job