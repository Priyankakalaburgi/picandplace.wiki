# PIC AND PLACE
## NEED STATEMENT
In a cargo warehouse facility daily thousands of various shape and sized boxes are moved.The warehouse manager is looking 
for automating the process of moving the boxes from conveyor to respective bins or vice versa based on certain parameters.
## 1.1 Identify Clint's Objectives
Step 1:Prepare a list of design objectives

SL.NO.|Objectives|
-------|---------|
1)|Portable|
2)|Less maintenance|
3)|Sense the boxes of shape square and triangle|
4)|Cost effective|
5)|Used in tough places|
## 1.2 Prioritize the identified design objectives
Priority among various objects is set through a technique called Pair-wise Comparison Chat(PCC)

Objectives|Portable|User friendly|Affordable|Score|
-----------------------|-----|-----|--------|------|
Portable|*|1|0|1|
User friendly|1|*|1|2|
Affordable|0|1|*|1|
 
Rank the objectives in order of decreasing value of importance and the list is
1)User friendly
2)Portable
3)Affordable
 
Based on the information gathered through interaction with client,initial survey and completing phase 1.1 the problem definition is formulated as follows

Problem definition version 1.1|
------------------------------|
Design a robot which pics and places objects(boxes) of shapes square and triangle in to their respective bins which is portable,has less maintenance and should be used in tough places.|

## 1.3 Identify constraints
1)Budget of the robot should be around Rs.5000.
2)The robot should weigh maximum 2kgs.
3)The weight of objects should maximum 200gms.

Problem definition version 1.2|
-------------------------------|
Design a robot which pics and places objects(boxes) of shapes square and triangle into their respective bins which is portable,has less maintenance and should be used in tough places.The cost of the robot should be around Rs.5000.The maximum weight of the robot should be 2kgs.The maximum weight of the objects should be 200gms.|
 
Problem definition version 1.3|
--------------------------------|
Design a robot which pics and places objects(boxes) of shapes square and triangle into their respective bins which is portable,has less maintenance and should be used in tough places.The cost of the robot should be around Rs.5000. The maximum weight of the robot should be 2kgs.The maximum weight of the objectives should be 200gms.The movement of the robot should be controlled by remote.The robot should have a mechanical arm to hold the objects.The robot should be easy to use.|
## Write the use case diagram to represent the above system
### 1Conveyor belt mechanism
### 2Controlling the robot
### Functional structure(write detailed system sub functions for each use case)
|Use case 1|Sub function List|
|----------|-----------------|
|Conveyor Belt Mechanism |Action done by the system|
||DC Runs & Conveyor Belt Moves|
||Planned object moves|
||Ultrasonic sensor works|
||Object is stopped at a distance|

|Use case 2|Sub functions List|
|-----------|------------------|
|Controlling the robot| Action done by the system|
||System reads the command|
||Senses the position of the object based on ultrasonic sensor|
||pics the object|
||Places the object to the bin|
### Complete the morphological chart by exploring the other alternative means of achiving the sub functions.

