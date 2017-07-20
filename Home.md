This is a new design of a TB6612 motor shield, which allows us to use the most simple and effective way to drive DC motors and stepper motors, usually in our robot project, need to use a lot of DC motor and servo motor, this shield can meet your requirements, it can drive four DC motors and two servo motors.

We use the TB6612 chip drivers with 1.2A per channel current capability (you can draw up to 3A peak for approx 20ms at a time), its motor voltage is low, so you get more vacuum out of your batteries, and there are Built-in flyback diodes as well. Using the onboard PWM driver chip - PCA9685PW, it can handle all the motor on the I2C bus and speed control, due to the characteristics of I2C, you can also connect other I2C devices or shield to the same pin, so it can and Arduino / Crowduino compatible. Stackable design and 5 address-select pins allow it to stack up to 32 shields so that you can control 128 DC motors and 64 stepper motors that you can use to complete any Arduino project you want.

![](https://www.elecrow.com/wiki/images/thumb/4/47/TB6612_motor_sheild.jpg/600px-TB6612_motor_sheild.jpg)

Interface:

![](https://www.elecrow.com/wiki/images/thumb/1/17/Tndg.jpg/700px-Tndg.jpg)

Specifications:

Chip Working Voltage: 5V

Motor Working Voltage: 12V

Dimension: 70mm(L)*53mm(W)*23mm(H)

Weight：27g

Usage:

DC Motor

1.For this application, you should Provide DC 12V power to the motor shield.The DC motor is connected to the MI port.

![](https://www.elecrow.com/wiki/images/thumb/2/29/Tb1.jpg/400px-Tb1.jpg)

2. Copy the folder of “:Adafruit_MotorShield library” to the Arduino library file: … \Arduino\libraries

3.Open the arduino IDE an open the text code as shown below :

![](https://www.elecrow.com/wiki/images/thumb/2/24/Tb2d.jpg/400px-Tb2d.jpg)

/* 
This is a test sketch for the Adafruit assembled Motor Shield for Arduino v2
It won't work with v1.x motor shields! Only for the v2's with built in PWM
control

For use with the Adafruit Motor Shield v2 
---->	http://www.adafruit.com/products/1438
*/

#include <Wire.h>
#include <Adafruit_MotorShield.h>
#include "utility/Adafruit_MS_PWMServoDriver.h"

// Create the motor shield object with the default I2C address
Adafruit_MotorShield AFMS = Adafruit_MotorShield(); 
// Or, create it with a different I2C address (say for stacking)
// Adafruit_MotorShield AFMS = Adafruit_MotorShield(0x61); 

// Select which 'port' M1, M2, M3 or M4. In this case, M1
Adafruit_DCMotor *myMotor = AFMS.getMotor(2);
// You can also make another motor on port M2
//Adafruit_DCMotor *myOtherMotor = AFMS.getMotor(2);

void setup() {
  Serial.begin(9600);           // set up Serial library at 9600 bps
  Serial.println("Adafruit Motorshield v2 - DC Motor test!");

  AFMS.begin();  // create with the default frequency 1.6KHz
  //AFMS.begin(1000);  // OR with a different frequency, say 1KHz
  
  // Set the speed to start, from 0 (off) to 255 (max speed)
  myMotor->setSpeed(150);
  myMotor->run(FORWARD);
  // turn on motor
  myMotor->run(RELEASE);
}

void loop() {
  uint8_t i;
  
  Serial.print("tick");

  myMotor->run(FORWARD);
  for (i=0; i<255; i++) {
    myMotor->setSpeed(i);  
    delay(10);
  }
  for (i=255; i!=0; i--) {
    myMotor->setSpeed(i);  
    delay(10);
  }
  
  Serial.print("tock");

  myMotor->run(BACKWARD);
  for (i=0; i<255; i++) {
    myMotor->setSpeed(i);  
    delay(10);
  }
  for (i=255; i!=0; i--) {
    myMotor->setSpeed(i);  
    delay(10);
  }

  Serial.print("tech");
  myMotor->run(RELEASE);
  delay(1000);
}

3. The IIC address is not fixed, if all the jump cap not connect, modify the program in a program: shown in the following figure in the brackets: 0x60:

![](https://www.elecrow.com/wiki/images/thumb/c/ce/Tb212.jpg/400px-Tb212.jpg)

![](https://www.elecrow.com/wiki/images/thumb/9/90/Tb542.jpg/400px-Tb542.jpg)

4. After successfully upload the code,Please observe the motor，you will see the motor to accelerate the positive transmission, and then slow down, followed by the reverse speed of rotation, and then slow down, repeated cycles.now you can fun to the DC driver part.

Servo Motor

The 9G servo is connected the Steper2 port, download the code “servo” to Arduino ,you will see the servo do a forward rotation and reverse rotation repeatedly.

![](https://www.elecrow.com/wiki/images/thumb/5/55/Tb5646.jpg/400px-Tb5646.jpg)

#include <Servo.h> 
 
Servo myservo;  // create servo object to control a servo 
                // a maximum of eight servo objects can be created 
 
int pos = 0;    // variable to store the servo position 
 
void setup() 
{ 
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object 
} 
 
 
void loop() 
{ 
  for(pos = 0; pos < 180; pos += 1)  // goes from 0 degrees to 180 degrees 
  {                                  // in steps of 1 degree 
    myservo.write(pos);              // tell servo to go to position in variable 'pos' 
    delay(15);                       // waits 15ms for the servo to reach the position 
  } 
  for(pos = 180; pos>=1; pos-=1)     // goes from 180 degrees to 0 degrees 
  {                                
    myservo.write(pos);              // tell servo to go to position in variable 'pos' 
    delay(15);                       // waits 15ms for the servo to reach the position 
  } 
} 


