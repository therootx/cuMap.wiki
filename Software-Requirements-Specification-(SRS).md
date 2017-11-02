## Software Requirements Specification (SRS)

### Contents

1.	Introduction  
1.1	Purpose  
1.2	Scope  
1.3	Definitions, Acronyms and Abbreviations  	
2.	Product Description  
2.1	Product Perspective  
2.2	User Characteristics  
2.3	User Characteristics  
3.	Specific Requirements  
3.1	Server Application Requirements  
3.1.1	Server  
3.1.2	Database  
3.2	Client Application Requirements  
3.3	Functional Requirements  
3.4	Non-Functional Requirements  
•	Performance  
•	Security  
•	Usability  
4.	Use Cases  
4.1	User Use Case  
4.2	Admin Use Case  
5.	REFERENCES  

### 1.	Introduction
In these days, there are thousands of shopping malls and complex buildings. People are in difficulty while finding places that their wanted to go. They cannot use application that uses GPS technology because GPS technology cannot be accurate in indoor places. This Project will be prepared for finding a solution about this problem. Our application will use Wi-Fi signals for detection to current location of users.  
In the android application “Indoor Navigation System” features such as target location finding, adding places to favorites, giving feedbacks and easier access to information about buildings and places.

#### 1.1	Purpose
This SRS document is intended to describe all the behaviors, requirements, design constraints and necessary factors of the software “Indoor Navigation System”.  
This software will cover the following features;  
•	Accessible with android phones,
•	Has searching places in buildings,
•	Add places to favorites feature.

#### 1.2	Scope
This application can be used in all areas that contain Wi-Fi signal. Shopping malls, schools, universities, business centers, airports, hospitals etc. Common features of all these structures are closed area and the GPS technology do not work properly in these areas. If there is any Wi-Fi signal available this project will remove this problem by entering the predefined map and locations list for the area to be used.

#### 1.3	Definitions, Acronyms and Abbreviations
This part includes explanations and descriptions of some of the terms used in the Software Requirements Specification (see Table 1).

