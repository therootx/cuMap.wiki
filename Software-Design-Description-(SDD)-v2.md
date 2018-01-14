## Software Requirements Specification (SRS)

### Table of Contents

1.	Introduction  
1.1	Purpose  
1.2	Scope  
1.3	Glossary  
1.4	Overview  
2.	Deployment Diagram  
3.	Data Structure Design  
3.1	Classrooms Table  
3.2	Access Points Table  
3.1	Floor B Edges Table  
3.1	Floor A Edges Table  
3.1	Floor 1 Edges Table  
3.1	Floor 2 Edges Table  
4.	Architecture Design  
4.1	Class Diagram  
4.1.1	MapObjectContainer class  
4.1.2	MapObjectModel class  
4.1.3	TriangulationFunction class  
4.1.4	AccessPoints Class  
4.1.5	Graph Class  
4.1.6	Vertex Class  
4.1.7	SplashActivity Class  
4.1.8	WifiReceiver Class  
4.1.9	BrowseMapActivity Class  
5.	Use Case Realizations  
5.1	Main Page  
5.2	Find Location  
5.3	Places List  
5.4	Navigation  
6.	Interface Design  
7.	REFERENCES  

### 1.	Introduction
#### 1.1	Purpose
This Software Design Description (SDD) document provides design details of Indoor Navigation System. The target audience is Universities. This document describes the detailed structure of the components of the system. It also demonstrates how the use cases detailed in the SRS apply to the system using this design.
#### 1.2	Scope
This software design focuses on the design and critical points of the system. This SDD document defines the use of every aspect, the architectural constraints of the system and the functional requirements as having an important influence.
#### 1.3	Glossary
This part includes explanations and descriptions of some of the terms used in the Software Design Description (see Table 1).

