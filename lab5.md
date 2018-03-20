# Lab #5
## Part A. Writing to the Serial Monitor
**a. Based on the readings from the serial monitor, what is the range of the analog values being read?**
From 0-1023
**b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have**
10 bits

***
## Part B. Voltage Varying Sensors
### 1. IR Distance Sensor
**a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?** 
Based on the data sheet, the analog output voltage of IR distance sensor should range from 0 to 3.2v within 10cm and then decrease along the distance changes. From our observation, the number start from 100 to 900(0 to 5v) within 10cm and then decrease along the distance changes. The peak value is different from the data sheet. But the trend does match up with the given data sheet.
### 2. Accelerometer
**a. Include your accelerometer read-out code in your write-up.**
/*
  ADXL3xx

  Reads an Analog Devices ADXL3xx accelerometer and communicates the
  acceleration to the computer. The pins used are designed to be easily
  compatible with the breakout boards from SparkFun, available from:
  http://www.sparkfun.com/commerce/categories.php?c=80

  The circuit:
  - analog 0: accelerometer self test
  - analog 1: z-axis
  - analog 2: y-axis
  - analog 3: x-axis
  - analog 4: ground
  - analog 5: vcc

  created 2 Jul 2008
  by David A. Mellis
  modified 30 Aug 2011
  by Tom Igoe

  This example code is in the public domain.

  http://www.arduino.cc/en/Tutorial/ADXL3xx
*/
// include the library code:
#include <LiquidCrystal.h>

// these constants describe the pins. They won't change:
const int groundpin = 18;             // analog input pin 4 -- ground
const int powerpin = 19;              // analog input pin 5 -- voltage
const int xpin = A3;                  // x-axis of the accelerometer
const int ypin = A2;                  // y-axis
const int zpin = A1;                  // z-axis (only on 3-axis models)

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);


void setup() {
  // initialize the serial communications:
  Serial.begin(9600);
  lcd.begin(16, 3);

  // Provide ground and power by using the analog inputs as normal digital pins.
  // This makes it possible to directly connect the breakout board to the
  // Arduino. If you use the normal 5V and GND pins on the Arduino,
  // you can remove these lines.
  pinMode(groundpin, OUTPUT);
  pinMode(powerpin, OUTPUT);
  digitalWrite(groundpin, LOW);
  digitalWrite(powerpin, HIGH);
}

void loop() {
  // print the sensor values:
  Serial.print(analogRead(xpin));
  lcd.setCursor(0,0);
  lcd.print(String("x: ") + analogRead(xpin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(ypin));
  lcd.setCursor(0,1);
  lcd.print(String("y: ") + analogRead(ypin));
  // print a tab between values:
  Serial.print("\t");
  Serial.print(analogRead(zpin));
  Serial.println();
  lcd.setCursor(8,1);
  lcd.print(String("z: ") + analogRead(zpin));
  // delay before next reading:
  delay(100);
}

***

## Part D. Logging values to the EEPROM and reading them back
### 1. Design your logger
**a. Turn in a copy of your final state diagram.**

### 4. Create your data logger!
**a. Use the lab camera or your own camera/cell phone to record and upload a short demo video of your logger in action.**
https://www.youtube.com/watch?v=W4r0hmkwzEA&feature=youtu.be





