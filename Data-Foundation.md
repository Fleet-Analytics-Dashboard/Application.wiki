_This page consists all of the research done to decide on the right data foundation for this project_

# Batch analysis

# Real-time analysis
possible solutions for real-time data:
## SUMO (Simulation of Urban MObility)
[SUMO website](https://sumo.dlr.de/docs/index.html)
SUMO is a traffic simulation package. It is meant to be used to simulate networks of a city's size, but you can of course use it for smaller networks and larger, too, if your computer power is large enough.
**Usage Examples**
Since 2001, the SUMO package has been used in the context of several national and international research projects. The applications included:
- traffic lights evaluation
- route choice and re-routing
- evaluation of traffic surveillance methods
- simulation of vehicular communications
- traffic forecast

### "TAPAS Cologne" Scenario
[sourceforge repository](https://sourceforge.net/projects/sumo/)
or
[TAPAS Cologne Information in SUMO documentation](https://sumo.dlr.de/docs/Data/Scenarios/TAPASCologne.html)

The TAPAS Cologne scenario is assumed to be one of the largest - if not THE largest - freely available traffic simulation data set. Regarding the scenario size, both the road network and the traffic demand are given in a good quality. Nonetheless, many important information is missing or wrong and much further effort is needed to make the scenario realistic and complete.

**Summary:**
I was unable to find any sample data of a SUMO simulation. Sumo might be a bit of an overkill for our project since can do way more than we need. We would need some time just for the setup of the simulation even if we decide to use the Cologne scenario.
I was unable to find any sample Data so far.
## Low key solution
* Import data via cron job