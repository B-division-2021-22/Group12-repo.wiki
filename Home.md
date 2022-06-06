# 1.Problem Defination
## Need statement:
Farmer wants a machine to sow seeds and sprinkle water automatically and autonomously. 
### 1.1 Question and Answer
Table 1: Questions and Answer
|S.NO| Questions| Answers| Objective/Function/Constraint|
|----|---------|--------|-----------------------------|
|1|Should the machine be automatic or manual?|machine should be automatic |Objective|
|2|What type of sowing should be done straight or sprinkled?|it should be done straight |Objective|
|3|What should be the weight of machine?|it should be of low weight and easy to carry |Constraint|
|4|Should it have seed storage facility?|yes| Objective|
|5|What should be the size of water tank ?|it should store maximum water| Constraint|
|6|What other features are expected?|it should sow with sprinkling water|Function|
|7|How many storage compartments should be there?|it should have one compartment|Constraint|
|8|How should the machine be controlled weather with a remote or mobile?|it should be operated by our personal mobile|Function|
|9|What should be the cost of machine?|around 3000 - 4000|Constraint|
|10|Which types of seed would you like to sow?|Wheat,Paddy etc|Objective|
# 1.2 Basic survey and requirements
Table 2: Observation from a literature survey
| Sl.No | Observation from surveys | Requirements |
| ---- | ---------------------- | ------------ |
|1|weight of Machine |It should be easy to carry and transportable|
|2|No of Operations |The machine should work fine for atleast 8 to 10 attempts |
|3|Cost|Machine should be built with minimum budget|
|4|Materials to be used|Material to build,must be non toxic and light weight|
# 1.3 Identifying client's objectives
step 1:Prapare a list of design objectives
 
Table 3: Objectives identfied
|sl.No|Objectives|
|-----|----------|
|1|Machine should be automatic|
|2|Sowing of seed should be done straight|
|3|It should sow all type of seed|
# Problem definition version 1.1:-
Design  an  automatic  seed  sowing  machine  ,  which  is  able to sow the seeds in a straight line and in one direction and it should also sow the seeds of all types and it should be light weighted . 

# 1.4 Identify Constraints
step 1:Prepare a list of design constraints

Table 4:Identified Constraints
|Sl.No|Constraints|
|----|-----------|
|1|Machine should be less weighted|
|2|It should store maximum water|
|3|It should have one storage compartment|
|4|Cost of the machine should be around 3000-4000|
# Problem definition version 1.2:-
Design  an  automatic  seed  sowing  machine  ,  which  is  able to sow the seeds in a straight line and in one direction and it should also sow the seeds of all types and it should be light weighted .It should store maximum water ,It should have one seed storage compartment, Cost of the machine should be around 3000-4000. 
# 1.5 Establish Functions
step 1:Prepare a list of design functions
Table 5:Identified functions
|Sl.No|Functions|
|----|---------|
|1|It should sow with sprinkling water|
|2|It should be operated by our personal mobile|
# Problem defination version 1.3:-
Design  a  automatic  seed  sowing  machine  ,  which  is  able to sow the seeds in a straight line and in one direction and it should also sow the seeds of all types and it should be light weighted .It should store maximum water ,It should have one seed storage compartment and Cost of the machine should be around 3000-4000.It should sow the seed with sprinkling water, The machine should be operated by using mobile.

# 2.Conceptual Design and Product Architecture 

## 2.1 Establishing Functions

Table 1:List of identified functions

|Sl.No|Functions|
|----|---------|
|1|Storing the seeds|
|2|Seperating the soil|
|3|Inserting the seed|
|4|Covering the soil|
|5|Storing water|
|6|Pumping water|
|7|Sprinkling water|

## 2.2Function Tree

<img src="https://raw.githubusercontent.com/B-division-2021-22/Group12-repo/1236a664a762b2d87c899cd17ba6df390da078f1/WhatsApp%20Image%202022-06-03%20at%2010.54.26%20PM.jpeg" width=600>

## 2.3Functional Clustering
     
<img src="https://user-images.githubusercontent.com/105427653/172186150-18147d7a-7560-4f89-aacd-075500ec3ea9.png" width=600>


## 2.4 Sub Syestems Identified
   
   1.Soil Seperator Unit

   2.Sowing Unit

  3.Sprinkling Unit

   4.Indication

# 2.4 Establishing Means- Morphological Chart
|sl.no|Functions|Mean1|Mean2|Mean3|Mean4|
|----|---------|-----|-----|-----|-----|
|1|Store the seed|Box <img src="https://user-images.githubusercontent.com/105427776/172039964-eade8ecf-a70c-48cb-81f6-e25b522d3b35.jpg" width=100>|Funnel <img src="https://user-images.githubusercontent.com/105427776/172043637-4406f23b-3235-4e01-ad63-a3a33d10c7de.jpg" width=100>|Cylindrical Container <img src="https://user-images.githubusercontent.com/105427776/172043747-5010d69e-ba31-41a3-95aa-938b1218a551.jpg" width=100>|
|2|Dispense the seed|Pipe <img src="https://user-images.githubusercontent.com/105427776/172044180-ea0e2a61-69b5-4e73-b285-11a1b6b6921a.jpg" width=100>|Motor <img src="https://user-images.githubusercontent.com/105427776/172044224-e11e5848-b034-41b3-ad0d-507f1c1642d3.jpg" width=100>|Dispensing wheel <img src ="https://user-images.githubusercontent.com/105427776/172044529-9b9ead31-ff21-4c27-a643-a57c562bd3e3.jpg" width=100>|
|3|Movement|DC motor <img src="https://user-images.githubusercontent.com/105427776/172044599-ded8faec-5355-4482-916d-1dbd86c5cc4f.jpg" width=100>|Belt drive<img src="https://user-images.githubusercontent.com/105427776/172044661-7f8c29a8-1a4d-4cc0-9769-0fc99ee47c29.jpg" width=100>|Wheels <img src="https://user-images.githubusercontent.com/105427776/172044731-62e0aba1-59be-47c0-ba8c-7cec9df972ba.jpg" width=100>
|4|Controlling|Mobile <img src="https://user-images.githubusercontent.com/105427776/172044896-fb3aa78a-3565-44b8-aefd-bdd26ad7164b.jpg" width=100>|Remote <img src="https://user-images.githubusercontent.com/105427776/172045168-3b9f187b-ad1f-4a45-9900-57a1cdbef2e5.jpg" width=100>|
|5|Pumping|Dc motor pump <img src="https://user-images.githubusercontent.com/105427776/172045298-05da7d69-9b32-4f48-bc0d-7b7ff441a984.jpg" width=100>|Submersible pump <img src="https://user-images.githubusercontent.com/105427776/172045340-9fb9ab0b-e254-4bb4-b221-8b2c990ab9ee.jpg" width=100>|









 



