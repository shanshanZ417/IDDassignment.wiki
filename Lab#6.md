# Lab #6 Make an Etch-a-Sketch!   
Shanshan Zhang(sz438)  
Collaborated with: Yating Zhan(yz2237) & Lannie Miao(ym232)  
## Part A. Node Canvas 
**1. Where in this code does the drawing occur?**  
In client.js file. In "socket.on('new-pos', function(newPosition)" section, the drawing occur within the container. 

**2. What are the inputs to the drawing function?**  
The inputs is the position(x and y) passed by Arduino.

**3. How can the screen be cleared?**    
The socket(server.js) listens to the data sending from Arduino serial. If the 'rst' string call reset, server will send 'reset' message to client end to clean the container. 

## Part B. Etch a Sketch    
**1. Describe which sensors you are using as inputs and why.**  
Two potentiometers and one FSR. Two potentiometers are used to read analog data as the x and y position,  respectively. And FSR works like the eraser. 

**2. In what format does the server expect the X & Y values from the Arduino?**   
String. Format like “x,y”.  

**3. What else does the Arduino need to do? The sensorCode folder has an almost working example.**  
Arduino need to read the analog data from potentiometer(A0 and A1) and FSR(A2). And send it through serial to server side.  

**4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?**  
Height and width of the screen(webpages). In client code. Since only client know the real time size of the screen.  

**5. How often do you need to be sending data from the Arduino?**  
When the x or y position make changes.  

**6. Include a copy of the Arduino code, and a copy of your Server and client side code.**  
[Arduino code.](https://github.com/shanshanZ417/etch-a-sketch/blob/master/sensorCode/sensorCode.ino)   
[Server code.](https://github.com/shanshanZ417/etch-a-sketch/blob/master/server.js)  
[Client code.](https://github.com/shanshanZ417/etch-a-sketch/blob/master/public/client.js)  

## Part C. Make it yours  
**Description**  
We use two potentiometers as the position input for x(A0) and y(A1) axis, respectively. Arduino will keep reading analog data from A0, A1 and A2. Once the position(x or y) make changes, Arduino will send serial with the new position and a line will be draw based on the given position. Once FSR(A2)'s value reach 20g, the Arduino will send "reset" message to erase the container. 
There are main there additional feature. Users can use the dropdown list to change the colour, thickness and style of the stroke.  
* Colour: black as the default settings. Options including red, green and blue.   
* Thickness: 3 as the default settings. Options including 7, 15 and 20.  
* Style: line as the default settings. Options including half circle and circle.   

[Video](https://www.youtube.com/watch?v=xL8kopkvZaw&feature=youtu.be)