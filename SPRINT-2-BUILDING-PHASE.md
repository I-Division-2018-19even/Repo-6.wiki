# SUBSYSTEM NAME--STORING AND DRAWING UNIT

## FABRICATION PLAN

1. Laser cutting to make acrylic links
 
## INTEGRATION ASPECT DETAILS

|Aspects|sub system 2|
-|-|
energy interaction|1|
data interaction|1|
material interaction|1|
spatial interaction|1|

### Explanation: 

Between subsystem 1 and subsystem 2:
* There is flow of electrical energy

*  Programmes

* Rangoli powder 

* There is spatial interaction like moving arm.

## PROGRAM

 #include<Servo.h>

  int angle1,angle2;

  int pos = 0; 

  Servo myservo;

  Servo s1,s2;

void setup() {

  // put your setup code here, to run once:

Serial.begin(9600);

s1.attach(2);

s2.attach(9);

myservo.attach(3);

s1.write(60);

s2.write(55);

myservo.write(60);

}

void loop() {

  // put your main code here, to run repeatedly:

char data=Serial.read();

if(data=='a')

{

for(angle1 = 60,angle2 = 55;angle1<=145,angle2<=140;){

  s1.write(angle1);

  s2.write(angle2);

  angle1=angle1+2;

  angle2=angle2+2;

  delay(25);

  }

  
}

if(data=='b')

{

  for(angle1= 145,angle2=140; angle1>=60,angle2>=55;){

  s1.write(angle1);

  s2.write(angle2);

  angle1=angle1-2;

  angle2=angle2-2;

  delay(25);

  }

}

if(data=='c')

  {

  for (pos = 60; pos <= 120; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

  }

  }

  if(data=='d')

  {

  for (pos = 120; pos >= 60; pos -= 1) { // goes from 180 degrees to 0 degrees

    myservo.write(pos);              // tell servo to go to position in variable 'pos'

    delay(15);                       // waits 15ms for the servo to reach the position

  }

}

## BUILT SYSTEM PHOTO

