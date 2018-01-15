## Project Report

### Table of Contents

Abstract  
Özet:  
1.	Introduction  
1.1	Company Background  
1.2	Problem Statement  
1.3	Background or Related Work  
1.4	Solution Statement  
2.	Literature Search  
2.1	What is Indoor Positioning System?  
2.1.1	Advantages of Indoor Navigation System  
2.1.2	Indoor Localization Problems  
2.2	Indoor Positioning System Architecture  
2.2.1	Map Creation  
2.2.2	Localization and Navigation  
2.3	Implementation  
2.3.1	Compressive Sensing (CS)  
2.3.2	Localization and Shortest Path  
2.4	Related Applications  
3.	Summary  
3.1	Summary of Conceptual Solution  
3.2	Technology Used  
4.	Software Requirements Specification  
4.1	Introduction  
4.1.1	Purpose  
4.1.2	Scope  
4.1.3	Definitions, Acronyms and Abbreviations  
4.2	Product Description  
4.2.1	Product Perspective  
4.2.2	User Characteristics  
4.2.3	Constraints  
4.3	Specific Requirements  
4.3.1	Application Requirements  
4.3.2	Client Application Requirements  
4.3.3	Functional Requirements   
4.3.4	Non-Functional Requirements  
•	Performance  
•	Security  
•	Usability  
4.4	Use Cases  
4.4.1	User Use Case  
5.	Software Design Description  
5.1	Introduction  
5.1.1	Purpose  
5.1.2	Scope  
5.1.3	Glossary  
5.1.4	Overview  
5.2	Deployment Diagram  
5.3	Data Structure Design  
5.3.1	Classrooms Table  
5.3.2	Access Points Table  
5.3.3	Floor B Edges Table  
5.3.4	Floor A Edges Table  
5.3.5	Floor 1 Edges Table  
5.3.6	Floor 2 Edges Table  
5.4	Architecture Design  
5.4.1	Class Diagram  
5.5	Use Case Realizations  
5.5.1	Main Page  
5.5.2	Find Location  
5.5.3	Places List  
5.5.4	Navigation  
5.6	Interface Design  
6.	Test Plan  
6.1	Introduction  
6.1.1	Version Control  
6.1.2	Overview  
6.1.3	Scope  
6.1.4	Terminology  
6.2	Features to be tested  
6.2.1	Available Wi-Fi Signals (AWS)  
6.2.2	Not Available Wi-Fi Signals (NAWS)  
6.3	ITEM PASS/FAIL CRITERIA  
6.3.1	Exit Criteria  
6.4	REFERENCES  
6.5	Test design specifications  
6.5.1	Available Wi-Fi Signals (AWS)  
6.5.2	Not Available Wi-Fi Signals (NAWS)  
6.6	Detailed Test Cases  
6.6.1	AWS.MAP.01  
6.6.2	AWS.MAP.02  
6.6.3	AWS.POS.01  
6.6.4	AWS.POS.02  
6.6.5	AWS.GO_BTN.01  
6.6.6	AWS.GO_BTN.02  
6.6.7	AWS.RFS_BTN.01  
6.6.8	NAWS.MAP.01  
6.6.9	NAWS.FL.01  
6.6.10	NAWS.GO_BTN.01  
6.6.11	NAWS.GO_BTN.02  
6.6.12	NAWS.RFS_BTN.01  
7.	Test Results  
7.1	Individual Test Results  
7.2	Summary of Test Results  
7.3	Android Profiler Test Results  
7.4	Exit Criteria  
7.5	Known Problems  
7.6	Conclusion  
8.	Conclusions  
Acknowledgement  
References  

 
### Abstract
Present navigation systems can generally be divided into two main categories, indoor and outdoor. In most outdoor navigation, used satellite techniques based navigation systems as GPS, GLONASS, etc. to locate an objective in wherever outdoor region. These techniques work well in open areas with a clear line of sight to the satellites, but may not perform well in an indoor area because, signals may be distributed and decreased by physical objects. In nowadays, finding location in close areas is pretty hard. We found location in close areas with using Wi-Fi signals and do a navigation system for close areas.
Key words:  
Wi-Fi signals, Triangulation, Indoor navigation, Shortest path, Floor map 

