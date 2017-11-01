## LITERATURE REVIEW OF INDOOR NAVIGATION FOR CANKAYA UNIVERSITY PROJECT 

### Contents
1. 	Abstract  
1.	What is Indoor Positioning System?  
1.1 	Advantages of Indoor Navigation System  
1.2	Indoor Localization Problems  
2.	Indoor Positioning System Architecture  
2.1	Map Creation  
2.2	Localization and Navigation  
2.2.1	Algorithms  
2.2.1.1	Coarse Localization  
2.2.1.2	K- nearest Neighbor  
2.2.1.3	Deterministic Approach  
2.2.1.4	Dead-reckoning Algorithm  
3.	Implementation  
3.1	Compressive Sensing (CS)  
3.2	Localization and Shortest Path  
4.	Related Applications  
5.	Conclusion  
       REFERENCES  

### Abstract
In this literature review, we present the related literature for our Indoor Navigation System Application project. We first introduce the definitions of Indoor Navigation System. Second, we describe its operating logic, properties, and history. Navigation systems can be divided into two categories: a) indoor, and b) outdoor. Outdoor navigation systems use GPS to locate the objects. GPS technique work clear in open areas but may not work clear in an indoor area. Therefore, for indoor navigation, new techniques other than satellite technology should be used. In this project, we present the related literature for indoor navigation systems.

### 1.	What is Indoor Positioning System ?
Indoor positioning has turned out to be very essential on account of the challenges satellite-based innovation, for example, the Global Positioning System (GPS) encounters working in such ranges, e.g. low received signal power and low perceivability of satellites. Non-satellite-based advancements, in this way, are vital for indoor localization. Using signs of chance is a consoling other option to GPS because of significantly higher power levels and more extensive scope in indoor conditions [2]. 
#### 1.1	Advantages of Indoor Navigation System
These days, indoor route issues have been handled by creating committed applications for particular structures, for example, airplane terminals or shopping centers, which can be downloaded by a few stages. These first step, which combined with latest developments and is an increasing industrial interest in this technology, will rapidly prompt to further changes for this situation. The developing test is to offer applications going great past the essential route. For instance, in a healing facility, such applications could control patients to their rooms and find and facilitate specialists amid an emergency. In an exhibition hall, applications could upgrade the guest encounter by sending mixed media content identified with the encompassing area or saw work of art to the client's device. Conference participants could get data that timetables their day and conduct them through the unpredictable tradition origin. Moreover, indoor route offers a few monetary preferences for the included partners—including limited commercials, in-store portable advertising, customized coupons, and more focused on substance conveyance. Here, they review the advancements behind such indoor route applications, talking about related difficulties and displaying their own vision-based framework for indoor confinement and route [3]. 

#### 1.2	Indoor Localization Problems
Indoor navigation requires calculating accurate location. A few methodologies have been researched, which utilize different sensor sorts for range scope, abuse radio signs, consider irritations of the world's attractive fields, or apply tweaked infrared lights or ultrasounds. However, a large portion of these systems involve introducing (and keeping up) complex and frequently costly physical and electronic foundations to ensure the unavoidable accessibility of the detected signs. They may likewise require occasionally refreshing huge datasets, or they may depend on unique reason gadgets for detecting the restriction motions as opposed to misusing off the-rack cell phones. Likewise, rather than open air restriction, indoor route requires high exactness. For instance, radio waves and ultrasounds are influenced by reflections and connections with dividers and roofs, the world's gravity field is affected by metal and electronic gadgets in nature [3]. 

### 2.	Indoor Positioning System Architecture
#### 2.1 Map Creation
Creating maps for indoor area is a two-stage process. First of all, a client, the guide maker, catches different 360◦ all- encompassing pictures of the indoor condition. The client has to guarantee that these pictures are caught from every convergence of the walking lines of the given indoor condition. They call these junctions Points of Interest (PoIs).  For one time, pictures are caught, the client can produce a guide by transferring the pictures to their  electronic manager, the Map maker. The Map maker permits them to make maps for indoor areas. The Map maker likewise asks for the client to enter a separation esteem while including another connection. They give this separation as the quantity of steps taken to achieve the second PoI from the ﬁrst. Moreover, the client should likewise check an estimated area of attractive north in each of these all-encompassing pictures. This is done to decide the introduction of PoIs with respect to each other while creating the indoor guide [1]. 

