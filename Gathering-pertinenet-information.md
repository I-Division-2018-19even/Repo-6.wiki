# Gathering pertinent information
## Introduction
* We have decided to make Rangoli making machine.Rangoli is a art in which granular flour of marble is used to draw picture and different designs. In India it is tradition to draw rangoli on special occasions.

* In India early in the morning people showers water on floor in front of house and draws Rangoli. Specially ladies does this task. But now a days there are professional artist who makes beautiful rangolies too. Makgin a rangoli consumes significant amount of time if there is no practice also it is a part of skill.

* Everybody wants to draw beautiful Rangoli in front of their house but most of the time ,due to scarcity of time they unable to do so. That’s why we want to develop rangoli making machine in make a machine assignment.



## Existing solutions
The existing solutions of the problem are:
#  1. Rangavalli

A machine to draw Rangavalli/Rangoli which is an art form from India in which patterns are created on the floor using materials such as colored rice, dry flour, colored sand or flower petals.
### Sketch
![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/mainFrame.jpg)
img.1

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/roller.jpg)

img.2

## Dicussion and Brainstorming

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/crossOver.png)
img.3

The Rangavalli  is the machine which is designed to work outdoor on field, so the machine should be as sturdy as possible. While making the Rangavalli the accuracy of the mechanism can be in the range of 5 to 7 mm. Previously we have decided use XY mechanism which is very accurate and uses two stepper motors, which in terms eases the programming and troubleshooting as well. By looking at the diagram which is included above is the red circle indicates the crossover of the timing belt which may cause the error.
When edited the configuration file of the Marlin firmware and uploaded in to our RAMBo board; at the first run an error was observed.. Error is saying

MINTEMP triggered, system stopped! Heater_ID: 0

looking at the error it was understood that this is because of the fact that Marlin is looking out for the primary heater which is usually present at the extruder of the 3D printer. So, to rectify it quickly an dummy sensor at the sensor connection was added to quickly jump to next step.
## Building the machine
Below is the 3D cad Model of the cycloid mechanism

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/3dModel.jpg)

img.4

Rangoli Extruder
 

RAMBo ports

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/Rambo-conn-all.jpg)
img.5

RAMBo Features
Logic
• Arduino MEGA compatible Atmega2560 and Atmega32u2 processors are compatible with all RAMPS class firmware.

• Crystals for both usb and mcu (timing accurate to 10ppm).

• 4 Thermistor jacks.

• All extra pins broken out on both processors (allows using the 32u2 for LUFA AVR programmer, etc.)

• 2 channel SDRAMPS compatible SPI breakout Motor Drivers.

• 5 A4982 1/16th microstep motor drivers (A4984 1/8th prior to v1.1) (2 connectors on Z for Prusa Mendel and other dual Z printer designs).

• Digital Trimpot for stepper current control.

• Current limit on driver IC VCC to prevent permanent latchup.

• Microstep mode configured by MCU through firmware (no jumpers needed).

• Test points for driver control signals.

• Step and Direction pins are on their own ports for synchronous movement capability.

• Extra driver ports broke out for up to 3 additional drivers (some of the motor extension pins are shared with max endstop and a pin allocated for SPI-SS extensions).


• 6 outputs PWM DC outputs (Extruders, Fans, Etc.)

• Low resistance mosfets for cool running.

• Indicator led for each channel.

• Three independent power rails for flexible input power configurations.

• Heated Bed, 15A 12-24V (version earlier than 1.1 limted to 14A 16V due to fuse rating, see rambo_development for hacks).

• Extruders and fans, 5A 12-24V (fuse can be exchanged for up to 10A capacity) 10V-26V input voltage.

• Motors, 5A 12-24V (fuse can be exchanged for up to 10A capacity) 10V-26V input voltage.

• Built in SMPS for 5V generation.


## Materials

