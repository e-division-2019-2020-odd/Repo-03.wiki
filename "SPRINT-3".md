# SUB-SYSTEM NAME: GRIPPER

## FABRICATION DETAILS:

For this sub-system we have used 3mm acrylic sheet which is cut through laser printing. We have used 1 toy-servo SG90 for gripping the object.

## INTERGRATED PROGRAM
#include <Servo.h>
Servo myservo1;
Servo myservo2;
Servo myservo3;

 int pos1=0;
 int pos2=0;
 int pos3=0;

 
void setup() {



Serial.begin(9600);

pinMode(6,OUTPUT);

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(9,OUTPUT);

myservo1.attach(2);

myservo2.attach(3);

myservo3.attach(4);

}

void loop() {

    digitalWrite(6,HIGH);
    digitalWrite(7,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    delay(500);
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    delay(500);
    digitalWrite(6,LOW);
    digitalWrite(7,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    delay(500);
    digitalWrite(6,LOW);
    digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
    delay(500);
    for (pos1 = 0; pos1 <= 90; pos1 += 1)
    {
    myservo1.write(pos1);
    delay(15);
    }
    for(pos1=90; pos1>=0; pos1 -=1)
    {
      myservo1.write(pos1);
      delay(15); 
    }
    for (pos2 = 0; pos2 <= 30; pos2 += 1)
    {myservo2.write(pos2);
    delay(15);
    }
     for(pos2=30; pos2>=0; pos1 -=1)
    {
      myservo1.write(pos1);
      delay(15); 
    }
  
    for (pos3 = 0; pos3<= 60; pos3 += 1)
    {
      myservo3.write(pos3);
      delay(15); 
 }
 for (pos3 = 60; pos3 <= 0; pos1 += 1)
 {
    myservo3.write(pos3);
    delay(15);}
  
  }

}

IMAGE
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/IMG_20191128_160247.jpg)

![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/IMG_20191128_162120.jpg)