#### 2.2 Localization and Navigation
Range frameworks to light of radio frequencies use versant identifying units will gage properties from claiming electromagnetic waves released by a course of action about settled transmitters. These properties are reliant on the separation between the recipient and transmitter and on the attributes of the encompassing condition. Radio waves can be produced by a mobile phone arrange, Wi-Fi hotspots, Bluetooth, or even by RFID labels. Diverse situating calculations can be utilized. Unique mark based methodologies separate radio fingerprints—that is, an arrangement of estimations of the radio signs taken at various areas and put away in a radio guide. The detecting framework decides the present area of the cell phone from the specimens in the radio guide that are like the right now watched unique mark. Limitation can likewise be accomplished with flag triangulation, in light of the relative separations between detecting gadgets and emitters figured from different properties of the radio waves. Both RFID and balanced infrared emitters, each transmitting a one of a kind ID, give coarse confinement data in view of vicinity. The cell phone is thought to be collocated with the detected emitter, or, if more than one emitter can be distinguished, then with the one discharging the most grounded flag. Attractive based situating abuses the nearby twists of the world's attractive field to fabricate an attractive field guide of the building, which is contrasted and the qualities detected by a magnetometer to find the gadget. Ultrasound restriction depends on triangulation, through an estimation of the season of flight of the sound waves got from various sources. A more point by point study of these systems shows up somewhere else [4]. 

##### 2.2.1 Algorithms
###### 2.2.1.1 Coarse localization
Not at all like the stationary indoor situating framework, which just uses the online RSS readings to decide the area of enthusiasm for the coarse limitation organize, the versatile framework likewise depends on past appraisals of positions to restrict the confinement issue into a littler district. The changed coarse confinement organize picks the pertinent RPs in light of two criteria: the online RSS readings, and the physical nearness to past assessments [2].
###### 2.2.1.2 K-nearest Neighbor
The RSS reading is used for confirming the location with fingerprints of signals [2].             
###### 2.2.1.3 Deterministic Approach
The k-closest neighbors technique has a place with this classification in which the area of client is assessed as the centroid of the k-nearest neighbors whose RSS readings have the briefest Euclidean separation to the online RSS readings [2]. 
###### 2.2.1.4 Dead-reckoning Algorithm
To assess the present area of the client, from a known beginning status, they utilize Dead-reckoning calculation. Dead-reckoning is the way to calculate present status, with the assistance of already figured positions. The execution of this procedure should be possible with the assistance of sensors accessible in their cell phones. In their execution, they utilize the accelerometer and magnetometer sensor information to evaluate the client's present area.[1].   
1) Sensor Data: At any given time, the magnetometer can be utilized to recover the introduction of the cell phone concerning the attractive north. This sensor notwithstanding, sometimes gives erroneous estimations because of the nearness of auxiliary components or electronic gear that have a signiﬁcant impact on attractive ﬁeld. Regular cell phones are not outfitted with different methods for introduction detecting. Henceforth, the mistaken magnetometer is the best method to decide the location of the cell phone. They utilize the accelerometer information to build up a stage discovery algorithm and combine it with the orientation data to determine the present area of the client [1].   
2) Step Detection Algorithm: When a client holds the cell phone parallel to his body (in a scene introduction) while strolling, they watch that the estimation of increasing speed along the X hub fluctuates as indicated by an example. In this manner, by checking the quantity of such crests in the xacc,t esteem, they can decide the quantity of steps taken by the client. In any case, since the sensor organize framework is ﬁxed with respect to the introduction of the cell phone, any adjustment in introduction of the cell phone because of client taking care of effects the estimation of speeding up along the X-pivot. Indeed, even slight changes in the introduction of the cell phone result in exact values, over their edge for step-identification. To handle this issue, they utilize the size of the speeding up vector as opposed to checking the qualities along a specific hub [1]. 

### 3.	Implementation
#### 3.1 Compressive Sensing (CS)
An ordinary WLAN indoor following situation comprises of: 1) a cell phone, which is conveyed by a client and is utilized to gather RSS information from perceptible APs for limitation; 2) APs, whose real areas are obscure to the situating framework; and 3) a database server, stocks the fingerprints gathered by the cell phone. The gadget persistently gathers online RSS readings from each APs at certain time interims constrained by the gadget's system interface card and equipment capacities. Block diagram of RSS reading and indoor tracking system is shown in Figure1 [2].  

