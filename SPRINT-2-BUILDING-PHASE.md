## SUB SYSTEM NAME 
CLEANING 
##  FABRICATION PLANNING
CLEANING SLIDER is made with foam board of 10 mm,2 ft X 10cm, rack is mounted on top and bottom of the white board.
Magnetic duster is attached to foam board. MOTOR is clamped on both top and bottom of the foam board. Two motors connected to two relay and it is connected to ARDUINO MEGA 2560.
## INTERACTION ASPECT DETAILS
IT is controlled by bluetooth module by tapping the button clockwise the pinion attached to the slider starts to move clockwise ,by tapping the button anti-clockwise the pinion attached to the slider starts to move anti-clockwise, by tapping the button stop , pinion attached to it stops
## PROGRAM
void setup() {
  // put your setup code here, to run once:
pinMode(2,OUTPUT);
pinMode(3,OUTPUT);
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);
pinMode(7,OUTPUT);
pinMode(8,OUTPUT);
Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
char data;
data=Serial.read(); 
 
 
 if (data=='0')
  {
    digitalWrite(2,HIGH);
    digitalWrite(3,HIGH);
    digitalWrite(4,HIGH);
    digitalWrite(5,HIGH);
    digitalWrite(8,LOW);    digitalWrite(7,HIGH);
  }
  else if (data=='1')
  {
    digitalWrite(2,LOW);
    digitalWrite(3,HIGH);
    digitalWrite(4,HIGH);
    digitalWrite(5,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(7,LOW);
  }
 
  else if (data=='2')
  {   
    digitalWrite(2,HIGH);
    digitalWrite(3,LOW);
    digitalWrite(4,LOW);
    digitalWrite(5,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(7,LOW);
  }
}
IMAGE
![](https://github.com/B-division-2019-2020-odd/Repo-04/blob/master/IMG-20191209-WA0017.jpg)