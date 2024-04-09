### **25 Jan 2024 1300h**
**meeting minutes**
1. discussion made on the presentation for the pitch deck
> * 3 slides: user story, discussion of functionality, statistics to back up the use case
> * discussion of sensors to use: Oximeter, ECG, EEG
> * EEG discussed to have ethical issues    
> * User stories should stick to minimum viable product and extend the idea on the further development
> * discussion of real-time use case: needs real-time response for prevention of injuries
2. A good name suggestion made on "Vigilens" as a subgroup(?) of product focusing on location and map guidance
3. Pitch content already on slides, just need to design
4. Monday for pitch rehearsal, work on flow and points on slides
5. A general script will be written for what is to be said exactly, and the flow will then be changed

### **1 Feb 3024 1300h**
**meeting minutes**
1. Clarify how sensor data will need to be analyzed and reduced to two types
>* value based minimal context: evaluated based on only the current value e.g. blood oxygen if below healthy measurement threshold will always indicate issue regardless of the trend beforehand.
>* trend based high context: evaluated based on trends such as the general shape of the wave and other info that requires evaluation over an extended periods e.g. ecg must be evaluated based on the shape of the brain wave to come to a conclusion.#
2. Determine work divisions:
>* Sensor and medical data collection: To determine what types of sensor is most effective and how the signal should be interpreted
>* Physical hardware and wiring: Handling physical design connecting sensors, input and output devices to the raspberry pi.
>*Software Design: developing the code to interpret the signals from the sensors and sending signals to the output devices
3. Discuss how we evaluate data
>* sensor data will be measured and output placed in one of several regions to determine a symptom such as high low or normal blood oxygen
>* groups of symptoms will be cross referenced against a table to find a correlating diagnosis
>* final diagnosis will be used to determine the systems response
4. brought up wether regions for determining symptoms should be based on sensor and thus shared for all users or be based on a user profile to make them specific to the individual
5. Idea of rerecording the presentation to upload to social media discussed and decided to be a good idea but no time arranged.


### **8 Feb 2024 1300h**

### **15 Feb 2024 1300h**
**Meeting Minutes**
1. Updated milestone given the delay in sensor development 
2. Discussed and refined social media strategy

### **07 March 2024 1500h**

1. Sean and Yazan will work on including the heart rate and SpO2 measurement and processing functions to the sensor.cpp

2. Tongjun will look into modifying the PCB design he found to include another fan for the power chip heating effect ( as the power board will be stacked on the Rpi). The aim is to ensure long term usability and continuous measurement ability. He will also look into extracting lines for the MAX30102 sensor on the board.

3. The MVP milestone has been set for two weeks from now.

### **14 March 2024 1500h**

1. Yu Kit will refine the peak detection algorithm

2. Tongjun will get the PCB printed

3. Sean will refactor the code structure for more modularity

4. Yazan will look into unit tests for upcoming features

3. The MVP milestone has been set for two weeks from now.

### **20 March 2024 1100h**

1. Yu kit will setup unit testing

2. Tongjun will work on the charging system

3. Sean will introduce the diagnosis feature

4. Yazan will setup a github page 

### **27 March 2024 1100h**

Recording of content for the webpage.
Testing the sensor measurements.
Discussion of hash table introduction

### **3 April 2024 1100h**

Carry out latency tests.
Update wiki with all new additional features.
Refine system functionality.


