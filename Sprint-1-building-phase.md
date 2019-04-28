## Subsystem name:-
Movement and controlling.

## Fabrication plan:-
* We choose foam sheet of 10mm thickness as our base to reduce the overall weight.
* The foam sheet was cut into 20x30 cm in length.
* A rectangular shaped piece was cut in the center of foam sheet.
* Mesh sheet is placed on foam sheet covering the hollow rectangular part.
* This mesh allows the collected sand particles to fall down.
* 2 dc motors of 60 rpm is used for movement.
* Circular plastic wheels with rubber grip is connected to the motor shaft.



## Interaction aspect details:-
With the help of Bluetooth module we can send the appropriate function to the bot. The coding part is done in such a way that the relays receive high or low status thus controlling the movement of the motor shaft through Bluetooth connection.


## Program:-
* /*ARDUINO IDE CODE */

* void setup() {
*   Serial.begin(9600);
*   pinMode(13,OUTPUT);
*   
*   pinMode(2,OUTPUT);
*   pinMode(3,OUTPUT);
*   pinMode(4,OUTPUT);
*   pinMode(5,OUTPUT);
* }

* void loop() {
*   char data;
*   data=Serial.read();
*   int IR_STATE=digitalRead(8);
*   if(data=='1' && IR_STATE==HIGH)/*FORWARD*/
*   {
*   digitalWrite(2,HIGH);
*   digitalWrite(3,LOW);
*   digitalWrite(4,HIGH);
*   digitalWrite(5,LOW);
*   digitalWrite(6,HIGH);
*   digitalWrite(7,HIGH);
*   digitalWrite(9,HIGH);
*   }
*   
*   else if(data=='2'&& IR_STATE==HIGH)/*BACKWARDS*/
*   {
*   digitalWrite(2,LOW);
*   digitalWrite(3,HIGH);
*   digitalWrite(4,LOW);
*   digitalWrite(5,HIGH);
*   digitalWrite(6,HIGH);
*   digitalWrite(7,HIGH);
*   digitalWrite(9,HIGH);
*   }
*   
*   else if(data=='3'&& IR_STATE==HIGH)/*RIGHT*/
*   {
*   digitalWrite(2,HIGH);
*   digitalWrite(3,LOW);
*   digitalWrite(4,HIGH);
*   digitalWrite(5,HIGH);
*   digitalWrite(6,HIGH);
*   digitalWrite(7,HIGH);
*   digitalWrite(9,HIGH);
*   }

*   else if(data=='4'&& IR_STATE==HIGH)/*LEFT*/
*   {
*   digitalWrite(2,HIGH);
*   digitalWrite(3,HIGH);
*   digitalWrite(4,HIGH);
*   digitalWrite(5,LOW);
*   digitalWrite(6,HIGH);
*   digitalWrite(7,HIGH);
*   digitalWrite(9,HIGH); 
*   }


## Built sub system photo:-

