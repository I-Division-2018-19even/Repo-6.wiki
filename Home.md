# Gathering pertinent information
## Existing solutions
The existing solutions of the problem are:
#  Rangavalli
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