### Özet:
Mevcut navigasyon sistemleri genel olarak iç mekân ve dış mekân olarak iki ana kategoriye ayrılır. Çoğu dış mekân navigasyon sistemi fiziksel bir nesnenin konumunu belirlemek için GPS, GLONASS vb. gibi uydu navigasyon sistemlerini kullanmaktadır. Bu teknikler, uydulara net bir görüş hattı olan açık bir alanda iyi çalışır, ancak sinyallerin fiziksel nesneler tarafından dağıtılabileceği veya azaltılacağı için kapalı bir alanda iyi performans göstermeyebilir. Günümüzde kapalı alanda konum bulmak oldukça zordur. Biz kapalı alanlarda Wi-Fi sinyallerini kullanarak konum bulduk ve kapalı alanlar için bir navigasyon sistemi yaptık.
Anahtar Kelimeler:  
Wi-Fi sinyalleri, Üçgenleme, Kapalı alan navigasyonu, En kısa yol, Kat haritası 

 
### 1.	  Introduction
#### 1.1	Company Background
Çankaya University possesses 5 faculties with 20 departments; two institutes with 19 postgraduate master programs and 6 Ph.D. programs; 2 vocational schools with 3 programs; and one English preparatory school to support English language education.
#### 1.2	Problem Statement
In most outdoor navigation, used satellite techniques based navigation systems as GPS, GLONASS, etc. to locate an objective in wherever outdoor region. These techniques work well in open areas with a clear line of sight to the satellites, but may not perform well in an indoor area because, signals may be distributed and decreased by physical objects. In nowadays, finding location in close areas is pretty hard.  
#### 1.3	Background or Related Work
Present navigation systems can generally be divided into two main categories, indoor and outdoor. In most outdoor navigation, used satellite techniques based navigation systems as GPS, GLONASS, etc. to locate an objective in wherever outdoor region. These techniques work well in open areas with a clear line of sight to the satellites, but may not perform well in an indoor area because, signals may be distributed and decreased by physical objects. Related works about this problem are AnyPlace, BuildNGO – Indoor Navi, c3nav – 33c3 indoor, Clue – Indoor Navigation, and Campus Maps applications.
#### 1.4	Solution Statement
We scanned all Wi-Fi signals in an area and using Triangulation algorithm with three of these Wi-Fi signals, we found a location.
 
### 2	Literature Search
#### 2.1	What is Indoor Positioning System?
Indoor positioning has turned out to be very essential on account of the challenges satellite-based innovation, for example, the Global Positioning System (GPS) encounters working in such ranges, e.g. low received signal power and low perceivability of satellites. Non-satellite-based advancements, in this way, are vital for indoor localization. Using signs of chance is a consoling other option to GPS because of significantly higher power levels and more extensive scope in indoor conditions [2]. 
##### 2.1.1	Advantages of Indoor Navigation System
These days, indoor route issues have been handled by creating committed applications for particular structures, for example, airplane terminals or shopping centers, which can be downloaded by a few stages. These first step, which combined with latest developments and is an increasing industrial interest in this technology, will rapidly prompt to further changes for this situation. The developing test is to offer applications going great past the essential route, better helping clients in every one of their exercises. For instance, in a healing facility, such applications could control patients to their rooms and find and facilitate specialists amid an emergency. In an exhibition hall, applications could upgrade the guest encounter by sending mixed media content identified with the encompassing area or saw work of art to the client's device. Conference participants could get data that timetables their day and conduct them through the unpredictable tradition origin. Moreover, indoor route offers a few monetary preferences for the included partners—including limited commercials, in-store portable advertising, customized coupons, and more focused on substance conveyance. Here, they review the advancements behind such indoor route applications, talking about related difficulties and displaying their own vision-based framework for indoor confinement and route [3]. 
##### 2.1.2	Indoor Localization Problems
Indoor navigation requires computing accurate location and orientation data. A few methodologies have been researched, which utilize different sensor sorts for range scope, abuse radio signs, consider irritations of the world's attractive fields, or apply tweaked infrared lights or ultrasounds. However, a large portion of these systems involve introducing (and keeping up) complex and frequently costly physical and electronic foundations to ensure the unavoidable accessibility of the detected signs. They may likewise require occasionally refreshing huge datasets, or they may depend on unique reason gadgets for detecting the restriction motions as opposed to misusing off the-rack cell phones. Likewise, rather than open air restriction, indoor route requires high exactness. Inches versus yards are important to separate one hall from another and one story from the following. This requires picking the correct sort of detecting signs, since some could be intrinsically off base. For instance, radio waves and ultrasounds are influenced by reflections and connections with dividers and roofs, the world's attractive field is affected by metal and electronic gadgets in nature, and infrared lights require a spotless viewable pathway [3]. 

