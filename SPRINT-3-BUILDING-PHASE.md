## SUBSYSTEM NAME 
INDICATION
## FABRICATION PLAN
TWO LED LIGHTS namely red and green it is clampped to the up of slider 
## INTERACTION ASPECTS DETAILS 
When motor moves moves shows green light whereas when the slider is stationary the led shows red light 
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
## IMAGE
![](https://github.com/B-division-2019-2020-odd/Repo-04/blob/master/20191209_111146%20(1).jpg)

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