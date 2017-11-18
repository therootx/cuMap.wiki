## Software Design Description (SDD)

### Contents
1.	Introduction  
1.1	Purpose  
1.2	Scope  
1.3	Glossary  
1.4	Overview  
2.	Deployment Diagram  
3.	Data Structure Design  
3.1	Building_plans Table  
3.2	Rooms Table  
3.3	Approve Table  
3.4	Add_drop Table  
3.5	Feedbacks Table  
3.6	Admin Table  
4.	Architecture Design  
4.1	Class Diagram  
4.1.1	Database controller class  
4.1.2	User Class  
4.1.3	Admin Class  
4.1.4	Main Screen class  
4.1.5	Triangulation Factory Class  
4.1.6	Navigation class  
4.1.7	Search class  
5.	Use Case Realizations  
5.1	Main Page  
5.2	Find Location  
5.3	Search Place  
5.4	Navigation  
6.	Interface Design  
7.	REFERENCES  

## 1.	Introduction
### 1.1	Purpose
This Software Design Description (SDD) document provides design details of Indoor Navigation System. The target audience is Universities. This document describes the detailed structure of the components of the system. It also demonstrates how the use cases detailed in the SRS apply to the system using this design.
### 1.2	Scope
This software design focuses on the design and critical points of the system. This SDD document defines the use of every aspect, the architectural constraints of the system and the functional requirements as having an important influence.
### 1.3	Glossary
This part includes explanations and descriptions of some of the terms used in the Software Design Description (see Table 1).
![Table1](https://github.com/therootx/cuMap/blob/img/Table1-SDD.png)
### 1.4	Overview
Software Design Description of our project will continue according to the given sequence below. The Deployment Diagram is section 2, which describes how the system is physically shaped. The architectural design of the system will be explained in section 3. In section 3, the functions and features of the system will be explained in detail. Section 4 is the data structure design. In this section, you will be given information about all the data related to the system and the system database. In section 5, use case implementation will be shown. This section will show you how to use the application step by step. Last section is Interface Design. In this section, some interface display examples of the system will be shown to us. Interface Design will be version 1 because there will be changes on the application while we programming it.

## 2.	Deployment Diagram
Overall view of system structure is presented in Figure 1. The system consists of an Android phone, a secure server and a database connected to this secure server. All connections between the user and the database will be made by the system.

![Fig1.](https://github.com/therootx/cuMap/blob/img/Figure1-SDD.png)

## 3.	Data Structure Design
Indoor Navigation Application for Çankaya University works with the database. Details of the tables and tables contained in the database are listed below. Figure 2 shows the database diagram.

![Fig2.](https://github.com/therootx/cuMap/blob/img/Figure2-SDD.png)

### 3.1	Building_plans Table
Building plans table stores the information about places. This table has 5 attributes.
![Table2](https://github.com/therootx/cuMap/blob/img/Table2-SDD.png)

### 3.2	Rooms Table
Rooms table stores the information about classrooms. This table has 4 attributes.
![Table3](https://github.com/therootx/cuMap/blob/img/Table3-SDD.png)

### 3.3	Approve Table	
Approve table stores the information about which feedback approved by which admin. This table has 4 attributes.
![Table4](https://github.com/therootx/cuMap/blob/img/Table4-SDD.png)

### 3.4	Add_drop Table
Add drop table stores the information about added or dropped buildings and rooms. This table has 5 attributes.
![Table5](https://github.com/therootx/cuMap/blob/img/Table5-SDD.png)

### 3.5	Feedbacks Table 
Feedbacks table stores the information about feedbacks on the system. This table has 6 attributes.
![Table6](https://github.com/therootx/cuMap/blob/img/Table6-SDD.png)

### 3.6	Admin Table
Admin table stores the information about admins. This table has 5 attributes.
![Table7](https://github.com/therootx/cuMap/blob/img/Table7-SDD.png)

## 4.	Architecture Design 
### 4.1	Class Diagram
![Fig3.](https://github.com/therootx/cuMap/blob/img/Figure3-SDD.png)

#### 4.1.1	Database controller class
Name: Database controller class
Descriptions: The all information are retrieved from the database by the help of this class.
Attributes:
     Connection: MsSqlConnection
     Command: MsSqlCommand
Resources: None
Arguments: None
Return: If there is any database error, system will send an error message
Pre-condition: Open the application
Post-condition: Close the application
Exceptions: If there is any database error, system will send an error message
Flow of Events:
1.	Open the application
2.	Connecting to database

#### 4.1.2	User Class
Name: User
Descriptions: After open the application, user will be directed to main screen. User has 2 operations. First one is ‘give feedback’. When the user clicks this button, the application will ask the user to enter the feedback text. Then application will add the feedback to the database. Second one is “add to favorite”. When the user clicks this button, the application will automatically add this location to the favorites to database.
Attributes:
   Id: int
Resources: None
Operations:
Name: GiveFeedback()
    Arguments: None
    Return: The system will return to send a thank you message for feedback.
    Pre-condition: Click the give feedback button
    Post-condition: Connecting to the database
    Exceptions: None
    Flow of Events: 
1.	Click the give feedback button
2.	Take the user’s feedback
3.	System will add to database

  Name: AddtoFavorite()
    Arguments: None
    Return: None
    Pre-condition: Click the add to favorite button 
    Post-condition: Connecting to the database
    Exceptions: None
    Flow of Events: 
1.	Click the add to favorite button 
2.	System will add the location to the database

#### 4.1.3	Admin Class
Name: Admin
Description: After the successful login operations, admin will be directed to admin’s main screen. Admin has 5 operations. First one is ‘add location’. When the admin clicks this button, the application will ask the admin to enter the new location information. Then application will add the new information to the database. Second one is ‘delete location’. When the admin clicks this button, the application will ask to admin to enter the location information which is want to delete. Then application will delete the information about this location from database. Third one is ‘update location’. When the admin clicks this button, the application will update the locations information.
Forth one is ‘approve feedback’. When the admin click this button, the application will show the feedback which is came from user. Fifth one is ‘edit feedback’. When the admin click this button, the application will show the feedback which is came from user and admin will edit them.

Attributes:
    Id: int
    Username: string
    Password: string
Resources: None
Operations:
    Name: AddLocation()
    Arguments: None
    Return: System will return to ask the new information to the admin
    Pre-condition: Click the add location button
    Post-condition: Connecting to the database
    Exceptions: If the information is missing, system sends error message.
    Flow of Events:
1.	Click the add location button
2.	Give the new location information
3.	System adds new location information to database

    Name: DeleteLocation()
    Arguments: None
    Return: System will return to ask to admin to enter the location information which is want to delete.
    Pre-condition: Click the delete location button
    Post-condition: Connecting to the database
    Exceptions: If the information is missing, system sends error message.
    Flow of Events:
1.	Click the delete location button
2.	Give the location information which want to delete
3.	System delete the location information from database
   
 
  Name: UpdateLocation()
        Arguments: None
        Return: None
        Pre-condition: Click the update location button
        Post-condition: Connecting to the database
        Exceptions: None
        Flow of Events:
1.	Click the update location button
2.	System will update location information

   Name: ApproveFeedback()
    Arguments: None
    Return: None
    Pre-condition: Click the approve feedback button
    Post-condition: Connecting to the database
    Exceptions: If the feedback information is missing, system sends error message.
    Flow of Events:
1.	Click the approve feedback button
2.	System Shows the feedback which is came from user     
3.	Admin Approves feedback

   Name: EditFeedback()
    Arguments: None
    Return: None
    Pre-condition: Click edit feedback button
    Post-condition: Connecting to the database
    Exceptions: If the feedback information is missing, system sends error message.
    Flow of Events:
1.	Click the edit feedback button
2.	System shows the feedback which is came from user
3.	Admin edits feedback
#### 4.1.4	Main Screen class 
Name: Main Screen 
Type: Android Screen
Description: This is the main page for users
Resources: None
Operations:
Name: printMap()
Arguments: None
Return: print the general map to main screen
Pre-condition: Open the application
Post-condition: Finding user location
Exceptions: IF there is any database error, system will send an error message
Flow of Events:
1.	Open the application
2.	Connecting to database
3.	Take general map from database
4.	Print general map on the main screen

#### 4.1.5	 Triangulation Factory Class
Name: Triangulation Factory
Descriptions: In this class, the user can find his / her own location and view the current location on the main screen.
    Attributes:
    Resources: None
    Operations:
        Name: FindLocation()
        Arguments: None
        Return: None
        Pre-condition: click find location button
        Post-condition: Show the user current location
        Exceptions: If system cannot find the user location, system send error message
        Flow of Events:
1.	Click find location button
2.	System will find to user current location

    Name: showCurrentLocation()
        Arguments: None
        Return: If system find the user location, system sends an information message.
        Pre-condition: Click find location button
        Post-condition: Search the location where you want to go 
        Exceptions: If system cannot show the user current location, system sends error message
        Flow of Events:
1.	System will find to user current location
2.	System will show the user current location on main screen

#### 4.1.6	Navigation class
Name: Navigation
Descriptions: In this class, system calculates the shortest path that user can go to final location and system displays this shortest path on the main page.
Attributes:
Resources: None
Operations: 
        Name: ShortestPath()
        Arguments: None
        Return: None
        Pre-condition: system search for final location
        Post-condition: Close the application
        Exceptions: None
     
   Flow of Events:
1.	System calculates the shortest path
    Name: ShowShortestPath()
        Arguments: None
        Return: system display the shortest path to the user
        Pre-condition: system calculates shortest path
        Post-condition: Close the application
        Exceptions: If system cannot show the shortest path, system sends an error message.
        Flow of Events: 
1.	System display the shortest path to the user

#### 4.1.7	Search class
Name: Search
Descriptions:
Attributes:
Placeid:int
Resources: None
Operations:
Name: searchPlace()
    Arguments: None
    Return: None
    Pre-condition: System shows the user current location
    Post-condition: System shows final location 
    Exceptions: None
    Flow of Events:  
1.	System shows the user current location
2.	User search for final location
3.	System find the final location 


Name: showFinalLocation()
    Arguments: None
    Return: System return to show final location
    Pre-condition: User search for final location 
    Post-condition: System calculates the shortest path
    Exceptions: None
    Flow of Events:
1.	System find the user’s final location
2.	System shows the final location

## 5.	Use Case Realizations
![Fig4.](https://github.com/therootx/cuMap/blob/img/Figure4-SDD.png)

On the Figure 4, the use case realization of Indoor Navigation System can be seen. The diagram shows realization between application and the user. The main components are listed below: 
### 5.1	Main Page
When the user open application, application is automatically connected to database connector. User can find his/her location or search a place from the main page. 
### 5.2	Find Location
When user wants to find his/her location, the application finds his/her location with Triangulation Factory. 
### 5.3	Search Place
If the user wants to find a place, he/she can search place. The application shows final position.
### 5.4	Navigation 
The user finds his/her location and he/she specifies first location and specifies final position with finding a place. The application is finds shortest path between first and final location and shows to the user on the main page. 

## 6.	Interface Design
In this application, the splash screen is shown at first. Splash screen shown in Figure 5.

![Fig5.](https://github.com/therootx/cuMap/blob/img/Figure5-SDD.png)

When the application starts, default position of map, search bar, detect current position of the user button, go to direction button, list of places is shown to the user as seen in Figure 6.

![Fig6.](https://github.com/therootx/cuMap/blob/img/Figure6-SDD.png)

Users can use search bar to search places in the map. After searching a place or selecting a place from the places list, the destination and the shortest path to the destination are shown on the screen as seen in Figure 7.

![Fig7.](https://github.com/therootx/cuMap/blob/img/Figure7-SDD.png)

Users can select a place where they want to go from the place list as seen in Figure 8.

![Fig8.](https://github.com/therootx/cuMap/blob/img/Figure8-SDD.png)

Users can leave a feedback in this application. Feedbacks can be about locations of places, buildings, complaint about the application or suggestions. Leave a feedback button is shown in the Figure 9.

![Fig9.](https://github.com/therootx/cuMap/blob/img/Figure9-SDD.png)

## 7.	REFERENCES
[1] Database definition. Retrieved from http://www.businessdictionary.com/definition/database.html  
[2] Software Design Description. Retrieved from http://robotics.ee.uwa.edu.au/courses/design/examples/example_design.pdf 




