## Subsystem name:-
Collection and alerting.

## Fabrication plan:-
* A shovel made of aluminium sheet is connected to the front of the bot.
* This shovel is capable of upward and downward movement by the help of a 10 rpm DC motor.
* DC motor moves clockwise for lifting the shovel upwards and anti-clockwise for downward movement.
* This shovel collects the trash and place it on the mesh.
* An IR sensor is placed in bin part such that when the trash reaches its threshold capacity it almost touches the roof part of the bin and comes in front of IR making it in its low state and alerting the user with use of a beeper machine.


## Interaction aspect details:-
* Movement of shovel is controlled with the help of Bluetooth module.
* Relay connected to the DC motor receives high and low status making its shaft rotate in clockwise and counter clockwise    directions.
* User gets interacted when the trash reaches to its threshold capacity with use of a beeper.


## Program:-
* void setup() {
*   Serial.begin(9600);
*   pinMode(13,OUTPUT);  

*   pinMode(6,OUTPUT);
*   pinMode(7,OUTPUT);

*   pinMode(8,INPUT);
   
*   pinMode(9,OUTPUT);}


* void loop() {
*   char data;
*   data=Serial.read();
*   int IR_STATE=digitalRead(8);

* else if(data=='5'&& IR_STATE==HIGH)/*SHOVEL UP*/{

*     digitalWrite(6,HIGH);
*     digitalWrite(7,LOW);
*     digitalWrite(9,HIGH);}


*   else if(data=='6'&& IR_STATE==HIGH)/*SHOVEL DOWN*/{

*     digitalWrite(6,LOW);
*     digitalWrite(7,HIGH);
*     digitalWrite(9,HIGH);}


*  else if(IR_STATE==LOW){

*     digitalWrite(6,HIGH);
*     digitalWrite(7,HIGH);
*     digitalWrite(9,LOW);
*     delay(3000);}

## Built sub system photo:-

![zxc](https://user-images.githubusercontent.com/46984017/56863080-ab06b100-69cf-11e9-81fc-7c11520f64ee.JPG)
![vbn](https://user-images.githubusercontent.com/46984017/56863112-1cdefa80-69d0-11e9-99bd-eac2a75b27ac.JPG)