![Tab1](https://github.com/therootx/cuMap/blob/img/table1-sddv2.png)

![Tab1-](https://github.com/therootx/cuMap/blob/img/table1---sddv2.png)

#### 1.4	Overview
Software Design Description of our project continues according to the given sequence below. The Deployment Diagram in section 2, describes how the system is physically shaped. Section 3 is the data structure design. In this section, you are given information about all the data related to the system and the system database. The architectural design of the system is described in section 4. In this section, the functions and features of the system are explained in detail. In section 5, use case implementation is shown. This section shows you how to use the application step by step. Last section is Interface Design. In this section, some interface display examples of the system is shown to us. 

### 2.	Deployment Diagram
Overall view of system structure is presented in Figure 1. The system consists of an Android phone and a database connection. All connections between the user and the database are made by the system.

![Fig1](https://github.com/therootx/cuMap/blob/img/Fig1-sddv2.png)

### 3.	Data Structure Design   
Indoor Navigation Application for Çankaya University works with the database. Details of the tables and tables contained in the database are listed below. Figure 2 shows the database diagram.

![Fig2](https://github.com/therootx/cuMap/blob/img/fig2-sddv2.png)

#### 3.1	Classrooms Table
Rooms table stores the information about classrooms. This table has 5 attributes.

![Tab2](https://github.com/therootx/cuMap/blob/img/table2-sddv2.png)

#### 3.2	Access Points Table 
Access Point table stores the information about access point on the system. This table has 4 attributes.

![Tab3](https://github.com/therootx/cuMap/blob/img/table3-sddv2.png)

#### 3.1	Floor B Edges Table 
Floor B Edges table stores the information about feedbacks on the system. This table has 4 attributes.

![Tab4](https://github.com/therootx/cuMap/blob/img/table4-sddv2.png)

#### 3.1	Floor A Edges Table 
Floor A Edges table stores the information about feedbacks on the system. This table has 4 attributes.

![Tab6](https://github.com/therootx/cuMap/blob/img/table5-sddv2.png)

#### 3.1	Floor 1 Edges Table 
Floor 1 Edges table stores the information about feedbacks on the system. This table has 4 attributes.

![Tab7](https://github.com/therootx/cuMap/blob/img/table6-sddv2.png)

#### 3.1	Floor 2 Edges Table 
Floor 2 Edges table stores the information about feedbacks on the system. This table has 4 attributes.

![Tab8](https://github.com/therootx/cuMap/blob/img/table7-sddv2.png)

### 4.	Architecture Design 
#### 4.1	Class Diagram

![Fig3](https://github.com/therootx/cuMap/blob/img/Fig3-sddv2.png)

##### 4.1.1	MapObjectContainer class
Name: MapObjectContainer
Descriptions: This class holds the objects that will be displayed on the map.
Resources: None
Operations:
Name : addObject ( MapObjectModel object ) : void
Name: removeObject(): void
Name : getObject(int index): 
Arguments: None
Return: None
Pre-condition: The objects to be displayed on the map are derived from the MapObjectModel class.
Post-condition: Showing objects on the map.
Exceptions: None
Flow of Events:
1.	The objects to be displayed on the map are derived from the MapObjectModel class.
2.	The objects display on the map.


##### 4.1.2	MapObjectModel
Name: MapObjectModel
Descriptions: This class holds the coordinates of the objects.
Attributes:
X: int
Y: int
Resources: None
Operations:
Name: getX ():
Name: getY ():
   Arguments: None
    Return: None
    Pre-condition: Find the coordinates of the objects
    Post-condition: Give the data to MapObjectContainer class
    Exceptions: None
    Flow of Events: 
1.	Get data with using getX, getY and methods


##### 4.1.3	TriangulationFunction class
Name: Triangulation Function
Descriptions: Calculates the triangulation using the first coordinates of the access points and the information from the calculate distance method.
Attributes:
Double position [][]
Double distance []
Resources: None
Operations:
  Name:RealMatrix jacobian(RealVector point) 
        
  Name:Pair<RealVector, RealMatrix> value(RealVector point) 


        Return: None
        Pre-condition: Open the application 
        Post-condition: Find the user current location
        Exceptions: If system cannot find the user location, system send error message   
   Flow of Events:
1.	Open the application
2.	System finds the user current location

##### 4.1.4	AccessPoints Class
Name: AccessPoints
Descriptions: This class reads the information about the access points from database.
Resources: None
Operations:
Name: readExcel ()
Name: readExcelForDropDown ()
Name: readExcelBedges ()
Name: readExcelAedges ()
Name: readExcelOneedges ()
Name: readExcelTwoedges ()
 Arguments: None
    Return: None
    Pre-condition: Get the information about the coordinates of access points from database.
    Post-condition: Sends the obtained information to the triangulation class.
    Exceptions: None
    Flow of Events:  
1.	Get the information about the coordinates of access points

##### 4.1.5	Graph Class
Name: Graph
Descriptions: This class uses the vertex node to display the shortest path.
Attributes:
Map<string, list vertex>
Resources: None
Operations:
Name: addvertex ()
Name: getShortestPath ()
    Arguments: None
    Return: None
    Pre-condition: Gets nodes from vertex class
    Post-condition: Display shortest path
    Exceptions: None
    Flow of Events:  
1.	Gets nodes from vertex class
2.	Use these nodes for display shortest path 

##### 4.1.6	Vertex Class
Name: Vertex
Descriptions: This class holds the nodes where the roads are
Attributes:
Id: string
Distance: int
Resources: None
Operations:
Name: hashCode()
Name: equals(Object obj)
Name: compareTo(Vertex o)

Arguments: None
    Return: None
    Pre-condition: Gets the Nodes
    Post-condition: Shows the nodes 
    Exceptions: None
    Flow of Events:  
1.	Gets the Nodes from database



##### 4.1.7	SplashActivity Class
Name: SplashActivity
Descriptions: First screen when application is opened

Attributes:
Resources: None
Operations:
Name:onCreate(Bundle savedInstanceState)
    Arguments: None
    Return: None
    Pre-condition: Open the aplication
    Post-condition: The main screen is displayed
    Exceptions: None
    Flow of Events:  
1.	Open the application
2.	System shows the splash screen

##### 4.1.8	WifiReceiver Class
Name: WifiReceiver
Descriptions: This class reads the wi-fi signals and calculates distances using with the necessary information.
Attributes:
wifiManager
receiverWifi
wifiList
Resources: None
Operations:
Name: onReceive (Context c, Intent intent)
Name: calculateDistance (double signalLevelInDb, double freqInMHz)
 Arguments: None
 Return: None
 Pre-condition: Find a Wi-Fi signal
Post-condition: Sends the distance information to the triangulation Function class.
    Exceptions: If cannot find any Wi-Fi signals, system will send an error message
    Flow of Events:  
1.	Finds the Wi-Fi signals
2.	Calculates the distance
3.	Sends the distance information to the triangulation function class
4.1.9	BrowseMapActivity Class
Name: BrowseMapActivity
Descriptions: This class manages the execution of all classes and methods in the application in order.
Attributes:
firstNodeKat: string
scanOK: Boolean
firstNode: string
lastNode: string
model: mapObjectContainer
map: mapWidget
Resources: None
Operations:
firstKat(String kat)
search()
scaning()
Locate(List<double[]> accessPointPos, List<Double> distance)
initMap(Bundle savedInstanceState)
initMapObjects(String type)
refresh()
 Arguments: None
 Return: Print the general map to main screen
 Pre-condition: Open the application
 Post-condition: Close the application
 Exceptions: If there is any database error, system will send an error message
 Flow of Events:  
1. Open the application
2. Connecting to database
3. Take general map from database
4. Print general map on the main screen

### 5.	Use Case Realizations

On the Figure 4, the use case realization of Indoor Navigation System can be seen. The diagram shows realization between application and the user. The main components are listed below: 

![Fig4](https://github.com/therootx/cuMap/blob/img/fig4-sddv2.png)

#### 5.1	Main Page
When the user opens the application, the application automatically detects Wi-Fi signals, reads entries from excel tables and displays the user's current location on the map. User can select a place from place list on the main page for last position.

#### 5.2	Find Location
When the user open the application, the application finds his/her location with Triangulation Factory. 

#### 5.3	Places List
User can select a place from places list. The application shows final position.

#### 5.4	Navigation 
The application finds the shortest path between the first and last location and shows it to the user on the main page. Then, the application's navigation feature runs between the first point and the last point.


### 6.	Interface Design
In this application, the splash screen is shown at first. Splash screen is shown in Figure 5.

![Fig5](https://github.com/therootx/cuMap/blob/img/fig5-sddv2.png)

When the application starts, default position of map, detect current position of the user, refresh button, go to direction button, list of places is shown to the user as seen in Figure 6.

![Fig6](https://github.com/therootx/cuMap/blob/img/fig6-sddv2.png)

Users can select a place where they want to go from the place list as seen in Figure 7.
 
![Fig7](https://github.com/therootx/cuMap/blob/img/fig7-sddv2.png)

After selecting a place from the places list, the destination and the shortest path to the destination are shown on the screen as seen in Figure 8.

![Fig8](https://github.com/therootx/cuMap/blob/img/fig8-sddv2.png)
 
### 7.	REFERENCES
[1] Database definition. Retrieved from http://www.businessdictionary.com/definition/database.html  
[2] Software Design Description. Retrieved from 
      http://robotics.ee.uwa.edu.au/courses/design/examples/example_design.pdf  
[3] Understanding Android.  Retrieved from https://www.android.com/everyone/facts/  
[4] What is GPS? Retrieved from http://www.gps.gov/systems/gps/  
[5] Frequency. Retrieved from https://techterms.com/definition/frequency  
[6] Signal. Retrieved from  http://searchnetworking.techtarget.com/definition/signal  
[7] Level. Retrieved from https://www.metageek.com/training/resources/understanding-rssi.html  

