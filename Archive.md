_This page consists all the research done which seems to be no longer relevant or which we decided to not use any more._

# 1. Home

# 2. Goals

# 3. Data Foundation
## 3.1. Master thesis data
![2020-05-15_11h10_59](https://user-images.githubusercontent.com/49101645/82033836-97db8780-969d-11ea-9fc7-69a2acf0fff0.png)
* The orange marked columns in the truckdata data frame are only used to calculate the respective conditions. These are then removed
* The description of the table and its values is under 1.2.2.

### 3.1.1. Data frame "livedata" 
* contains all the time slices of the individual trucks in adjusted and prepared form (here we are talking about the datasets "livedata_cleaned" and "livedata_categorized")
* represents the basis for the data frame "truckdata", which aggregates various information at the level of the individual trucks 

**Attributes** 
|Attributes|Description|
| --- | --- |
| _id|    |
| boxId | identifies the truck (and in our case also the driver, 1:1 relationship) |
| Position | divided in three attributes: longitude, latitude, type (always with the value "point", not much relevant) |
| altitude | always with the value 0, not relevant |
| acceleration |    |
| brakePedal | boolean value (1 for using the break pedal and 0 for not using it) |
| consumption | km driven/amount of fuel used  |
| currentSpeed and lastSpeed | not converted |
| timeStamp, currentTimeStamp and lastTimeStamp |   |
| horizontalAccuracy | values from 1 to 7 |
| verticalAccuracy | single value of 20 |
| humidity | values from 31 to 93 (%) |
| visibility | single value of 0, not useful |
| id | second id, still no idea why |
| pressure | values from 969 to 1033 |
| temperature | values from 5.9 to 11.9 (Celsius degrees)  | 
| speed | speed in two form, was converted to km/h; we will use **speed_kmH** |

### 3.1.2. Data frame "truckdata"
* derived from the data frame "livedata"
* the aggregation of the data set creates, based on the boxId, a data view that looks at the individual trucks 
* the following data are decisive for the grouping of the control strategies: speed_km, consumption, acceleration, brakePedal 

**Attributes**
|Attributes|Description|
| --- | --- |
| boxId | identifies the truck (and in our case also the driver, 1:1 relationship) |
| brakePedal | no average values can be determined here; also no min or max values, since we have boolean values |
|  | this column is used for the extraction of further information |  
|  | for each boxId it is determined how many times the breakPedal was used |
|  | the results are saved in the **brakePedal_0** and **breakPedal_1** |
|  | the **brake_ration** is the frequency, how often it was the break pedal was used |
|  | The result is saved in the truckdata data frame. The two columns **fast_count_ratio** and **slow_count_ratio** are formed by setting the two columns fast_count and slow_count in relation to the column id_count (see image1) |
| acceleration | min, max values and arithmetic mean |
| consumption | min, max values and arithmetic mean | 
| speed_km | min, max values and arithmetic mean |
|  | using the speed column we can determine how many times the upper or the lower speed limit was exceeded |
|  | Increased fuel consumption values ​​are recorded when certain speed values ​​are exceeded or not reached |
|  | in the master thesis 20 km / h and 80 km / h were set as exemplary threshold values |
|  | the exceeding of one of the limits is checked using the boxId |
| Id | the number of lines written per truck is determined for the column Id; This can later be used to set values ​​in relation to the number of time slices written |

To sum up, the "truckdata" dataset is the most relevant for controlling decisions. It contains cleaned and converted values that could be helpful in the decision-making process. 