![Fig 1.](https://github.com/therootx/cuMap/blob/img/Figure%201(LR).png)

#### 3.1 Localization and Shortest Path	
The proposed approach was actualized and tried in their college grounds. They planned an application for introduction. An example for Dead-reckoning algorithm is shown in Figure 2.

![Fig 2.](https://github.com/therootx/cuMap/blob/img/Figure%202(LR).png)

The Android platform to transfer the all-encompassing pictures to their Map maker. Utilizing the Map maker they refreshed the labels on these pictures utilizing a straight forward drag-to-draw instrument. They then connected these labels to different pictures reproducing genuine indoor pathways. They additionally added other graphic points of interest to the guide, for example, names of PoIs. These points of interest are shown to the client when utilizing their route application. When utilizing the route application, the client can see the entire indoor guide of the zone or select a goal area. Their route calculation assesses the present position of the client on being furnished with an underlying area. The underlying area starting at now, should be given by the client. Be that as it may, their approach can be stretched out to consolidate NFC labels or QR Codes at doorways. The application sends a demand to their web server, which answers with a JSON reaction. The reaction contains points of interest of the considerable number of displays for the indoor area, alongside the connecting of the labels and the separate stride tallies. Once the client inputs the goal, the application computes the most limited way from the client's present area to the given goal. They utilize Dijkstra's calculation to ascertain the briefest way between any two hubs i.e., the progression tallies and it’s shown in Figure 3. This way is then shown on the guide in Blue. Figure demonstrates a screenshot from their cell phone application acquired subsequent to running the most limited way calculation from the client's area to the given goal, A-506. The present area is additionally shown to the client as a Red Dot as the client explores through nature [1]. 

![Fig 3.](https://github.com/therootx/cuMap/blob/img/Figure%203(LR).png)

### 4.	Related Applications 

•	BuildNGO – Indoor Navi -: provides vector-typed indoor map, turn-by-turn indoor navigation and path finding algorithm.

![Fig 4.](https://github.com/therootx/cuMap/blob/img/Figure%204(LR).png)


•	c3nav – 33c3 indoor-: Sends data about your current Wi-Fi network coverage to the c3nav website which can use this data to detect your current location.

![Fig 5.](https://github.com/therootx/cuMap/blob/img/Figure%205(LR).png)


•	Clue – Indoor Navigation-: Uses barcode and symbol scanning to allow the person to navigate. The main advantage of the app is that it’s easily and cheaply implemented for any type of building. Navigation is done by a map with points of interest or by augmented reality directions.

![Fig 6.](https://github.com/therootx/cuMap/blob/img/Figure%206(LR).png)


•	Campus Maps: Combining techniques from computer vision, machine learning and probabilistic sensor fusion. Develops new technology for indoor navigation to enable mobile devices to determine their current location where GPS is not available. 

![Fig 7.](https://github.com/therootx/cuMap/blob/img/Figure%207(LR).png)

_*Related applications taken by Google Play_

### 5.	Conclusion 

During this research, we have learned a lot of information about Indoor Positioning and Navigation Systems. There are too many options for localization of users. We will try lots of methods and we need to find the best way for our Indoor Navigation System Project.

### REFERENCES
[1] Verma S., Omanwar R., Sreejith V, Meera GS, “A Smartphone Based Indoor Navigation System”, IEEE, 2016.  
[2] Au A., Feng C., Valaee S., Member S., Reyes S., Sorour S, Member, Markowitz S., Gold D., Gordon K., and Eizenman M., “Indoor Tracking and Navigation Using Received Signal Strength and CompressiveSensing on a Mobile Device”, IEEE, 2013.  
[3] Barberis C., Bottino A., Malnati G.,and Montuschi P.,  ” Experiencing Indoor Navigation on Mobile Devices” , IEEE ,2014.  
[4] Yanying G., Lo A., and Niemegeers I., “A Survey of Indoor Positioning Systems for Wireless Personal Networks,” IEEE Communications Surveys & Tutorials, 2009.  