#### 2.2	Indoor Positioning System Architecture
##### 2.2.1	 Map Creation
Producing maps for whichever indoor area is a two-stage process. In the ﬁrst, a client, the guide maker, catches different 360◦ all-encompassing pictures of the indoor condition. The client has to guarantee that these pictures are caught from every convergence of the crosswalks of the given indoor condition. They call these junctions Points of Interest (PoIs).  For once, pictures are caught, the client can produce a guide by transferring the pictures to our online electronic manager, the Map-Maker. The Map-Maker permits them to make and keep up maps for any number of indoor areas. The client can then utilize the Map-Maker to deﬁne labels in each of these pictures. Each of these labels speak to a way that interface any two PoIs in the indoor area. The client then connections this tag to another display speaking to an indoor way between these two PoIs. The MapMaker likewise asks for the client to enter a separation esteem while including another connection. They give this separation as the quantity of steps taken to achieve the second PoI from the ﬁrst. Moreover, the client should likewise check an estimated area of attractive north in each of these all-encompassing pictures. This is done to decide the introduction of PoIs with respect to each other while creating the indoor guide [1]. 
##### 2.2.2	Localization and Navigation
Area frameworks considering radio frequencies utilize versatile detecting units to gauge properties of electromagnetic waves discharged by an arrangement of settled transmitters. These properties are reliant on the separation between the recipient and transmitter and on the attributes of the encompassing condition. Radio waves can be produced by a mobile phone arrange, Wi-Fi hotspots, Bluetooth, or even by RFID labels. Diverse situating calculations can be utilized. Unique mark based methodologies separate radio fingerprints—that is, an arrangement of estimations of the radio signs taken at various areas and put away in a radio guide. The detecting framework decides the present area of the cell phone from the specimens in the radio guide that are like the right now watched unique mark. Limitation can likewise be accomplished with flag triangulation, considering the relative separations between detecting gadgets and emitters figured from different properties of the radio waves. Both RFID and balanced infrared emitters, each transmitting a one of a kind ID, give coarse confinement data in view of vicinity. The cell phone is thought to be collocated with the detected emitter, or, if more than one emitter can be distinguished, then with the one discharging the most grounded flag. Attractive based situating abuses the nearby twists of the world's attractive field to fabricate an attractive field guide of the building, which is contrasted, and the qualities detected by a magnetometer to find the gadget. Ultrasound restriction depends on triangulation, through an estimation of the season of flight of the sound waves got from various sources. A more point by point study of these systems shows up somewhere else [4]. 

###### 2.2.2.1	 Algorithms  
2.2.2.1.1	Coarse localization
Not at all like the stationary indoor situating framework, which just uses the online RSS readings to decide the area of enthusiasm for the coarse limitation organize, the versatile framework likewise depends on past appraisals of positions to restrict the confinement issue into a littler district. The changed coarse confinement organize picks the pertinent RPs in light of two criteria: the online RSS readings, and the physical nearness to past assessments [2].  
2.2.2.1.2	 K-nearest Neighbor
The RSS reading is collated with the fingerprint database for confirming the location [2].               
2.2.2.1.3	Deterministic Approach
The k-closest neighbors technique has a place with this classification in which the area of client is assessed as the centroid of the k-nearest neighbors whose RSS readings have the briefest Euclidean separation to the online RSS readings [2].   
2.2.2.1.4	Dead-reckoning Algorithm
To assess the present area of the client, from a known beginning status, they utilize Dead-reckoning calculation. Dead-reckoning is the way toward ascertaining the present status, with the assistance of already figured positions and in this way propelling status based upon known or evaluated information. The execution of this procedure should be possible with the assistance of sensors accessible in their cell phones. In their execution, they utilize the accelerometer and magnetometer sensor information to evaluate the client's present area. Their approach of Dead-reckoning utilizing these sensors is clarified underneath [1].   
1) Deﬁning the Coordinate-Axes: The cell phone sensor system on the Android OS utilizes a standard 3-hub system of coordinate. For most sensors, the system of coordinate is deﬁned in respect to the gadget's screen, when the gadget is held in its default introduction. The X pivot is flat and focuses to one side, the Y hub is vertical and focuses up, and the Z hub focuses outside from the screen confront. In this framework, the directions behind the screen have negative Z values. The tomahawks are not swapped when the gadget's screen introduction changes, i.e., the sensors organize framework could never show signs of change as the gadget moves [1].   
2) Sensor Data: At any given time, the magnetometer can be utilized to recover the introduction of the cell phone concerning the attractive north. This sensor sometimes gives erroneous estimations because of the nearness of auxiliary components or electronic gear that have a signiﬁcant impact on attractive ﬁeld. Regular cell phones are not outfitted with different methods for introduction detecting. Henceforth, the mistaken magnetometer is the best method to decide the introduction of the cell phone. Since their Dead-reckoning calculation utilizes the magnetometer to decide the client's introduction, such issues will prompt to off base readings. To handle this issue, they take the moving normal of the previous ten qualities recovered from the magnetometer. This empowers them to limit blunders in their estimation. Quickening of the cell phone along the three tomahawks, as portrayed already, can be acquired from the accelerometer. They utilize the accelerometer information to build up a stage discovery algorithm and combine it with the orientation data to determine the present area of the client [1].   
3) Step Detection Algorithm: When a client holds the cell phone parallel to his body (in a scene introduction) while strolling, they watch that the estimation of increasing speed along the X hub fluctuates as indicated by an example. In this manner, by checking the quantity of such crests in the xacc,t esteem, they can decide the quantity of steps taken by the client. In any case, since the sensor organize framework is ﬁxed with respect to the introduction of the cell phone, any adjustment in introduction of the cell phone because of client taking care of effects the estimation of speeding up along the X-pivot. Indeed, even slight changes in the introduction of the cell phone result in xacc,t values, over their edge for step-identification. To handle this issue, they utilize the size of the speeding up vector as opposed to checking the qualities along a specific hub [1]. 

