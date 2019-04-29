# SUBSYSTEM NAME--CONTROLLING UNIT

## FABRICATION PLAN-

1.Aluminium sheet cutting for the base

2.Foam sheet cutting for housing of aurdino

3.Aluminium clamps cutting for fixing of motors

## INTERACTION ASPECT DETAILS

### subsystem 1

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

void setup() {

  // put your setup code here, to run once:

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(10,OUTPUT);

pinMode(11,OUTPUT);

Serial.begin(9600);

}

void loop() {

  // put your main code here, to run repeatedly:

char data=Serial.read();

if(data=='1')

{

  digitalWrite(7,HIGH);

   digitalWrite(8,LOW);

  digitalWrite(10,HIGH);

   digitalWrite(11,LOW); 

   delay(500);

   digitalWrite(7,LOW);

   digitalWrite(10,LOW);

   }

else if(data=='2')

{

  digitalWrite(7,LOW);

   digitalWrite(8,HIGH);

   digitalWrite(10,LOW);

   digitalWrite(11,HIGH); 

   delay(500);

   digitalWrite(8,LOW);

   digitalWrite(11,LOW);

   }
 
 
 if(data=='3')

 {

   digitalWrite(7,HIGH);

   digitalWrite(8,LOW);

   delay(500);

   digitalWrite(10,LOW);

   digitalWrite(11,LOW);

   delay(500);

 digitalWrite(7,LOW);

  }

  if(data=='4')

 {

   digitalWrite(7,LOW);

   digitalWrite(8,HIGH);

   delay(500);

   digitalWrite(10,LOW);

   digitalWrite(11,LOW);

   delay(500);

   digitalWrite(8,LOW);
 
  }
  

  else if(data=='5')

 {

  digitalWrite(10,LOW);

   digitalWrite(11,HIGH);

   delay(500);

   digitalWrite(7,LOW);

   digitalWrite(8,LOW);

   delay(500);

   digitalWrite(11,LOW);
 
  }

  if(data=='6')

 {

   digitalWrite(10,HIGH);

   digitalWrite(11,LOW);

   delay(500);

   digitalWrite(7,LOW);

   digitalWrite(8,LOW);

   delay(500);

   digitalWrite(10,LOW);
 
  }
 
 if(data=='7')

 {

  digitalWrite(10,LOW);

   digitalWrite(11,LOW);

   digitalWrite(7,LOW);

   digitalWrite(8,LOW);

   delay(500);
  
  }

} 


## BUILT SUBSYSTEM PHOTO