Sl. No.|Components or Parts used|Specification|Cost|Links
-|-|-|-|-
1|Stepper Motor|NEMA-17 - 42mm|1,380.00
2|Servo Motor|TowerPro SG MicroServo|190.00|http://www.amazon.in/TowerPro-SG-Micro-Servo-Motor/dp/B00MT
3|Linear Bearing|688 Radial Bearing|329.00|http://www.ebay.in/itm/121910522468?aff_source=Sok-Google.com
4|timing belt 6mm|6mm width, 2mm pitch|730.00|http://www.amazon.in/E-accexpert-2GT-6mm-Rubber-Opening-Printer/dp/B0141NCUFY?ie=UTF8&keywords=timing%20belt%206mm&qid=1460566928&ref_=sr_1_4&sr=8-4
5|timing belt pulley||1,160.00|
6|Stepper Motor Clamp|NEMA-17 compatible|be designed in house|
7|timing belt and pulley|3d Printer 2 meter GT2 Timing Belt + 2 GT2 pulley ( 20 teeth)|1,160.00|http://www.amazon.in/Printer-meter-Timing-pulley-teeth/dp/B00YRXR1T4?ie=UTF8&keywords=pulley%2020%20teeth&qid=1460567396&ref_=sr_1_2&sr=8-2
8|Wood Strip Block||250.00|
9|Linear Motion Rod||1,000.00|http://www.amazon.in/s/ref=a9_sc_1?rh=i%3Aaps%2Ck%3Aflexible+couplings&keywords=flexible+couplings&ie=UTF8&qid=1460569982
10|Stepper Motor Bracket||be designed in house|
11|Screw M4×8||50.00|
12|Screw M4×14||50.00|
13|Srew M4×30||20.00|
14|Nut M4||50.00|
15|Headless Set Screw M3x5||40.00
16|Countersunk Screw M3x8||45.00
17|RAMBo|CNC controller|7,500.00|http://www.ebay.in/itm/321311390969?aff_source=Sok-Goog
18|12V 5A SMPS||450|http://www.ebay.in/itm/121926133252?aff_source=Sok-Goog









# 2 Rangoli making Robot  
AIM: To make a robot which can draw simple shapes on the floor
## LIST OF COMPONENTS:
### 1: Arduino UNO
![IMG 1](https://lh5.googleusercontent.com/_MVmJGxq2VcGjPmG2inL36D6_DFls6Vho6tdJtDfcPoy63-ZNdGsDstc58HLDQvhka3VB-iR-g_-342oaz1zQwPfY8Nwvx0rRAIvWF004W6QeVTLTU-EET90H8ZLMU8lPLXcbbM)
img.6
### 3: 2200 mAh Battery
![IMAG 3](https://lh4.googleusercontent.com/2Kc8HtaBjQxr_2FHfArEmR8jor0k1hRtwgRK0f0XNpBFxpmpTEkDL0Rd-4oh1Ore5Rons7ddEjs6Pz0JIpsL_NG8plvLYSkn-CHrR3rM105vA6ktcdMi0yCIGw1LhIlJH-aFsuY)
img.7
### 3: Caster wheel
![IMAG 4](https://lh6.googleusercontent.com/vS6SVLq8Fv8C_HFTONT29HQGzUmZ0zexwbC8XeK7wHjGSHDlmzcnWxxgPCqDDKYMZ6KxEIaNdQXKGmNAa5hAhtmFfZncdJ0STo-yfILwia-O1mO51MAyNjuouXqcJerktcFbSDs)
img.8
### 4: Robot Mount
![IMAG 4](https://lh5.googleusercontent.com/tjbUyerklKJA1GsJwg6_8g7c0WukZfLknFHyBroKezGkl38NTlh8Iz4F2YaHqKU2_uLiynOd85A47M4hNOkpgxOfqOw0Tr_ZierFfXIw1uXqbJMHAdY_3mPxcDwMkmLYYiyRNlg)
img.9
### 5: 2 DC motors
![IMAG 5](https://lh4.googleusercontent.com/xrF3MaYEa370v2rcFL5gBWx5AwDt9TKNoK2M-oSLeupp8nOKqQWREym2dtKxJPgwAIoUi5Aji5fPM0FAK2l0t5Cysipp4HhT4RkPr9J6ZDEFUgcJ5Lcv__JE6nxcIlX99MqAzHk)
img.10
### 6: 1 Servo motor
![](http://3.bp.blogspot.com/-be-D2xbU-Ig/VRgQZST5zdI/AAAAAAAAAD8/pZLP58HFtLk/s1600/download.jpg)
img.11

### 8:  Wheels
![](https://lh5.googleusercontent.com/I65_4arV6pF-oEkWnAa_vxKCX7mEFz7BxJnJBD1kSrfz2k1I4lW9rCEdrZL3q_UgWJdENhG9Eg37riEmKV6WjTb4vEwPq3rQxvrEm9xmWfhp4ikYcstVKqDTxwbX8nRHJzpNSEU)
img.12

## SOURCE(S) OF COMPONENTS:
1.	Lajpat Rai Market, Chandni Chowk
2.	IED lab

## WORKING:

We'll be given a list of shapes by our mentor and we'll write the Arduino codes for the given shapes accordingly so that our robot is able to draw a rangoli of that shape taking care of where to and where not to drop the rangoli powder. 

Also we'll ensure that the robot does not smudge the rangoli when it is moving.

### INITIAL APPROACH:


1.	First of all, we'll start by making a well-functional robot which is able to move according to the given shapes.
2.	Our next milestone would be to attach a powder dropping device which is controlled by a servo motor. This device would control the powder-dropping process.
3.	Our last aim would be to ensure that the robot does not smudge the already drawn figure when it is drawing overlapping figures.
### TOOLS AND SOFTWARES USED:
1.	Arduino IDE
2.	Soldering kit
![](http://1.bp.blogspot.com/-wSH5-uQlTjw/VUNBHvhJ2II/AAAAAAAAAE0/QIFdUu6nK5g/s1600/20150501_141455.jpg)
img.13

LESSONS LEARNT
1) We learnt how to use a lipo battery properly.
2) We learnt how an h bridge works and how to use an h bridge properly.
3) We learnt to deal with problems related to the arduino getting overheated
4) We learnt the basic functioning of a basic arduino program,

### CHALLENGES FACED
1) Firstly, the h bridge refused to work properly,
2) Then it would work properly with one motor but would get overheated when both the wheels
would be connected to the arduino.
3) Unfortunately, our arduino stopped working at the last moment.
4)Calibrating the bot with respect to different surfaces.

