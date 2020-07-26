_This page is about the next steps and therefore the potential improvements that could be made to the application_

**Table of Contents**

- [1. General](#1-general)
- [2. Home](#2-home)
- [3. Downtimes](#3-downtimes)
- [4. Vehicles Overview](#4-vehicles-overview)

# 1. General

# 2. Home


![](https://user-images.githubusercontent.com/40471100/88462581-b71c3f80-ceac-11ea-9702-b77dbc57548b.png)

# 3. Downtimes


![](https://user-images.githubusercontent.com/40471100/88462580-b683a900-ceac-11ea-8328-2b001a672d00.png)

![](https://user-images.githubusercontent.com/40471100/88462576-b4214f00-ceac-11ea-9e20-5787632ff9ac.png)



# 4. Vehicles Overview
## 4.1. Realtime Map:

![](https://user-images.githubusercontent.com/40471100/88462574-b2f02200-ceac-11ea-838b-ea86111deaae.png)

* Enable the user to filter the map:
Due to the library Dash we were not able to do this. It is not possible to use the position points as input for a callback. Therefore it is not possible to filter from a map. Also in the other direction this is only partly possible, so the position points on the map are the callback output. 

Here are two more features we thought about to increase the value of the map:
* Include status and traffic warning
An additional data basis in form of a csv file or an API would be required for the integration of traffic warnings. 
* Display routes of filtered vehicles
The implementation was not possible for us due to our data basis. However, since we only had one position per day, it would have been an important function for the business case to simplify the management of the automotive fleet 




## 4.2. Vehicle Overview 

![](https://user-images.githubusercontent.com/40471100/88462573-b2578b80-ceac-11ea-875c-9483bf1c8382.png)

* Connect bar chart with filter underneath
To make the dashboard even more interactive, interactive filtering from graph to table would be very helpful. Similar to the realtime map, however, you have the problem that you cannot address the corresponding columns of the dataframe via the legend. The legend dots cannot be used as a callback input, so filtering from graph to table is not possible. 
