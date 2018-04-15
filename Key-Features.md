![](https://files.slack.com/files-pri/T934JLLTD-FA00YH8RW/montreeal_cropped.png)

## **Key Features**

### **Listing Trees**

* #### _List All Trees_

     This feature allows the user to get a list of all of the planted trees in the data base. The list includes the trees' ids, their species, height, diameter, municipality, location and health status. This excludes all trees that have already been cut down.

* #### _List Trees In Area_
     
     This feature allows the user to get a list of all planted trees in the data base that are within an area that is specified by the user. In order to specify an area, the user must input a coordinate (longitude and latitude), as well as a radial distance, in kilometers. The user will receive a list of all the trees within the circular area that is centered at the coordinate specified by the user. Once again, this list includes various tree attributes and excludes trees that have already been cut down. 

* #### _List Trees In Municipality_

     Similar to the previous features, listing trees in a municipality allows the users to get a list of all the planted trees that are within the same municipality. The list also specifies the various attributes of the trees, such as their species, ids, date planted, height, diameter, and location. The desired municipality can be selected by the user. Likewise, trees' attributes will also appear in this list, while trees that have been cut down will not. 

* #### _List Trees of a Certain Species_

     Just as listing all trees in a municipality, list trees of a certain species displays a list of all of the planted trees of the same species, as well as their ids, municipality, height, diameter, and location. The species in question is specified by the user.

* #### _List Trees Belonging to a Specific Resident_

     Lastly, this feature will list all of the trees belonging to a specified resident. By specifying the tree owner that they are looking for, the user will receive a list of all trees belonging to the residents of the same name. The tree attributes also appear, however, trees that have already been cut down do not. 

***

### **Adding Trees**

* #### _Planting a Tree_

     Planting a tree is a vital feature in the MonTREEal app. Since scientists are often on the move, however, we decided to implement planting a tree on only the Android application. A user can specify that a tree has been planted at a given location. In order to do this, the tree species, municipality, and the tree owner's name must be specified. The longitude and latitude are calculated automatically based on where the user has tapped on the map.

***

### **Marking Trees & Changing Their Status**

* #### _Mark Tree as Healthy_

	This method allows the status of a tree to be changed to healthy from what it was originally. A tree can be marked as Healthy only if it is currently marked for cut down or marked as diseased. 

* #### _Mark Tree as Diseased_

	A resident or scientist can request to mark a tree as diseased on the Android app. The scientist, however, has the power to accept or veto this decision and officially change a tree's status. A tree may only be marked as diseased if it was previously healthy, or marked for cut down.

* #### _Mark Tree for Cut Down_

	A user can mark a healthy or diseased tree that they believe must be cut down. Similar to marking trees as diseased, marking a tree for cut down can only be completed by scientists on a tree that was previously marked either as healthy or as diseased.

* #### _Mark Tree as Cut Down_ 

	A tree can only be marked down after a scientist has inspected a tree that is marked for cut down, and that this scientist deems that cutting down the tree is the correct decision. Thus, a tree that is simply healthy or marked as diseased cannot be cut down before being marked for cut down. As a scientist cannot physically cut down a tree themselves, they will send a note to the municipality in charge to send the right people to do the job. 

***

### **Forecasting**

Please refer to the [References](https://github.mcgill.ca/ECSE321-2018-Winter/Project-14/wiki/References) page for the studies and sources that have been used to calculate the sustainability attributes described below.

* #### _Calculate Biodiversity Index_

     This feature takes a coordinate point (longitude and latitude) and a radius. This then creates a circular area around the coordinate point, and find all trees within this area. Afterwards, the number of different tree species is found and divided by the total number of trees within this area. The result of this calculation is the Biodiversity Index, and is outputted as a percentage.

* #### _Calculate Carbon Sequestration_ 

     A coordinate point is chosen with the longitude and latitude, along with a radius. This then creates a circular area around the coordinate point and finds all trees in the specified area. Next, the CO2 absorbed by the trees in the area is calculated. This quantity is taken from diameter, height and density measurements that are specific to each tree species. All of this data is held in an xml file (Density.xml). The averages in this file come from scientific studies based on similar types of trees over the last few years. 

* #### _Monthly Quantity of Water Needed by Trees to Grow_

     This feature takes a coordinate point (longitude and latitude) and a radius as inputs. Similar to the previous sustainability attributes, this returns a list of all the trees in the area around the specified coordinate point. The method then calculates the amount of water the trees in the area require monthly to grow healthily. The diameter of the trees is required to calculate the monthly quantity.

* #### _Adding Trees to Forecast_

     A new menu is created where the list of current trees is duplicated. Using this new list, the user can add one or many trees. These new additions do not affect the official list of trees. Once the user has added the trees that they would like, the sustainability attributes can be recalculated to include the new additions. 

* #### _Removing Trees from Forecast_

     Just as in adding trees to a forecast, the existing trees are in a list where trees can be removed. Once the desired amount of trees have been added or removed, the sustainability attributes can be calculated to include these changes. Once again, removing trees from a forecast would not affect the actual tree list in the application.

It is important to note that trees can be added and removed within the same forecast, and the sustainability attributes will be calculated accordingly. The two features were separated merely for clarity of the documentation.

***

### **Surveys**

* #### _Adding a Survey_

***

