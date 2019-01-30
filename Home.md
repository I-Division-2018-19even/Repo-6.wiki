# Gathering pertinent information
## Existing solutions
The existing solutions of the problem are:
#  1. Rangavalli
A machine to draw Rangavalli/Rangoli which is an art form from India in which patterns are created on the floor using materials such as colored rice, dry flour, colored sand or flower petals.
### Sketch
![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/mainFrame.jpg)
IMG.1

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/roller.jpg)

IMG.2

## Dicussion and Brainstorming

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/crossOver.png)
IMG.3

The Rangavalli  is the machine which is designed to work outdoor on field, so the machine should be as sturdy as possible. While making the Rangavalli the accuracy of the mechanism can be in the range of 5 to 7 mm. Previously we have decided use XY mechanism which is very accurate and uses two stepper motors, which in terms eases the programming and troubleshooting as well. By looking at the diagram which is included above is the red circle indicates the crossover of the timing belt which may cause the error.

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/mtm%20error_1.jpg)
IMG.4

When edited the configuration file of the Marlin firmware and uploaded in to our RAMBo board; at the first run an error was observed.. Error is saying

MINTEMP triggered, system stopped! Heater_ID: 0

looking at the error it was understood that this is because of the fact that Marlin is looking out for the primary heater which is usually present at the extruder of the 3D printer. So, to rectify it quickly an dummy sensor at the sensor connection was added to quickly jump to next step.
## Building the machine
Below is the 3D cad Model of the cycloid mechanism

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/3dModel.jpg)

img.5

Rangoli Extruder
 

RAMBo ports

![](http://archive.fabacademy.org/2016/fablabvigyanashram/teamWork/img/Rambo-conn-all.jpg)
img.6

RAMBo Features
Logic
•	Arduino MEGA compatible Atmega2560 and Atmega32u2 processors are compatible with all RAMPS class firmware
•	Crystals for both usb and mcu (timing accurate to 10ppm)
•	4 Thermistor jacks
•	All extra pins broken out on both processors (allows using the 32u2 for LUFA AVR programmer, etc.)
•	2 channel SDRAMPS compatible SPI breakout
Motor Drivers
•	5 A4982 1/16th microstep motor drivers (A4984 1/8th prior to v1.1) (2 connectors on Z for Prusa Mendel and other dual Z printer designs)
•	Digital Trimpot for stepper current control
•	Current limit on driver IC VCC to prevent permanent latchup
•	Microstep mode configured by MCU through firmware (no jumpers needed)
•	Test points for driver control signals
•	Step and Direction pins are on their own ports for synchronous movement capability
•	Extra driver ports broke out for up to 3 additional drivers (some of the motor extension pins are shared with max endstop and a pin allocated for SPI-SS extensions)
PWM DC outputs (Extruders, Fans, Etc.)
•	6 outputs
•	Low resistance mosfets for cool running
•	Indicator led for each channel
Power
•	Three independent power rails for flexible input power configurations
o	Heated Bed, 15A 12-24V (version earlier than 1.1 limted to 14A 16V due to fuse rating, see rambo_development for hacks)
o	Extruders and fans, 5A 12-24V (fuse can be exchanged for up to 10A capacity) 10V-26V input voltage
o	Motors, 5A 12-24V (fuse can be exchanged for up to 10A capacity) 10V-26V input voltage
•	Built in SMPS for 5V generation


## Materials

Stepper Motor	NEMA-17 - 42mm	2	₹1,380.00	
Servo Motor	TowerPro SG MicroServo	1	₹190.00	http://www.amazon.in/TowerPro-SG-Micro-Servo-Motor/dp/B00MTFFAE0?tag=googinhydr18418-21&tag=googinkenshoo-21&ascsubtag=9d440534-4fcd-4274-921a-1069b1e187c7
Linear Bearing	688 Radial Bearing	4	₹329.00	http://www.ebay.in/itm/121910522468?aff_source=Sok-Goog
timing belt 6mm	6mm width, 2mm pitch	1 pic of 5m	₹730.00	http://www.amazon.in/E-accexpert-2GT-6mm-Rubber-Opening-Printer/dp/B0141NCUFY?ie=UTF8&keywords=timing%20belt%206mm&qid=1460566928&ref_=sr_1_4&sr=8-4
timing belt pulley		4	₹2,500.00	
Stepper Motor Clamp	NEMA-17 compatible		be designed in house	
timing belt and pulley	
3d Printer 2 meter GT2 Timing Belt + 2 GT2 pulley ( 20 teeth
2	₹1,160.00	http://www.amazon.in/Printer-meter-Timing-pulley-teeth/dp/B00YRXR1T4?ie=UTF8&keywords=pulley%2020%20teeth&qid=1460567396&ref_=sr_1_2&sr=8-2
Wood Strip Block		4	₹250.00	
Linear Motion Rod		1	₹1,000.00	http://www.amazon.in/s/ref=a9_sc_1?rh=i%3Aaps%2Ck%3Aflexible+couplings&keywords=flexible+couplings&ie=UTF8&qid=1460569982
Stepper Motor Bracket		2	be designed in house	
Screw M4×8		35	₹50.00	
Screw M4×14		60	₹50.00	
Srew M4×30		2	₹20.00	
Nut M4		20	₹50.00	
Headless Set Screw M3x5		8	₹40.00	
Countersunk Screw M3x8		15	₹45.00	
RAMBo	CNC controller	1	₹7,500.00	http://www.ebay.in/itm/321311390969?aff_source=Sok-Goog
12V 5A SMPS		1	₹450.00	http://www.ebay.in/itm/121926133252?aff_source=Sok-Goog