### PRACTICAL USAGE
1) On a large scale the bot could be used to make the boundaries of racing tracks.
2) The bot could also be used as an aid to teaching in pre-school where it could serve as
an interactive and fun way to learn shapes, alphabets and serve as an extremely effective tool for visual learning.
3) A more sophisticated version of the bot could also be used as an effective tool for interior decoration.


# 3.SMART STRUCTURE FOR AUTOMATED RANGOLI
AIM: To make a robot which can draw rangoli designs on the floor

![IMG_16](https://www.researchgate.net/profile/Suman_Deb3/publication/286451406/figure/fig2/AS:391394230325250@1470327064111/Haptic-device-agent.png)

img.14
## SETUP EXPLANATION:  
 
•The best part of this system is its interactive behavior with the haptic device which is carried out using optical sensor for feedback. This feedback is processed and passed to Arduino placed on the agent through wireless medium for controlling the movement of the agent.

• Arduino is an open-source physical computing platform based on a simple microcontroller board, and a development environment for writing software for the board. It is easy to implement, has a simple structure with huge functionality. In this system Arduino UNO board is used.

• Arduino is connected to a wireless device ZigBee for receiving signal from the system through ZigBee shield. For the movement of agent Johnson geared wheels having 7inches by 6 inches dimension is used, the agent is significantly denoted by a glowing LED on center of the sprinkler in order to distinguish it from any other object in the vicinity of the camera.

• Johnson geared wheels are controlled by Arduino through Dual H-Bridge which accepts standard TTL logic levels and drive inductive loads such as motors. The Arduino is programmed to control the movement of the agent and for spraying color shown in figure.5 

• Rangoli to be drawn is first browsed and then it is passed through an edge detection filter for extracting the edges of desired Rangoli. Layer 3 virtually project this edge detected image. The system begins examining starting with one corner then onto the next in a straight manner as it may be. Here supposition is that the canvas will be of square or rectangular shape henceforth examining for the focuses is raster scanning method. 

• while it likewise locates agent’s position at first glance which is projected in layer 4. While scanning, system compares layer1 and Layer3 of the multilayered approach. In the wake of getting agent’s position system sends agent to first spot on Physical Layer or Layer 1. From there onwards the system will begin spraying the color.

• The sprayed position and sprayed shape is checked by the camera where it is always sending the live status of the depiction to the computer. Computer compares the sprayed image with the desired pattern which helps in keeping track of the working of the system. A flowchart is depicted below in figure 3 which explains the processing of this system. 
 

 
## SYSTEM DESIGN 
###  FUNCTIONALITY:  
 
The  system  is  designed  to  perform  traditional  painting  using  open  source  framework  with  contemporary  tools  to  create  human  drawing environment like situation. The flowchart for accomplishing such task is explained below, 

![IMG_17](https://www.researchgate.net/profile/Suman_Deb3/publication/286451406/figure/fig3/AS:391394230325251@1470327064153/Flowchart-of-the-system.png)

img.15
Flowchart of the system 
 
### SYSTEM ARCHITECTURE: 
 
 The system architecture is described in two parts i.e. software architecture and physical architecture. Figure 4 depicts physical architecture of the system whereas figure 5 is software architecture of the system. Lower part of figure 4 depicts position of haptic device and optical sensor. Upper part shows the system control through computer. There connection is through a wireless medium. 
 
### RESULT & EXPERIMENTS 
 
In this experiment we used haptic device with a sprinkler surmounted on it to draw the Rangoli. An image of Rangoli was given as input to the system. During the experiments the color used in this painting is such that it sticks to the canvas, avoiding spreading of the color due the movements of wheels of the agent.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/220px-Arduino_Uno_-_R3.jpg)  

![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Potentiometer.jpg/220px-Potentiometer.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Potentiometer_cutaway_drawing.png/290px-Potentiometer_cutaway_drawing.png)
 
![](https://4.imimg.com/data4/LW/QD/MY-125053/dc-motor-500x500.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Electronics-White-Breadboard.jpg/220px-Electronics-White-Breadboard.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Stepper_Motor_11.jpg/220px-Stepper_Motor_11.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7f/Wall-Wart-AC-Adapter.jpg/220px-Wall-Wart-AC-Adapter.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/75/Electronic-Axial-Lead-Resistors-Array.jpg/200px-Electronic-Axial-Lead-Resistors-Array.jpg)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/17/Voltage_Regulator.png/170px-Voltage_Regulator.png)

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/LED%2C_5mm%2C_green_%28en%29.svg/220px-LED%2C_5mm%2C_green_%28en%29.svg.png)

![](http://www.geeetech.com/wiki/images/1/1a/Relay_2.jpg)



### references 1:
•	RAMBo Wiki

•	Marlin Firmware

•	RAMBo firmwaress

•	Download Marlin from github

•	Importance of Rangoli

•	Secret behind Rangoli

•	Why do Indians draw Rangoli – Scientific Reason

•	How to bend Acrylic

•	Configuration.h - Marlin as per Rangavalli

•	bearingHousing.cdr

•	motorClamp.cdr

•	newMotorClamp.cdr



### REFERENCES 2:
1.	https://www.youtube.com/watch?v=W8Rcg6lYPcU
2.	https://www.youtube.com/watch?v=f0ASGn7V-E8
3.	http://www.arduino.cc/en/Main/ArduinoBoardUno
4.	http://www.arduino.cc/en/Tutorial/HomePage
 


##  REFERENCES 3: 
 
1.  Rangoli website. [Online]. Available from URL: http://en.wikipedia.org/wiki/Rangoli, accessed on 12
th
 Feb. 2015. 
2.  Yuxin Jing, et al. “ AndroRC: An Android Remote Control Car Unit  for Search Missions” , in Systems, Applications and Technology 
Conference (LISAT), 2014 , pp. 1 – 5 
3.  T. Gokyu, et al. “Development Of Wall Painting Robot” , in 13th ISARC, 1996, pp. 949-956 
4.  Ijeoma W. Muzan,  et al. “Implementation of Industrial Robot for Painting Applications”, in International Symposium on Robotics and 
Intelligent Sensors (IRIS), 2012 ,pp. 1329-1335 
5.  Jit Sengupta, et al. “Multilayered Optical Feedback for Controlling Haptic Devices”, International Journal of Computer Science and 
Network, Volume 3, Issue 6 (online), 2014 
6.  Arduino, Arduino Leonardo [Online], Available: http://arduino.cc/en/Main/ArduinoBoardLeonardo, accessed on 10
th
 Jan. 2015. 
7.  Zigbee,[Online], Available: http://en.wikipedia.org/wiki/ZigBee, accessed on 11
th
 Jan.2015.  
8.  Dual H-bridge, [Online], Available: http://www.instructables.com/id/Arduino-Modules-L298N-Dual-H-Bridge-Motor-Controll/, accessed 
on 10
th
 Jan. 2015. 








