# Lab #5 Data logging with Rpi and Arduino
Shanshan Zhang(sz438)  
Collaborated with: Lannie Miao(ym232) Yating Zhan(yz2237) & Betty Chou(fc332)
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
[Code here.](https://github.com/shanshanZ417/IDDassignment/blob/master/accelerometer.ino)

***

## Part D. Logging values to the EEPROM and reading them back
### 1. Design your logger
**a. Turn in a copy of your final state diagram.**
![](https://github.com/shanshanZ417/IDDassignment/blob/master/stateDiagram.jpeg)
### 4. Create your data logger!
**a. Use the lab camera or your own camera/cell phone to record and upload a short demo video of your logger in action.**  
https://www.youtube.com/watch?v=W4r0hmkwzEA&feature=youtu.be