|Functions|Mean 1| Mean 2 | Mean 3| Mean 4|
|----------|-------|---------|------|--------|
|Movement of conveyor belt |DC motor |Stepper Motor|Servo motor|
|Object sensing |Ultrasonic sensor|IR sensor|RGB sensor|
|Picking and placing |Gripper| Vaccum |Hook |Movement of bots| 
# CONCEPTUAL DESIGN.
## CONCEPT 1
![img_20181128_230230690](https://user-images.githubusercontent.com/42570402/49506049-188c3680-f8a3-11e8-908f-38a052ac6d78.jpg)
## CONCEPT 2
![img_20181128_230249337](https://user-images.githubusercontent.com/42570402/49506240-9cdeb980-f8a3-11e8-8ccd-164c51c66c26.jpg)
## CONCEPT 3
![img_20181128_230320265](https://user-images.githubusercontent.com/42570402/49506430-124a8a00-f8a4-11e8-90a0-268ae6834376.jpg)
## CONCEPT 4(SELECTED)
![img_20181205_115449390](https://user-images.githubusercontent.com/42570402/49506661-9b61c100-f8a4-11e8-8c43-2929516a710c.jpg)

# PERTINENT INFORMATION
# EXISTING SOLUTIONS
### MPL160 II[Motoman robots]:
![](https://www.motoman.com/hs-fs/hubfs/Blog_Robots/Application_Robot_Page_Images/img_MPL160II_600px.jpg?t=1539092734439&width=450&name=img_MPL160II_600px.jpg)|

                      ### fig.1

Motoman's MPL160 II is a 4-axis robot , ideal for a variety of end-of-line or distribution center automation. Pick, place, pack and palletize with ease and versatility. T-axis features high allowable moment of inertia; asymmetric loads are handled effectively without compromising speed or performance. Internal routed airlines and cables form base to end-of-arm tool, maximize reliability.[1]

### ANUC M-900iA/200P[FANUC Robots]:
###  
 ![](https://www.robots.com/images/robots/Fanuc/M-Series/FANUC_M-900iA_200P_cutout.png)                      fig.2
FANUC pick and place robots are precise, efficient and sustainable automated solutions built for maximum repeatability. The FANUC M-900iA/200P is a long reach version of the 900iA series.  The FANUC M900iA/200P can handle up to a 200kg payload and is rack mounted overhead. Ideal for heavy material handling, the M900iA/200P is sure to deliver high performance and reliability.  Its mechanical design decreases downtime and minimizes spare part requirements.[2]

### ABB IRB 360[ABB Robots]:
![](http://www.globalrobots.com/products/F4345EFA88DE4A18BAABDD9E4687915A.jpg)                      
ABB pick and place robots are able to move things from one conveyor to another, as well as being moved from a production line to a packaging line. he ABB Flexpicker, the ABB IRB 360 IRC5, is a “smart’ Delta robot with a compact footprint, precision accuracy, outstanding motion control, and short cycle times. The IRB 360 operates in narrow to wide spaces with tight tolerances, all at very high speeds. [3]
 
### KUKA KR 5 Sixx R650[KUKA Robots]:
![](https://www.robots.com/images/robots/KUKA/Low-Payload/KUKA_KR_5_sixx_R650_cutout.png)

fig.4
KUKA pick and place robots provide customers with long-term savings by increasing output. Models in the KUKA pick and place robot line can be reprogrammable and tooling can be interchanged to provide your company with versatility in many applications. Short cycle times, combined with high accuracy, make the KUKA KR 5 Sixx an excellent choice for many assembly applications. A compact arm with a 5 kg payload, the KR 5 Sixx is available with two reach options: 650 mm and 850 mm.The performance KUKA PC-based controller makes the KR 5 Sixx KR C2 SR easy to program and operate.[4]

### Resources:
https://www.motoman.com/industrial-robots/mpl160-ii [1]

https://www.robots.com/robots/fanuc-m-900ia-200p [2]

https://www.robots.com/robots/abb-irb-360 [3]

https://www.robots.com/robots/kuka-kr-5-sixx-r650 [4]
Table 1 Information Collected by various sources.
sl.no.|components/parts used|working principle|Links|
|-----|----------------------------------------|-------------|-----|

Mechanisms
Linkage mechanism(www.youtube.com/watch?v=AEXYQhxnQEM):-
1.  A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the arm may be the sum total of the mechanism or may be part of a more complex robot.  The links of such a manipulator are connected by joints allowing either rotational motion (such as in an articulated robot) or translational (linear) displacement.  The links of the manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effectors and it is analogous to the human hand.
2. A degree of freedom is a joint on the arm, a place where it can bend or rotate or translate. We can typically identify the number of degrees of freedom by the number of actuators on the robot arm(in case of serial arms). so for simplicity it is treated as separate subsystem in basic robot arm design.
      3.  The robot workspace is a collection of points that the end effector (gripper) can reach. The                           workspace is dependent on the arm link lengths, the angle at which something must be picked                                  up at, etc. The workspace is highly dependent on the robot configuration. 
4. To estimate the torque required at each joint, the arm is rotated clockwise, L, the perpendicular distance decreases from L3 to L1 (L1=0). Therefore the greatest torque is at L3 (F does not change) and torque is zero at L1.  Motors are subjected to the highest torque when the arm is stretched out horizontally
5.The limit of the serial version thereof was reached in the late nineties, with a record speed of two cycles per second. This called for the development of parallel versions of the same. Some industrial robots of this kind, carrying three to four limbs, are out in the market. With the purpose of simplifying their morphology and reducing their footprint, two-limb robots have started emerging. 

### STUD MECHANISM

Stud (having threads at both ends) working concept has been used here for pick andplace robot. At one end of the stud, DC motor has been engaged and at another end,movement of longitudinal beam/opening and closing of gripper has been attached asshown in Figure 1. Two motors have been used, one for opening-closing of gripper togrip the part or component and second for up-down movement of longitudinal beam. As motor rotates, stud rotates. On other end than motor end, thread has been tied which is going to be loose or tight as motor rotation to be clockwise or anticlockwise, in result motionof longitudinal beam/opening-closing of gripper happens.
![](https://www.researchgate.net/profile/Vishal_Vasistha2/publication/259811710/figure/fig1/AS:392776685506560@1470656667055/Engagement-of-DC-Motor-and-Stud_Q320.jpg)
Reference:-PICK AND PLACE OPERATION ROBOT WITH STUD MECHANISM. from:https://www.researchgate.net/publication/259811710
### ROBOTIC ARM MECHANISM
A robotic arm is a mechanical arm ,usually programmable,the robotic arm manipulator contain
five principle types.The link of such manipulatorsare connected by joints allowing either rotational motion (such as in an artipulated robot)or translational(linear)displacment.
The link of the manipulator can be considered to form a kinematic chin.The terminus of the kinematic chain of the mnipulater is called the end effectorsand it is analogus to human hand
Reference:Indus robotic club.com
![](http://seshatdatabank.info/wp-content/uploads/2017/10/robots-e1507578974774.jpg)
1.The development of robotic systems has faced many challenges.The new challenge is the development of ever faster pick-and-place four-degree-of-freedom robots. The limit of the serial version thereof was reached in the late nineties, with a record speed of two cycles per second. This called for the development of parallel versions of the same. Some industrial robots of this kind, carrying three to four limbs, are out in the market. With the purpose of simplifying their morphology and reducing their footprint, two-limb robots have started emerging. The challenge here is the transmission of force and motion from the two actuators of each limb, mounted on a common base, to produce two independent motions, normally pan and tilt.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTdE3PtrgZ6ZFldEyLevGTDaskbyn0xMXKsjdAqkJc2NSXWYXwJ2Q)

2.Conventionally, wireless controlled robots uses circuits, which have a drawback of limited working range, limited frequency range and limited control. Use of mobile phones for robotic control can overcome these limitations. It provides the advantages of robust control, working range as large as the coverage area of the service provider, no interference with other controllers and up to twelve controls. Although, the appearance and capabilities of robot vary vastly, all robots share the feature of a mechanical, movables structure under some form of control. The control of robot involves three distant phases: perception, processing, action. Generally, the preceptors are sensors mounted on the robot, processing is done by the on board microcontroller and the task is performed using motors or with some other actuators.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTWL7fGKb_FzsZTnEgZvSHFh1wSZz3g3dG1dpn35LYE1A43jITB)

 




 









