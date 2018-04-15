![](https://files.slack.com/files-pri/T934JLLTD-FA00YH8RW/montreeal_cropped.png)

## **Extra Features**

### **Google Maps API**

The google map API has been implemented in Web and Android to allow the user to see the trees, and allow some features to interact with the map directly.


##### Android

<img src="https://files.slack.com/files-pri/T934JLLTD-FA70BLF7V/screenshot_20180415-110608.jpg" width="400">

* _Two Taps to Add a Tree_

     When the map is tapped twice, with a small delay between each tap, there is the window to plant a tree that pops up. When filled and confirmed, the tree is added to the exact location that was specified by the users' taps. Please note that to see the tree on the map, you may need to wait for the confirmation message to pop up, and you may need to press the refresh button numerous times as data could take long to load.

<img src="https://files.slack.com/files-pri/T934JLLTD-FA805RUH4/screenshot_20180415-110921.jpg" width="400">

* _Refresh_

     This feature refreshes the map and updates it with all the trees that were planted or cut down that were not there before.

     **Note:** The user must back out of map page, reload it, and refresh the map to view any changes in the Info Window.

<img src="https://files.slack.com/files-pri/T934JLLTD-FA84SLMK9/screenshot_20180415-110943.jpg" width="400">

* _Mark Tree for Cut Down_

     This feature allows a citizen or a scientist to change the status of a tree to be marked for cut down for later surveying by a scientist.

     **Note:** The user must back out of map page, reload it, and refresh the map to view any changes in the Info Window.

<img src="https://files.slack.com/files-pri/T934JLLTD-FA77BEPT7/screenshot_20180415-111042.jpg" width="400">

##### Web

* _Adding a Tree_
     
     This feature allows a user to add a tree to a specified coordinate.

* _Removing a Tree_

     This feature allows a scientist to remove a tree from the map, essentially cutting it down even though it is still stored in the database.

***

### Login

* _Registering_

In order to access the application any user needs to register in the system, the first time they want to use it. The registration requires some simple entries as the Name of the person, she/he email address, a personal password that will be kept in private and a selection between being a Resident or a Scientist. Once this has been completed, the user will then be able to navigate on the MontREEal application.

* _Logging In_

Every time, someone will want to enter the application, the person will have to login at the login page that will show up and ask the user some requirement specifications. The user will have to log into its account by entering its email address as well as its secret password. Depending on the how the user has previously registered, as a Resident or as a Scientist, the user will have different access according to it. The main page will then appear and the person will be able to use the application freely.

*** 

#### Jenkins on Slack

At the beginning of our project we mentioned the use of Slack. Slack is a useful tool for communication but it can even be more powerful then that. For our own usability, we connected Jenkins builds to our slack project, such that we receive notifications when a build is in progress, has been completed, or has failed. Thus, continuous updates and tracking on the project can be done. 

***