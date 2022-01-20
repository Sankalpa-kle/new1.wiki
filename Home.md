# Ardunio controlled marble maze labyrinth board game
## components used: -

### 1)Arduino uno 
### 2) Servo motor sg90 - 2pcs
### 3) Jumper wires
### 4) Breadboard
### 5) Modulo joystick

![_dsc3000_YWQ1jNILbE (1)](https://user-images.githubusercontent.com/97287202/150112264-87dd7d34-13b2-4276-8b26-56aa35b6d633.jpg)

# Mechanism: -
*_**Here, two servo motors are used to controll the movement of servo motor.These servo motor are controleed using modulo joystick,which controlls the movement of maze box**_*

*_**An infrared sensor can be used to sense the ball at the finishing end.When the sensor senses the ball, it means that the game is finished**_*.

*_**And LCD display can be used to display that game is over?or to display the name of the player,**_*

*_**Whenever the IR sensor senses high,LCD will display the name of winner/player.**_*.

# Circuit diagram
![mazewiring_bb_LaxmUJquii (1)](https://user-images.githubusercontent.com/97287202/150113553-c99c306a-01f2-47d4-a407-7acf6db91e4a.jpg)

# code
#include <Servo.h>
Servo myServoX; // define servo motor for X-axis 

Servo myServoY; // define servo motor for Y-axis 

int ServoXPin = 8; // define  X-axis pin

int ServoYPin = 9; // define  Y-axis pin

int ServoXHomePos =90; // set home position for servos

int ServoYHomePos =90; 
 
int ServoXPos =103;

int ServoYPos =135; 

int XAxlePin = A0; // define  X-axis pin control for joystick A0

int YAxlePin = A1; // define  Y-axis pin control for joystick A1

int XAxleValue = 0; // set start up value for joystick

int YAxleValue = 0;

int Direction = 0;

int range = 12; // output range of X or Y movement

int center = range/2; // resting position value

int threshold = range/4; // resting threshold

void setup()
{
myServoX.attach(ServoXPin); // attaching servo X 

myServoY.attach(ServoYPin); // attaching servo Y

ServoXPos = ServoXHomePos;  // update ServoXPos with home position as startup

ServoYPos = ServoYHomePos;  // update ServoYPos with home position as startup

myServoX.write(ServoXPos);

myServoY.write(ServoYPos);

Serial.begin(9600);

}

void loop()
{
XAxleValue = readAxis(XAxlePin);

YAxleValue = readAxis(YAxlePin);

Serial.print(XAxleValue,DEC);

Serial.print(" - ");


Serial.println(YAxleValue,DEC);

// check the values of joystick and move the servos smothly with delay of 100 millisecond

if (XAxleValue>0) { ServoXPos++; myServoX.write(ServoXPos); delay(100*(7-XAxleValue)); }

if (XAxleValue<0) { ServoXPos--; myServoX.write(ServoXPos); delay(100*(7+XAxleValue)); }


if (YAxleValue>0) { ServoYPos++; myServoY.write(ServoYPos); delay(100*(7-YAxleValue)); }

if (YAxleValue<0) { ServoYPos--; myServoY.write(ServoYPos); delay(100*(7+YAxleValue)); }


if (ServoXPos>ServoXHomePos+20) { ServoXPos=ServoXHomePos+20; }

if (ServoXPos<ServoXHomePos-20) { ServoXPos= ServoXHomePos-20; }

if (ServoYPos>ServoYHomePos+20) { ServoYPos=ServoYHomePos+20; }


if (ServoYPos<ServoYHomePos-20) { ServoYPos= ServoYHomePos-20; }

delay(10);

}

int readAxis(int thisAxis)
 {
// read the analog input:

int reading = analogRead(thisAxis);

// map the reading from the analog input range to the output range:

reading = map(reading, 0, 1023, 0, range);

// if the output reading is outside from the

// rest position threshold, use it:

int distance = reading - center;

if (abs(distance) < threshold)
 {

distance = 0;

}


// return the distance for this axis:

return distance;

}

# _Design of maze box_

![Screenshot (142)](https://user-images.githubusercontent.com/97287202/150368644-42b776c5-8aae-4df4-aa49-3636fb76f326.png)



![Screenshot (141)](https://user-images.githubusercontent.com/97287202/150368658-24518c1e-93da-4d03-b47c-15f0d9932591.png)


