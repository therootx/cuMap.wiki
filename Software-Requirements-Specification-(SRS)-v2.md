## Software Requirements Specification (SRS)

### Table of Contents

1.	Introduction  
1.1	Purpose  
1.2	Scope  
1.3	Definitions, Acronyms and Abbreviations  
2.	Product Description  
2.1	Product Perspective  
2.2	User Characteristics  
2.3	User Characteristics  
3.	Specific Requirements  
3.1 Application Requirements  
3.1.1	Android Phone  
3.1.2	Database  
3.2	Client Application Requirements  
3.3	Functional Requirements  
3.4	Non-Functional Requirements  
•	Performance  
•	Security  
•	Usability  
4.	Use Cases  
4.1	User Use Case  
5.	REFERENCES  


### 1.	Introduction
In these days, there are thousands of complex buildings such as Çankaya University. We are in difficulty while finding places that our wanted to go. We cannot use applications that use GPS technology, which we always use to find the place to go, because GPS technology does not work well in closed areas. This project was prepared to find a solution to this problem. In order to solve this problem, we decided to use Wi-Fi signals to determine the point we were in indoor places. Our application use Wi-Fi signals for detection to current location of users. In the android application “Indoor Navigation System” features such as target location finding, showing to the shortest route, adding places to favorites, giving feedbacks and easier access to information about buildings and places.

#### 1.1	Purpose
The purpose of this document is to describe the implementation of the software of the Çankaya University indoor navigation system. This SRS document is intended to describe all the behaviors, requirements, design constraints and necessary factors of the software “Indoor Navigation System”.
This software cover the following features;
•	Running on android phones,
•	Searching places in buildings,
•	Showing the shortest route to the user,
•	Add places to favorites.

#### 1.2	Scope
This application can be used in all areas that contain Wi-Fi signals. Shopping malls, schools, universities, business centers, airports, hospitals etc. Common features of all these structures are closed area and the GPS technology do not work properly in these areas. If there is no Wi-Fi signal available, this application removes this problem by displays the predefined map and locations list for the area to be used.