#### 2.3	Implementation
##### 2.3.1	 Compressive Sensing (CS)
An ordinary WLAN indoor following situation comprises of: 1) a cell phone, which is conveyed by a client and is utilized to gather RSS information from perceptible APs for limitation; 2) APs, whose real areas are obscure to the situating framework; and 3) a database server, stocks the fingerprints gathered by the cell phone. The gadget persistently gathers online RSS readings from each APs at certain time interims constrained by the gadget's system interface card and equipment capacities. Block diagram of RSS reading, and indoor tracking system is shown in Figure1 [2]. 

![f1](https://github.com/therootx/cuMap/blob/img/f1.png)

##### 2.3.2	Localization and Shortest Path	
The proposed approach was actualized and tried in their college grounds. They planned an application for introduction. An example for Dead-reckoning algorithm is shown in Figure 2.

![f2](https://github.com/therootx/cuMap/blob/img/f2.png)

the Android platform to transfer the all-encompassing pictures to their Map-Maker. Utilizing the Map-Maker they refreshed the labels on these pictures utilizing a straight forward drag-to-draw instrument. They then connected these labels to different pictures reproducing genuine indoor pathways. They additionally added other graphic points of interest to the guide, for example, names of PoIs. These points of interest are shown to the client when utilizing their route application. When utilizing the route application, the client can see the entire indoor guide of the zone or select a goal area. Their route calculation assesses the present position of the client on being furnished with an underlying area. The underlying area starting at now, should be given by the client. Be that as it may, their approach can be stretched out to consolidate NFC labels or QR Codes at doorways or by joining the last got GPS facilitate before the application changes to the indoor route module. On giving a beginning stage, the application sends a demand to their web server, which answers with a JSON reaction. The reaction contains points of interest of the considerable number of displays for the indoor area, alongside the connecting of the labels and the separate stride tallies. Once the client inputs the goal, the application computes the most limited way from the client's present area to the given goal. They utilize Dijkstra's calculation to ascertain the briefest way between any two hubs, considering the heaviness of the edges i.e., the progression tallies and it’s shown in Figure 3. This way is then shown on the guide in Blue. Figure demonstrates a screenshot from their cell phone application acquired after running the most limited way calculation from the client's area to the given goal, A-506. The present area is additionally shown to the client as a Red Dot as the client explores through nature [1]. 

![f3](https://github.com/therootx/cuMap/blob/img/f3.png)

#### 2.4	Related Applications 

•	BuildNGO – Indoor Navi: provides vector-typed indoor map, turn-by-turn indoor navigation and path finding algorithm. BuildNGO is shown in Figure 4.

![f4](https://github.com/therootx/cuMap/blob/img/f4.png)

•	c3nav – 33c3 indoor: Sends data about your current Wi-Fi network coverage to the c3nav website which can use this data to detect your current location. C3nav is shown in Figure 5.

![f5](https://github.com/therootx/cuMap/blob/img/f5.png)

•	Clue – Indoor Navigation: Uses barcode and symbol scanning to allow the person to navigate. The main advantage of the app is that it’s easily and cheaply implemented for any type of building. Navigation is done by a map with points of interest or by augmented reality directions. Clue is shown in Figure 6.

![f6](https://github.com/therootx/cuMap/blob/img/f6.png)

•	Campus Maps: Combining techniques from computer vision, machine learning and probabilistic sensor fusion. Develops new technology for indoor navigation to enable mobile devices to determine their current location where GPS is not available. Campus Maps is shown in Figure 7.

![f7](https://github.com/therootx/cuMap/blob/img/f7.png)

*Related applications taken by Google Play

### 3	Summary
#### 3.1	Summary of Conceptual Solution
Our application requires 3 Wi-Fi signals for detecting the current position of the user. When android device read 3 Wi-Fi signals, application calculate their distance and check where signals come from. After these steps, Triangulation algorithm runs and calculate the current position. When user select the destination place, Dijkstra’s Shortest Path algorithm runs and calculate the shortest path between current position of the user and the final destination. We created indoor maps for Çankaya University from floor plans. Our application runs on these indoor maps and display the results on the map.
#### 3.2	Technology Used
We used java, Android Studio for implementing. For database, we used Excel. For maps, we used Tile images.

### 4	Software Requirements Specification
#### 4.1	Introduction
In these days, there are thousands of complex buildings such as Çankaya University. We are in difficulty while finding places that our wanted to go. We cannot use applications that use GPS technology, which we always use to find the place to go, because GPS technology does not work well in closed areas. This project was prepared to find a solution to this problem. In order to solve this problem, we decided to use Wi-Fi signals to determine the point we were in indoor places. Our application use Wi-Fi signals for detection to current location of users. In the android application “Indoor Navigation System” features such as target location finding, showing to the shortest route, adding places to favorites, giving feedbacks and easier access to information about buildings and places.

##### 4.1.1	Purpose
The purpose of this document is to describe the implementation of the software of the Çankaya University indoor navigation system. This SRS document is intended to describe all the behaviors, requirements, design constraints and necessary factors of the software “Indoor Navigation System”.
This software covers the following features;
•	Running on android phones,
•	Searching places in buildings,
•	Showing the shortest route to the user,
•	Add places to favorites.

##### 4.1.2	Scope
This application can be used in all areas that contain Wi-Fi signals. Shopping malls, schools, universities, business centers, airports, hospitals etc. Common features of all these structures are closed area and the GPS technology do not work properly in these areas. If there is no Wi-Fi signal available, this application removes this problem by displays the predefined map and locations list for the area to be used.

##### 4.1.3	Definitions, Acronyms and Abbreviations
This part includes explanations and descriptions of some of the terms used in the Software Requirements Specification (see Table 1).

![t1](https://github.com/therootx/cuMap/blob/img/t1.png)

#### 4.2	Product Description
##### 4.2.1	Product Perspective
Our project allows us to use the navigation system to find the place we are looking for in the closed areas where the GPS signals do not give a definite result. There are different locating systems for closed areas in the industry, but we are locating them with using Wi- Fi signals. 
The algorithm we use determine the location of the user based on the detection distance of the Wi-Fi signals. The application asks to the user to enter the nearest position to the point where we cannot reach the Wi-Fi signals.
The next step after determining the location of the user is to determine the shortest route between first and last position, then shows the route to user for reaching last position with the navigation system. This system consists of two parts; one is smart mobile hardware and other one is mobile application which is running on the hardware. This application is running on the Android system.

##### 4.2.2	User Characteristics
Çankaya University has a complex campus for a new student, teacher or others. This application helps to users who do not know the place where they want to go from a place to a place in Çankaya University campus. The users of this application can be a student, a teacher or any user related with Çankaya University who have an Android phone and know how to use an Android phone. 

##### 4.2.3	Constraints
Wi-Fi Connection  
Wi-Fi of android mobile must be active. Otherwise, the application cannot find the localization.
Security   
Importance of our application’s security equals to Wi-Fi signals security.  So, Wi-Fi signals can create a security issue for our application. We do not know Wi-Fi signals security situation. 
Battery Consumption  
GPS technology consumes so much battery power, but our application uses Wi-Fi signals for detection of current location and do not use GPS. So, it is not consuming too much battery power.

#### 4.3	Specific Requirements
       Priority Definitions
•	Priority 1 – Requirements that must be. 
•	Priority 2 – Requirements that should be after priority 1 requirements.
•	Priority 3 – The application will be better when these requirements be.
##### 4.3.1	Application Requirements
###### 4.3.1.1	Android Phone

We need a smartphone with the features needed to use our software. This smartphone should work with the android operating system and Android Operating System satisfies these properties;
•	Min SDK version: 14
•	Target SDK version: 19
•	Compile SDK version: 26
•	Build Tools version: 25.0.3
 Client-Android phone relation is shown in the Figure 8.

![f8](https://github.com/therootx/cuMap/blob/img/f8.png)

###### 4.3.1.2	Database
In this application, we used Excel as a database for stored information about access points, classrooms, coordinates, floors, nodes, feedback and other information. Database connection is shown in the Figure 9.

![f9](https://github.com/therootx/cuMap/blob/img/f9.png)

##### 4.3.2	Client Application Requirements
Since our project works on Android platform, users must use Android mobile phone. Minimum Android version requirement is Android 4.0-4.0.2 – Ice Cream. Current position of the user detection is only works with Wi-Fi signals.  

##### 4.3.3	Functional Requirements

![t2](https://github.com/therootx/cuMap/blob/img/t2.png)

##### 4.3.4	Non-Functional Requirements
•	Performance
Our application is using Wi-Fi triangulation algorithms for detection current position of user. Detection of Wi-Fi signals and computations of algorithms depend on user’s phone performance.
•	Security
If Wi-Fi signals have security, also our application will have security.  So, Wi-Fi signals can create a security issue for our application.
•	Usability
User can access navigation system and locations with one click.

#### 4.4	Use Cases
Complete system use case is shown in the Figure 10.

![f10](https://github.com/therootx/cuMap/blob/img/f10.png)

##### 4.4.1	User Use Case

Find Location
Find location use case is shown in the Figure 11.

![f11](https://github.com/therootx/cuMap/blob/img/f11.png)

Brief Description: For using this application, first you should find your location.

Initial Step-By-Step Description  

1.	User opens the application.
2.	Position is shown.

Exception Path  

1.	Wi-Fi signals cannot found and location cannot be determined.
2.	The list of first positions becomes active.
 
Select  
Select use case is shown in Figure 12.

![f12](https://github.com/therootx/cuMap/blob/img/f12.png)

Brief Description: User can select place where he/she wants to go.  
Initial Step-By-Step Description  

1.	User selects the place from the list of last positions.
2.	The application finds the place and shows the shortest path.

Exception Path  
1.	User selects wrong place. 

Add to Favorites  
Add to Favorites use case is shown in Figure 13.

![f13](https://github.com/therootx/cuMap/blob/img/f13.png)

Brief Description: User adds the place to favorites list and finds the place easily in next searching.  
		
Initial Step-By-Step Description  

1.	After searching a place, user clicks ‘add to favorites’ button.
2.	System adds the place to favorites. 

Exception Path  

1.	User clicks the ‘add to favourites’ button without searching. 
2.	Error message shown.

Give Feedback  
Give Feedback use case is shown in Figure 14.

![f14](https://github.com/therootx/cuMap/blob/img/f14.png)

Brief Description: User writes feedback about the application.  

Initial Step-By-Step Description  

1.	User clicks ‘give feedback’ button and gives feedback about the application.
2.	User clicks ‘save’ button. 
3.	The system saves the feedbacks to the database.

Exception Path  

1.	User clicks ‘save’ button without writing feedback.
2.	Error message shown.

### 5	Software Design Description
#### 5.1	Introduction
##### 5.1.1	Purpose
This Software Design Description (SDD) document provides design details of Indoor Navigation System. The target audience is Universities. This document describes the detailed structure of the components of the system. It also demonstrates how the use cases detailed in the SRS apply to the system using this design.
##### 5.1.2	Scope
This software design focuses on the design and critical points of the system. This SDD document defines the use of every aspect, the architectural constraints of the system and the functional requirements as having an important influence.
##### 5.1.3	Glossary
This part includes explanations and descriptions of some of the terms used in the Software Design Description (see Table 3).

![t3](https://github.com/therootx/cuMap/blob/img/t3.png)

##### 5.1.4	Overview
Software Design Description of our project continues according to the given sequence below. The Deployment Diagram in section 2, describes how the system is physically shaped. Section 3 is the data structure design. In this section, you are given information about all the data related to the system and the system database. The architectural design of the system is described in section 4. In this section, the functions and features of the system are explained in detail. In section 5, use case implementation is shown. This section shows you how to use the application step by step. Last section is Interface Design. In this section, some interface display examples of the system is shown to us. 

#### 5.2	Deployment Diagram
Overall view of system structure is presented in Figure 15. The system consists of an Android phone and a database connection. All connections between the user and the database are made by the system.

![f15](https://github.com/therootx/cuMap/blob/img/f15.png)

#### 5.3	Data Structure Design   
Indoor Navigation Application for Çankaya University works with the database. Details of the tables and tables contained in the database are listed below. Figure 16 shows the database diagram.

![f16](https://github.com/therootx/cuMap/blob/img/f16.png)

##### 5.3.1	Classrooms Table
Classrooms table stores the information about classrooms. This table has 5 attributes.

![t4](https://github.com/therootx/cuMap/blob/img/t4.png)

##### 5.3.2	Access Points Table 
Access Point table stores the information about access point on the system. This table has 4 attributes.

![t5](https://github.com/therootx/cuMap/blob/img/t5.png)

##### 5.3.3	Floor B Edges Table 
Floor B Edges table stores the information about nodes on Floor B. This table has 4 attributes.

![t6](https://github.com/therootx/cuMap/blob/img/t6.png)

##### 5.3.4	Floor A Edges Table 
Floor A Edges table stores the information about nodes on Floor A. This table has 4 attributes.

![t7](https://github.com/therootx/cuMap/blob/img/t7.png)

##### 5.3.5	Floor 1 Edges Table 
Floor 1 Edges table stores the information about nodes on Floor 1. This table has 4 attributes.

![t8](https://github.com/therootx/cuMap/blob/img/t8.png)

##### 5.3.6	Floor 2 Edges Table 
Floor 2 Edges table stores the information about nodes on Floor 2. This table has 4 attributes.

![t9](https://github.com/therootx/cuMap/blob/img/t9.png)

#### 5.4	Architecture Design 
##### 5.4.1	Class Diagram
Figure 17 shows that class diagram of the system.

![f17](https://github.com/therootx/cuMap/blob/img/f17.png)

###### 5.4.1.1	MapObjectContainer class
Name: MapObjectContainer  
Descriptions: This class holds the objects that will be displayed on the map.  
Resources: None  
Operations:  
Name: addObject ( MapObjectModel object ) : void  
Name: removeObject(): void  
Name: getObject(int index):   
Arguments: None  
Return: None  
Pre-condition: The objects to be displayed on the map are derived from the MapObjectModel class.  
Post-condition: Showing objects on the map.  
Exceptions: None  
Flow of Events:  
1.	The objects to be displayed on the map are derived from the MapObjectModel class.
2.	The objects display on the map.


###### 5.4.1.2	MapObjectModel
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


###### 5.4.1.3	TriangulationFunction class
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

###### 5.4.1.4	AccessPoints Class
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

###### 5.4.1.5	Graph Class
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

###### 5.4.1.6	Vertex Class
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

###### 5.4.1.7	SplashActivity Class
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

###### 5.4.1.8	WifiReceiver Class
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

###### 5.4.1.9	BrowseMapActivity Class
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

#### 5.5	Use Case Realizations

![f18](https://github.com/therootx/cuMap/blob/img/f18.png)

On the Figure 18, the use case realization of Indoor Navigation System can be seen. The diagram shows realization between application and the user. The main components are listed below: 

##### 5.5.1	Main Page
When the user opens the application, the application automatically detects Wi-Fi signals, reads entries from excel tables and displays the user's current location on the map. User can select a place from place list on the main page for last position.
##### 5.5.2	Find Location
When the user opens the application, the application finds his/her location with Triangulation Factory. 
##### 5.5.3	Places List
User can select a place from places list. The application shows final position.
##### 5.5.4	Navigation 
The application finds the shortest path between the first and last location and shows it to the user on the main page. Then, the application's navigation feature runs between the first point and the last point.
#### 5.6	Interface Design
In this application, the splash screen is shown at first. Splash screen is shown in Figure 19.

![f19](https://github.com/therootx/cuMap/blob/img/f19.png)

When the application starts, default position of map, detect current position of the user, refresh button, go to direction button, list of places is shown to the user as seen in Figure 20.

![f20](https://github.com/therootx/cuMap/blob/img/f20.png)

Users can select a place where they want to go from the place list as seen in Figure 21.

![f21](https://github.com/therootx/cuMap/blob/img/f21.png)

After selecting a place from the places list, the destination and the shortest path to the destination are shown on the screen as seen in Figure 22.

![f22](https://github.com/therootx/cuMap/blob/img/f22.png)

### 6	Test Plan
#### 6.1	Introduction
##### 6.1.1	Version Control

![t10](https://github.com/therootx/cuMap/blob/img/t10.png)

##### 6.1.2	Overview
The use cases of Indoor Navigation System’s showing map, finding first location of the user, selecting last position and showing shortest path between first position and last position will be tested.
##### 6.1.3	Scope
This document includes the test plan of the use cases, test design specifications and the test cases correspond to test plan.
##### 6.1.4	Terminology

![t11](https://github.com/therootx/cuMap/blob/img/t11.png)

#### 6.2	Features to be tested
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
##### 6.2.1	Available Wi-Fi Signals (AWS)
If there are enough Wi-Fi signals, the application detects current location of the user using three of these signals. Then, the user selects a last location from list and press GO button. Applications shows the shortest path between first location and find location. When the user presses the refresh button, main page renews. Testing of these steps will occur in this document. 

##### 6.2.2	Not Available Wi-Fi Signals (NAWS)
If there are not enough Wi-Fi signals, the application cannot detect current location of the user using Wi-Fi signals. So, list of first location becomes active and the user select the closest place to him/her as a first location. Then, user selects a last location from the list and press GO button. Applications shows the shortest path between first location and find location. When the user presses the refresh button, main page renews. Testing of these steps will occur in this document.
#### 6.3	ITEM PASS/FAIL CRITERIA
##### 6.3.1	Exit Criteria
•	100% of the test cases are executed
•	92% of the test cases passed
•	All High and Medium Priority test cases passed

#### 6.4	REFERENCES
[1] 	Group24_SRS_V2.0, Jan 13, 2018
[2] 	Group24_SDD_V2.0, Jan 13, 2018

#### 6.5	Test design specifications
##### 6.5.1	Available Wi-Fi Signals (AWS) 
###### 6.5.1.1	Sub-features to be tested
6.5.1.1.1	Display Map (AWS.MAP)  
When the application starts, it displays floor map which is current floor of the user.  
6.5.1.1.2	Find Current Position (AWS.POS)  
When the application starts, it displays current position of the user on the map.   
6.5.1.1.3	Shortest Path (AWS.GO_BTN)   
When the user press GO button, the applications displays the shortest path between first position and last position.   
6.5.1.1.4	Refresh (AWS.RFS_BTN)  
When the user press REFRESH button, the map and current location renew.

###### 6.5.1.2	Test Cases
![t12](https://github.com/therootx/cuMap/blob/img/t12.png)

![t13](https://github.com/therootx/cuMap/blob/img/t13.png)

![t14](https://github.com/therootx/cuMap/blob/img/t14.png)

![t15](https://github.com/therootx/cuMap/blob/img/t15.png)

##### 6.5.2	Not Available Wi-Fi Signals (NAWS)
###### 6.5.2.1	Sub-features to be tested
6.5.2.1.1	Display Map (NAWS.MAP)
When the application starts, displays B Floor map.  
6.5.2.1.2	First Location (NAWS.FL)
User selects the closest position to current position from list of first positions.   
6.5.2.1.3	Shortest Path (NAWS.GO_BTN)
When the user press GO button, the applications displays the shortest path between first position and last position.  
6.5.2.1.4	Refresh (NAWS.RFS_BTN)
When the user press REFRESH button, the map and current location renew.

###### 6.5.2.2	Test Cases

![t16](https://github.com/therootx/cuMap/blob/img/t16.png)

![t17-18](https://github.com/therootx/cuMap/blob/img/t17-18.png)

![t19](https://github.com/therootx/cuMap/blob/img/t19.png)

#### 6.6	Detailed Test Cases
##### 6.6.1	AWS.MAP.01

![a1](https://github.com/therootx/cuMap/blob/img/aws1.png)

##### 6.6.2	AWS.MAP.02

![a2](https://github.com/therootx/cuMap/blob/img/aws2.png)

##### 6.6.3	AWS.POS.01

![a3](https://github.com/therootx/cuMap/blob/img/aws3.png)

##### 6.6.4	AWS.POS.02

![a4](https://github.com/therootx/cuMap/blob/img/aws4.png)

##### 6.6.5	AWS.GO_BTN.01

![a5](https://github.com/therootx/cuMap/blob/img/aws5.png)

##### 6.6.6	AWS.GO_BTN.02

![a6](https://github.com/therootx/cuMap/blob/img/aws6.png)

##### 6.6.7	AWS.RFS_BTN.01

![a7](https://github.com/therootx/cuMap/blob/img/aws7.png)

##### 6.6.8	NAWS.MAP.01

![a8](https://github.com/therootx/cuMap/blob/img/aws8.png)

##### 6.6.9	NAWS.FL.01

![a9](https://github.com/therootx/cuMap/blob/img/aws9.png)

##### 6.6.10	NAWS.GO_BTN.01

![a10](https://github.com/therootx/cuMap/blob/img/aws10.png)

##### 6.6.11	NAWS.GO_BTN.02

![a11](https://github.com/therootx/cuMap/blob/img/aws11.png)

##### 6.6.12	NAWS.RFS_BTN.01

![a12](https://github.com/therootx/cuMap/blob/img/aws12.png)

### 7	Test Results
#### 7.1	Individual Test Results

![t20](https://github.com/therootx/cuMap/blob/img/t20.png)

#### 7.2	Summary of Test Results

![t21](https://github.com/therootx/cuMap/blob/img/t21.png)

#### 7.3	Android Profiler Test Results
These are the memory, CPU and network monitoring results from Android profiler. Results recorded in 1 minute 15 seconds. Results are shown in the Figure 23.

![f23](https://github.com/therootx/cuMap/blob/img/f23.png)

#### 7.4	Exit Criteria

![t22](https://github.com/therootx/cuMap/blob/img/t22.png)

#### 7.5	Known Problems
Refresh Button does not run correctly.

#### 7.6	Conclusion
Application can be used only for L Block and M block now. All campus will be added to project. Navigation feature is not running now, but this feature will be added to application.

### 8	Conclusions
During this research, we have learned a lot of information about Indoor Positioning and Navigation Systems. There are too many options for localization of users. We will try lots of methods and we need to find the best way for our Indoor Navigation System Project. As a result, finding a place in closed areas such as University campuses, hospitals, airports and shopping malls is become easier with this application. Our mobile application provides convenience in finding classes within Çankaya University. Freshmen can easily adapt to school by using this application. This product can be easily adapted by maps suitable for the area where it is used. Therefore, the product can be considered as effective. Also, it can work without any dependencies in all the android versions, and it has been developed so that Wi-Fi not needed for as long as it is open.  

Acknowledgement
We would like to thank our advisor Yrd. Doç. Dr. Murat SARAN for supporting us all the time. He always kept us on track.  

References  
[1] Verma S., Omanwar R., Sreejith V, Meera GS, “A Smartphone Based Indoor Navigation System”, IEEE, 2016.  
[2] Au A., Feng C., Valaee S., Member S., Reyes S., Sorour S, Member, Markowitz S., Gold D., Gordon K., and Eizenman M., “Indoor Tracking and Navigation Using Received Signal Strength and CompressiveSensing on a Mobile Device”, IEEE, 2013.  
[3] Barberis C., Bottino A., Malnati G.and Montuschi P.,”Experiencing Indoor Navigation on Mobile Devices” , IEEE ,2014.  
[4] Yanying G., Lo A., and Niemegeers I., “A Survey of Indoor Positioning Systems for Wireless Personal Networks,” IEEE Communications Surveys & Tutorials, 2009.  
[5] Database definition. Retrieved from http://www.businessdictionary.com/definition/database.html  
[6] IEEE Recommended Practice for Software Requirements Specifications. Retrieved from https://standards.ieee.org/findstds/standard/830-1998.html  
[7] Understanding Android.  Retrieved from https://www.android.com/everyone/facts/  
[8] What is GPS? Retrieved from http://www.gps.gov/systems/gps/  
[9] Software Design Description. Retrieved from 
      http://robotics.ee.uwa.edu.au/courses/design/examples/example_design.pdf   
[10] Frequency. Retrieved from https://techterms.com/definition/frequency  
[11] Signal. Retrieved from  http://searchnetworking.techtarget.com/definition/signal  
[12] Level. Retrieved from https://www.metageek.com/training/resources/understanding-rssi.html  
[13] IEEE Recommended Practice for Software Requirements Specifications. Retrieved from https://standards.ieee.org/findstds/standard/830-1998.html  


