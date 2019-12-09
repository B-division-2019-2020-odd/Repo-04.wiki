# A) SUBSYSTEM NAME:IR SENSOR
## B) FABRICATION PLAN
 IR sensor is attached to the foam board which is facing to the white board IR sensor having 3 pins named GND,VCC,input these pins are to connected to ARDUINO MEGA 2560 BOARD namely GND TO GND ,VCC TO 5 VOLTS, & input to PIN 10 and it works on ARDUINO IDE PROGRAME 

## C) INTERACTION ASPECT DETAILS 

When the IR SENSOR detects the white board the motor starts , when the IR SENSOR comes out of the board it stops 

##  D) PROGRAM 
void setup() {
  // put your setup code here, to run once:
pinMode(10,INPUT);
//pinMode(12,INPUT);
Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
int IR_state1=digitalRead(10);
//int IR_state2=digitalRead(12);
Serial.println(IR_state1);
//Serial.println(IR_state2);
}

## IMAGE![](https://github.com/B-division-2019-2020-odd/Repo-04/blob/master/IMG-20191209-WA0015.jpg)