#### 1.3	Definitions, Acronyms and Abbreviations
This part includes explanations and descriptions of some of the terms used in the Software Requirements Specification (see Table 1).
![Table 1](https://github.com/therootx/cuMap/blob/img/Table1-SRSv2.png)

### 2.	Product Description
#### 2.1	Product Perspective
Our project allows us to use the navigation system to find the place we are looking for in the closed areas where the GPS signals do not give a definite result. There are different locating systems for closed areas in the industry, but we are locating them with using Wi-Fi signals.  

The algorithm we use determine the location of the user based on the detection distance of the Wi-Fi signals. The application asks to the user to enter the nearest position to the point where we cannot reach the Wi-Fi signals.  

The next step after determining the location of the user is to determine the shortest route between first and last position, then shows the route to user for reaching last position with the navigation system. This system consists of two parts; one is smart mobile hardware and other one is mobile application which is running on the hardware. This application is running on the Android system.  


#### 2.2	User Characteristics
Çankaya University has a complex campus for a new student, teacher or others. This application helps to users who do not know the place where they want to go from a place to a place in Çankaya University campus. The users of this application can be a student, a teacher or any user related with Çankaya University who have an Android phone and know how to use an Android phone. 

#### 2.3	User Characteristics
Wi-Fi Connection  
Wi-Fi of android mobile must be active. Otherwise, the application cannot find the localization.
Security
Importance of our application’s security equals to Wi-Fi signals security.  So, Wi-Fi signals can create a security issue for our application. We do not know Wi-Fi signals security situation. 
Battery Consumption  
GPS technology consumes so much battery power but our application uses Wi-Fi signals for detection of current location and do not use GPS. So, it is not consume too much battery power.


### 3.	Specific Requirements
Priority Definitions  
•	Priority 1 – Requirements that must be.   
•	Priority 2 – Requirements that should be after priority 1 requirements.  
•	Priority 3 – The application will be better when these requirements be.  

#### 3.1 Application Requirements
##### 3.1.1	Android Phone

We need a smartphone with the features needed to use our software. This smartphone should work with the android operating system and Android Operating System satisfies these properties;
•	Min SDK version: 14  
•	Target SDK version: 19  
•	Compile SDK version: 26  
•	Build Tools version: 25.0.3  
 Client-Android phone relation is shown in the Figure 1.  
![Fig1](https://github.com/therootx/cuMap/blob/img/Fig1-SRSv2.png)

##### 3.1.2	Database
In this application, we used Excel as a database for stored information about access points, classrooms, coordinates, floors, nodes, feedback and other information. Database connection is shown in the Figure 2.
![Fig2](https://github.com/therootx/cuMap/blob/img/Fig2-SRSv2.png)
 
#### 3.2	Client Application Requirements
Since our project works on Android platform, users must use Android mobile phone. Minimum Android version requirement is Android 4.0-4.0.2 – Ice Cream. Current position of the user detection is only works with Wi-Fi signals.  
### 3.3	Functional Requirements
![Table2](https://github.com/therootx/cuMap/blob/img/Table2-SRSv2.png)
#### 3.4	Non-Functional Requirements
•	Performance  
Our application is using Wi-Fi triangulation algorithms for detection current position of user. Detection of Wi-Fi signals and computations of algorithms depend on user’s phone performance.
•	Security  
If Wi-Fi signals have security, also our application will has security.  So, Wi-Fi signals can create a security issue for our application.
•	Usability  
User can access navigation system and locations with one click.

### 4.	Use Cases
Complete system use case is shown in the Figure 3.

![Fig3](https://github.com/therootx/cuMap/blob/img/Fig3-SRSv2.png)
 
#### 4.1	User Use Case

Find Location  
Find location use case is shown in the Figure 4.

![Fig4](https://github.com/therootx/cuMap/blob/img/Fig4-SRSv2.png)


Brief Description: For using this application, first you should find your location.

Initial Step-By-Step Description

1.	User opens the application.
2.	Position is shown.

Exception Path

1.	Wi-Fi signals cannot found and location cannot be determined.
2.	The list of first positions becomes active.

Select  
Select use case is shown in Figure 5.

![Fig5](https://github.com/therootx/cuMap/blob/img/Fig5--SRSv2.png)
 
Brief Description: User can select place where he/she wants to go. 

Initial Step-By-Step Description

1.	User selects the place from the list of last positions.
2.	The application finds the place and shows the shortest path.

Exception Path

1.	User selects wrong place. 

Add to Favorites  
Add to Favorites use case is shown in Figure 6.

![Fig6](https://github.com/therootx/cuMap/blob/img/Fig6-SRSv2.png)

Brief Description: User adds the place to favorites list and finds the place easily in next searching.
		
Initial Step-By-Step Description

1.	After searching a place, user clicks ‘add to favorites’ button.
2.	System adds the place to favorites. 

Exception Path

1.	User clicks the ‘add to favourites’ button without searching. 
2.	Error message shown.

Give Feedback  
Give Feedback use case is shown in Figure 7.

![Fig7](https://github.com/therootx/cuMap/blob/img/Fig7-SRSv2.png)

Brief Description: User writes feedback about the application.

Initial Step-By-Step Description

1.	User clicks ‘give feedback’ button and gives feedback about the application.
2.	User clicks ‘save’ button. 
3.	The system saves the feedbacks to the database.

Exception Path

1.	User clicks ‘save’ button without writing feedback.
2.	Error message shown.

### 5.	REFERENCES
[1] Database definition. Retrieved from http://www.businessdictionary.com/definition/database.html  
[2] IEEE Recommended Practice for Software Requirements Specifications. Retrieved from https://standards.ieee.org/findstds/standard/830-1998.html  
[3] Understanding Android.  Retrieved from https://www.android.com/everyone/facts/  
[4] What is GPS? Retrieved from http://www.gps.gov/systems/gps/  
[5] Frequency. Retrieved from https://techterms.com/definition/frequency  
[6] Signal. Retrieved from  http://searchnetworking.techtarget.com/definition/signal  
[7] Level. Retrieved from https://www.metageek.com/training/resources/understanding-rssi.html  



