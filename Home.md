# Lab #4 MAKE A DIGITAL TIMER!  
Shanshan Zhang(sz438)

## Part A. Revisiting Blink
### 1.Blinking LEDs with Arduino
**a.What line(s) of code do you need to change to make the LED blink (like, at all)?**

pinMode(9, OUTPUT);  
digitalWrite(9, HIGH);   
digitalWrite(9, LOW);  

**b. What line(s) of code do you need to change to change the rate of blinking?**  
delay(1000);    
you can change the 1000 to any millisecond you want for the rate of blinking.

**c. What circuit element would you want to add to protect the board and external LED?**  
Resistor

### 2. Digitally toggle LEDs on and off using the Arduino
**a.Which lines do you need to modify to correspond with your button and LED pins?**  
const int ledPin =  9;

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**  
I used the alternative circuit so there is no need to change the code.

// constants won't change. They're used here to set pin numbers:  
const int buttonPin = 2;     // the number of the pushbutton pin   
const int ledPin = 9;      // the number of the LED pin  

// variables will change:  
int buttonState = 0;         // variable for reading the pushbutton status  
  
void setup() {  
// initialize the LED pin as an output:
   pinMode(ledPin, OUTPUT);  
// initialize the pushbutton pin as an input:  
   pinMode(buttonPin, INPUT);  
}  
  
void loop() {  
// read the state of the pushbutton value:  
   buttonState = digitalRead(buttonPin);
  
// check if the pushbutton is pressed. If it is, the buttonState is HIGH:  
   if (buttonState == HIGH) {  
   // turn LED on:  
    digitalWrite(ledPin, HIGH);  
   } else {  
   // turn LED off:  
   digitalWrite(ledPin, LOW);  
  }  
}


### 3. Fading LEDs on and off using Arduino
**a.Which line(s) of code do you need to modify to correspond with your LED pin?**  
I do not need to change the line of code since the ledPin already setup to 9 in the example code, which is corresponded with my circuit. 

**b.How would you change the rate of fading?**  
fadeValue += 5 and fadeValue -= 5  
I can change the 5 to other value so that I can change the fad in and fad out increments accordingly, which leads to the change of rate.  	


***


## Part B. Advanced Inputs
### 1. Potentiometer
**a. Post a copy of your new code in your lab write-up.**  
int sensorPin = A0;    // select the input pin for the potentiometer  
int ledPin = 9;      // select the pin for the LED  
int sensorValue = 0;  // variable to store the value coming from the sensor  

void setup() {  
// declare the ledPin as an OUTPUT:  
  pinMode(ledPin, OUTPUT);  
}  
  void loop() {  
  // read the value from the sensor:  
  sensorValue = analogRead(sensorPin);  
  // turn the ledPin on  
  digitalWrite(ledPin, HIGH);  
  // stop the program for <sensorValue> milliseconds:  
  delay(sensorValue);  
  // turn the ledPin off:  
  digitalWrite(ledPin, LOW);  
  // stop the program for for <sensorValue> milliseconds:  
  delay(sensorValue);  
}

### 2. Force Sensitive Sensor
**a.What resistance values do you see from your force sensor**  
Value range from 0 to 1023

**b. What kind of relationship does the resistance have as a function of the force applied?**  
According to the plot given by Force Sensing Resistor Integration Guide, the relationship between resistance and the applied force should be nearly linear after the force is larger than 50g. Or we can say it is not really linear, it is log relationship.  

**c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?**  
The value of FSR change from 0 to 1023. However, the maximum value of LED is 255. In order to get the full range of output voltages from the LED, we need to control the light of LED by the sensorValue/4 where sensorValue is the value read from FSR.
digitalWrite(ledPin, sensorValue/4);


***


## Part C. Writing to the LCD
**a.What voltage level do you need to power your display? b. What voltage level do you need to power the display backlight?**  
3v/3.3v, since the Metro mini only has 3v pin, we use 3v to power the display backlight.

**b. What was one mistake you made when wiring up the display? How did you fix it?**  
I wrongly connect the LCD board with the pin in reverse order(16 to 1) instead of 1 to 16. The LCD cannot display the message in the right way(no words, just random weird pattern). So I re-wire up the LCD using the provided schematic. This time it work.

**c. What line of code do you need to change to make it flash your name instead of "Hello World”?**  
change the print out line in setup() method from lcd.print(“hello, world!”); to lcd.print(“Shanshan Zhang”);

**d. Include a copy of your Lowly Multimeter code in your lab write-up.**  
// include the library code:  
#include <LiquidCrystal.h>  
  
int sensorPin = A0;    // select the input pin for the potentiometer  
int sensorValue = 0;  // variable to store the value coming from the sensor  
// initialize the library by associating any needed LCD interface pin  
// with the arduino pin number it is connected to  
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;  
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);  
  
void setup() {  
  // set up the LCD's number of columns and rows:  
  lcd.begin(16, 2);  
}  
void loop() {  
  // read the value from the sensor:  
  sensorValue = analogRead(sensorPin);  
  // set the cursor to column 0, line 1  
  // (note: line 1 is the second row, since counting begins with 0):  
  lcd.setCursor(0, 1);  
  // print the number of seconds since reset:  
  lcd.print(sensorValue);  
  }

**e. Include a copy of your FSR thumb wrestling code in your lab write-up.**  
// include the library code:  
#include <LiquidCrystal.h>  
  
int sensorPin1 = A0;    // select the input pin for the potentiometer  
int sensorPin2 = A1;  
int sensorValue1 = 0;  // variable to store the value coming from the sensor  
int sensorValue2 = 0;   
// initialize the library by associating any needed LCD interface pin  
// with the arduino pin number it is connected to  
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;  
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);  
  
void setup() {  
  // set up the LCD's number of columns and rows:  
  lcd.begin(16, 2);  
}  
  
void loop() {  
  // read the value from the sensor:  
  sensorValue1 = analogRead(sensorPin1);  
  sensorValue2 = analogRead(sensorPin2);  
  // set the cursor to column 0, line 1  
  // (note: line 1 is the second row, since counting begins with 0):  
  lcd.setCursor(0, 1);  
  // print the number of seconds since reset:  
  if (sensorValue1 > sensorValue2) {  
    lcd.print(snesorValue1);  
    lcd.print("A squeezs harder!");  
  } else {  
    lcd.print(snesorValue2);  
    lcd.print("B squeezs harder!");  
  }  
}


***

## Part D. Timer  
Here, I basically use the FSR as the input devices to control the timer. 	When the force read from FSR is larger than 250g, the timer will automatically begin count down(from 20s). The left time will be displayed in the LCD. When time’s up, the “Time’s up” message will be displayed in the LCD.  
