# 1} SUB-SYSTEM NAME:BASE
# 2}FABRICATION PLAN:

The fabrication of this sub-system involves the usuage of 2 dc motors which are operated through 2 channel relay module and 1 roller for the movement of the base. The chasis is of metal and further it is made of 5mm acrylic sheet which involes the laser cutting of acrylic sheet.
# 3}PROGRAM:
void setup() {

  Serial.begin(9600);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(9,OUTPUT);

 }

void loop()

  {

    digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

    delay (3000);

    digitalWrite(6,HIGH);

    digitalWrite(7,LOW);

    digitalWrite(8,HIGH);

    digitalWrite(9,LOW);

    delay(3000);

    digitalWrite(6,LOW);

    digitalWrite(7,HIGH);

    digitalWrite(8,LOW);

    digitalWrite(9,HIGH);

    delay(3000);

    digitalWrite(6,LOW);

    digitalWrite(7,LOW);

    digitalWrite(8,LOW);

    digitalWrite(9,LOW);

    delay(3000);

}

#Sprint 1 image
![](https://github.com/e-division-2019-2020-odd/Repo-03/blob/master/IMG_20191113_190158.jpg)