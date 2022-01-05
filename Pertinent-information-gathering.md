# **Sorting Bots**
## _What is Sorting_ ?
Before We Actually Describe About So Called "Bot"We A Basic Question Comes to Mind That What Is Sorting ?
So,Generally Sorting is the process of arranging data into meaningful order so that you can analyze it more effectively. ... sort text data into alphabetical order. sort numeric data into numerical order. group sort data to many levels, for example, you can sort on City within Month within Year.
## _What is a Sorting Bot_ ?
It is a modern concept which gives a digital life to the sophisticated sorting process and makes the complicated procedures easier upto an extent or almost easy-peasy.

## Some Of The Sorting Bots
# _1.The DIY coin sorting Bot_
 This cardboard based coin sorting machine will calculate and display total value of coins. It will also sort the coins by value. It seems to be an 
 inexpensive fit for every bank and cashier of the company and can be built on their own. Ikhsan Ismail, a DIY maker has come up with yet another 
 interesting DIY project.
![](https://b3van8qm1o7ou9d3b48qdhsg-wpengine.netdna-ssl.com/wp-content/uploads/2019/07/unnamed-1_0.jpg)

### Components Used To Build it
|Sl.no|Contents|
|-----|--------|
|1.|Arduino Nano R3|
|2. |3 TCRT5000 IR Sensors| 
|3.| 12C LCD Module| 
|4.| 9V Battery| 
|5.| One Switch|
|6.| Adafruit Standard LCD – 16 x 2 White on Blue|
|7.| 3 x 10 Ohm Resistor| 
|8.| One Full Size Cardboard| 
|9.| Jumper Wires| 
|10.| Resistor 10k Ohm| 
|11.| 10 Ohm Resistor|

## So how does this work
 Well, you would be inserting the coins via slider and the hole. As the IR sensor detects the coin, it sends an IT signal to the infrared sensor. It receives the signals and passes it on to the Arduino. Here, IR light plays the main role. The wavelength of this light is longer than the visible light, so when the IR sensors detect any infrared ray they transform it into electric current. The current gets detected by a amperage or voltage detector. The main feature of LEDs is that these entities generate a specific light wavelength whenever electric current is applied. However, LEDs also generate current as these get subjected to similar wavelength of light. Practical application of this concept can be seen here in this project. 

Here, they make use of IR LEDs as motion detectors. He wired the first IR LED for light emission while the second one was used for transmitting signals as these receive IR input. As some object comes in the range of IR emitter, an IR signal is reflected back. The signal can also be used for other functions like opening up sliding doors, turning on light, or best setting off an alarm. You may see the schematic down here: 
### Image Explaining Cardboard Coin Sorting and Banking Machine Schematic
![](https://b3van8qm1o7ou9d3b48qdhsg-wpengine.netdna-ssl.com/wp-content/uploads/2019/07/unnamed.png)
# _2. Automatic sorting machine – Mechatronics Student Project_
## About
This machine was created as a student project for the subject Construction & CAD, at the Mechanical Engineering faculty in Skopje, by a team of five students.
It is a machine that is sorting two types of plates. One of the plates have holes and the other ones don’t have. Our task was to develop a machine that will sort out these plates automatically. We have came out with this solution, which actually won the first place out of 25 other machines.
[Automatic Sorting Machine](https://youtu.be/qmADj6uyrW0)
## How It Works
* This is how the Automatic Sorting Machine works:
* The plates are fed into the machine by hand.
* The roller aligns the plates to fall in the plate magazine one by one.
* When the plate reach the bottom of the sorter, it triggers a micro switch.
* When the switch is on, the LED turns ON.
* If the plate has a hole the Photocell will receive more light and the motor will rotate to one side.
* If the plate doesn’t have a hole the Photocell will receive less light and the motor will rotate to the other side.
### Images Describing The Parts Of The Bot
#### Fig.1
![](https://howtomechatronics.com/wp-content/uploads/2015/01/Automatic-Sorting-Machine1.jpg?ezimgfmt=rs:400x600/rscb2/ng:webp/ngcb2)
#### Fig.2
![](https://howtomechatronics.com/wp-content/uploads/2015/01/Roller-and-Aligners.jpg?ezimgfmt=rs:780x438/rscb2/ng:webp/ngcb2)
#### Fig.3
![](https://howtomechatronics.com/wp-content/uploads/2015/01/Micro-Switch.jpg?ezimgfmt=rs:780x452/rscb2/ng:webp/ngcb2)
#### Fig.4
![](https://howtomechatronics.com/wp-content/uploads/2015/01/LED-and-Photocell.jpg?ezimgfmt=rs:780x386/rscb2/ng:webp/ngcb2)
## Schematic Circuit Diagram
![](https://howtomechatronics.com/wp-content/uploads/2015/01/Electronics-circuit.jpg?ezimgfmt=rs:780x544/rscb2/ng:webp/ngcb2)

The machine uses PIC16F628A micro-controller and it is programmed using MikroElektronika.

### Components Used To Build it
|Sl.no|Contents|
|-----|--------|
|1.| External AC Power Supply|
|2.| DC Motor| 
|3.| Roller| 
|4.| Aligners| 
|5.| Plates Magazine|
|6.| Micro Switch|
|7.| PhotoCell| 
|8.| One Full Size Cardboard| 
|9.| Jumper Wires| 
|10.| Some Wooden Frames/Cuttings Of Different Cross Sections|
### Sources 
Images And Copyright Holders: https://howtomechatronics.com


## 3.Simple Coin Sorting Bot 
![Pictures mentioned here is for visualtion purpose only](https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/11c458b938888912c9e81a4b36ce6f44/large.jpg)
## Why do we need this bot?
In day to day life it is essential to handle the money very carefully (here our primary focus is the commercial areas),you see from a simple hotel to a 5star/7star restaurants,banks...and so on there are various kinds of methods adopted to manage the incoming hard cash notes (like note counting machine)but what about the "coins"?...the possible answer may be that we can handle the coins up to an extent but what if the coins are too bulky? we cannot simply pick each and every coin and sort it as Rs1,Rs2,Rs5!
Yes! Here the role of our sorting bot comes into the action, The Sorting bot which we are designing is to serve the same purpose. 

Our Simple Bot will provide a little efficiency for managing the coins by reducing the effort of finding, picking each and every coin to directly picking up the specific coins to be returned back to the customers.  

## Principle and working
### What principle does it work with?
Here We are using the diameters of the different coins as our prime factor to identify them and sort accordingly in the project. 
Since every type of coin has different diameter we use it to our advantage to sort them out by letting it them to slide through different sized slits. 
### How Does It Work ?
1. Coins are randomly put into the coin collection tray
1. Then the Coins are pushed into the main channel
1. Thereafter the coins get aligned and fall into their respective slits accordingly as per their diameters and get uniformly arranged 
1. Then the number of coins which fall into their respective slots are then counted  
1. Later the machine displays the total number of coins in their respective slots as well as the total sum of amount in each slot
1. Finally If the User wishes to know the net amount in all the three slots then grand total of slots rs1,rs2,rs5 will be retotalled and displayed. 
## The Blue Print


### Sources
*  Youtube: https://youtu.be/N5rcbEsfzlo
*  Google : https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/11c458b938888912c9e81a4b36ce6f44/large.jpg
## Some needed materials 

1.small display screen

![screen](https://5.imimg.com/data5/HL/PL/MY-651239/8x2-small-lcd-500x500.jpg)

2.Adruino

![adruino](https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg)

3.  Wires

4.  Frame for the body

![object sorter](https://www.intimus.com/wp-content/uploads/2018/01/Intimus-CB-15-Industrial-Coin-Sorter-Wrapper.jpg)

# 4.The Object Sorting Bot
In many Industrial application systems object sorting based on different criteria. The colour can be one of the criteria. The real
challenge is to improve existing sorting system in the modular processing system which consists of four integrated stations of
identification, processing, selection and sorting with a new image processing feature. Object Sorting Robot using image
processing is operating with ARM 7 and MATLAB software. For the detection of colour, it uses image processing technique. This
robot has robotic arm which is used for the function of pick and place, and its arm can move in a vertical direction. This paper
presents a object sorting system which is based upon the colour with the advantage of image processing. Image is captured in realtime by a webcam and then image processing is used for identification of colour and information out of it. This information is
used for picking process of the perticular object on the basis of colour and place at desired position. The Proposed system deals
with an automated material handling system. The aim of the project is classify the objects based on its colour, with advantage of
low cost and highly accurate results.

## How the bot works
Robot is a mechanical device that is designed and
programmed to carry out instruction and perform particular
duties automatically, with speed and precision. Robots are
reprogrammable devices and best suited in sensing, gripping,
and moving objects or in performing repetitive tasks such as
pick and place, welding, handling radioactive elements and
exploration tasks. The goal of the object sorting robot using
image processing is to develop a typical model used to pick
and place the desired colour objects from one location to
another. This robot is used in sorting the objects in a mixture
of different colour objects. MATLAB software is used to
achieve the goal of this project. MATLAB software is consist
a lot of image processing library which is use for object
detection based on colour. Coding of this project is done in
MATLAB software and it shall be efficient to achieve our
goal. An algorithm was developed in MATLAB system is to
recognize the colour and send command to the microcontroller
with the help of serial communication. This project involves
with a main tasks, which are coloured object search detection,
and navigation. Some industrial work can be dangerous to
human, so this robot is can be used for reduce the risk for
human also it can help to consume less time and used to avoid
labors.

### Components needed
1. ARM 7(LPC 2138)
2. Camera
3. MATLAB
4. Servo motor
5. Stepper motor

![object sorter](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTONpvBG6z-hEGMxmD4Ina2ZBiRdVSofdARoqKbnOw9Fo9CNx1q0c0si3AB534vtK1mquc&usqp=CAU)

![object sorter 2](https://www.researchgate.net/profile/Jamshed-Iqbal-2/publication/280642894/figure/fig3/AS:667719041044493@1536208033556/AUTAREP-performing-object-sorting-operation-12.png)

### Refrences and Sources
1.”Colour object counting and sorting mechanism using
image processing approach” Avadhoot R.Telepatil1, 2Prashant
M. Jadhav Assistant Professor, Electronics & Telecomm.
Engg. Dept, D.K.T.E’s TEI, Ich2 Assistant Professor,
Electronics Engg. Dept, D.K.T.E’s TEI, Ich 

2.“multiple object recognition robot” Vinod D. Mhaske1
,Vishwas Shivsamb2, Prof. S.S. Dathkhore3

3.https://www.ijert.org/object-sorting-robot-using-image-processing

# 5.The Color Sorting Bot

## Design
All we need for this Arduino project is one color sensor (TCS3200) and two hobbyist servo motors, which makes this project quite simple but yet very fun to build it. In the first place, using the Solidworks 3D modeling software I made the design of the color sorter and here’s its working principle:
![color](https://howtomechatronics.com/wp-content/uploads/2016/07/Color-Sorting-Machine-Arduino-Project-Solidworks-Model.jpg)

## Working 
* Initially, the colored skittles which are held in the charger drop into the platform attached on the top servo motor.
* Then the servo motor rotates and brings the skittle to the color sensor which detects its color.
* After that the bottom servo motor rotates to the particular position and then the top servo motor rotates again till the skittle drop into the guide rail.

![object sorter](https://howtomechatronics.com/wp-content/uploads/2016/07/Color-Sorting-Machine-Servo-Motors.jpg)

###  Circuit schematics for color sorter

![color](https://howtomechatronics.com/wp-content/uploads/2016/07/Arduino-Color-Sorting-Machine-Circuit-Schematic.png)

### Materials required
* TCS230 TCS3200 Color Sensor
* Arduino Nano
* Breadboard and Jump Wires
* Servo Motor 
* Switch
* Power Jack

### Reference and credits to: 
https://howtomechatronics.com/projects/arduino-color-sorter-project/