![Table1](https://github.com/therootx/cuMap/blob/img/Table1(SRS).png)

### 2.	Product Description
#### 2.1	Product Perspective
Our project allows us to use the navigation system to find the place we are looking for in the closed areas where the GPS signals do not give a definite result. There are different locating systems for closed areas in the industry, but we are locating them with using Wi-Fi signals.  

The algorithm we use will determine the location of the user based on the detection distance of the Wi-Fi signals. We will ask the user to enter the nearest position to the point where we cannot reach the Wi-Fi signals.  

The next step after determining the location of the user is to determine the shortest way to go and to reach it with the navigation system. This system will consist of two parts; one of them smart mobile hardware and other one is that mobile application which is running on the hardware. This application will run on the Android system.  

#### 2.2	User Characteristics
Çankaya University has a complex campus for a new student, teacher or others. This application helps to users who do not know the place where they want to go from a place to a place in Çankaya University campus. The users of this application can be a student, a teacher or any user related with Çankaya University who have an Android phone and know how to use an Android phone. 

#### 2.3	User Characteristics
Wi-Fi Connection  
The android phone must be connected to the Wi-Fi and must see least three Wi-Fi signals to find localization. Otherwise, the application cannot find the localization.
Security  
Importance of our application’s security equals to Wi-Fi signals security. If Wi-Fi signals have security, also our application will has security.  So, Wi-Fi signals can create a security issue for our application. We do not know Wi-Fi signals security situation. 
Battery Consumption   
GPS technology consumes so much battery power but our application will use Wi-Fi signals for detection of current location and do not use GPS. So, it will not consume too much battery power.

### 3.	Specific Requirements
Our project has two applications.  
       Priority Definitions  
•	Priority 1 – Requirements that must be. 
•	Priority 2 – Requirements that should be after priority 1 requirements.
•	Priority 3 – The application will be better when these requirements be.

#### 3.1	 Server Application Requirements
##### 3.1.1	Server
We need to be able to respond to all the needs of users and to save the data and to keep the data in regular order. We need a secure server because we will install services that can run database management system and user-server connections. We can use one of these services; Apache, IIS or Tomcat for this project. Client-Server connection is shown in the Figure 1.

![Fig1.](https://github.com/therootx/cuMap/blob/img/Figure1(SRS).png)

##### 3.1.2	Database
In this application, we need to database management system to store maps, feedbacks and other information and users can access that content via server. We can use one of these systems; MSSQL, MySQL or Oracle for this project. Database connection is shown in the Figure 2.

![Fig2.](https://github.com/therootx/cuMap/blob/img/Figure2(SRS).png)

#### 3.2	Client Application Requirements
Our project will run on Android platform so users must use Android mobile phone. Minimum Android version requirement is Android 4.0-4.0.2 – Ice Cream. Current location of user detection is only work with Wi-Fi signal. If users want to use our detection system, Wi-Fi connection must be established.

#### 3.3	Functional Requirements

![Table2](https://github.com/therootx/cuMap/blob/img/Table2(SRS).png)

#### 3.4	Non-Functional Requirements
•	Performance  
Our application will use Wi-Fi triangulation algorithms for detection current position of user. Detection of Wi-Fi signals and computations of algorithms depend on user’s phone performance.  

•	Security  
If Wi-Fi signals have security, also our application will has security.  So, Wi-Fi signals can create a security issue for our application.  
•	Usability  
User can access navigation system and locations with one click.  
### 4.	Use Cases  
Complete system use case is shown in the Figure 3.

![Fig3.](https://github.com/therootx/cuMap/blob/img/Figure3(SRS).png)

#### 4.1	User Use Case
Find Location  
Find location use case is shown in the Figure 4.

![Fig4.](https://github.com/therootx/cuMap/blob/img/Figure4(SRS).png)

Brief Description: For using this application, first you should find your location.

Initial Step-By-Step Description

1.	User clicks the ‘find location’ button.
2.	Location is shown.

Exception Path

1.	Wi-Fi signals cannot found and location cannot be determined.
2.	Error message is shown.

Search
Search use case is shown in Figure 5.

![Fig5.](https://github.com/therootx/cuMap/blob/img/Figure5(SRS).png)


Brief Description: User can search place where he/she wants to go. 

Initial Step-By-Step Description

1.	User write the place name that he/she wants to go in search box or selects the place from list.
2.	The system finds the place and shows how to get there.

Exception Path

1.	User searchs wrong place or wrong name of a place. 
2.	Error message shown. 

Add to Favorites
Add to Favorites use case is shown in Figure 6.

![Fig6.](https://github.com/therootx/cuMap/blob/img/Figure6(SRS).png)

Brief Description: User adds the place to favorites list and finds the place easily in next searching.
		
Initial Step-By-Step Description

1.	After searching a place, user clicks ‘add to favorites’ button.
2.	System adds the place to favorites. 

Exception Path

1.	User clicks the ‘add to favourites’ button without searching. 
2.	Error message shown.

Give Feedback
Give Feedback use case is shown in Figure 7.

![Fig7.](https://github.com/therootx/cuMap/blob/img/Figure7(SRS).png)

Brief Description: User writes feedback about the application.



Initial Step-By-Step Description

1.	User clicks ‘give feedback’ button and gives feedback about the application.
2.	User clicks ‘save’ button. 
3.	The system saves the feedbacks to the database.

Exception Path

1.	User clicks ‘save’ button without writing feedback.
2.	Error message shown.

#### 4.2	Admin Use Case
Approve and Edit Feedback  
Admin approval and edit use case is shown in Figure 8.

![Fig8.](https://github.com/therootx/cuMap/blob/img/Figure8(SRS).png)

Brief Description: Admin can take feedbacks from the database, approve and edit. 

Add Location
Add Location use case is shown in Figure 9.

![Fig9.](https://github.com/therootx/cuMap/blob/img/Figure9(SRS).png)

Brief Description: Admin can add location in the database when there is a new place in the campus.

Delete Location
Delete Location use case is shown in Figure 10.

![Fig10.](https://github.com/therootx/cuMap/blob/img/Figure10(SRS).png)

Brief Description: Admin can delete locations in the database.


Update Location
Update Location use case is shown in Figure 11.

![Fig11.](https://github.com/therootx/cuMap/blob/img/Figure11(SRS).png)

Brief Description: Admin can update locations in the database when a place has a new name or new location.

 
### 5.	REFERENCES
[1] Database definition. Retrieved from http://www.businessdictionary.com/definition/database.html  
[2] IEEE Recommended Practice for Software Requirements Specifications. Retrieved from https://standards.ieee.org/findstds/standard/830-1998.html  
[3] Understanding Android.  Retrieved from https://www.android.com/everyone/facts/  
[4] What is GPS? Retrieved from http://www.gps.gov/systems/gps/  










