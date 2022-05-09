# SUART Communication

## What is SUART Communication?

There are three types of communication that you can implement on Arduino: I2C, SPI, and UART. UART, which stands for Universal Asynchronous Reception and Transmission, is a simple serial communication protocol that allows the host (Arduino) to communicate with serial devices. UART supports bidirectional, asynchronous, and serial data transmission. It uses 2 data lines to communicate with each other which are: TX (Pin 1) and RX (Pin 0) [1].
* TX – Used for transmitting
* RX – Used for receiving
 
Built on UART communication, the SUART library is developed by Arduino to allow serial communication on other digital pins of the Arduino, using software to replicate the functionality (hence the name "SoftwareSerial"). For more information about the library, please refer to this [link](https://www.arduino.cc/en/Reference/softwareSerial).

### Hardware - Schematics

To enable SUART communication, we also need to connect the D2 and D3 of the two Arduinos. Also, to make sure that they share the same ground, we connect two GND pins of them together. 

<img align="right" width="500" height="230" src="https://github.com/ninomcgowan/StompBox3000/blob/742d318e9a3abbb00774d29b702d40d262c35dbf/Images/SUART-Communication.PNG">

&emsp; <b>Table 2 - SUART Communication

|     Arduino 1 |    Arduino 2  |
| ------------- | ------------- |
|      D2       |       D3      |
|      D3       |       D2      |
|      GND      |       GND     |

<br/><br/>

## Software - Coding

It's very easy to implement SUART communication. We need to implement them in both Arduinos, which are [multiEffect](https://github.com/ninomcgowan/StompBox3000/tree/main/multiEffects) and [slave](https://github.com/ninomcgowan/StompBox3000/tree/main/slave) files. First, we need to include the library for both files.

```
#include<SoftwareSerial.h>
```
Then in the [slave](https://github.com/ninomcgowan/StompBox3000/tree/main/slave) file, we declare the transmitting and receiving pins, which are D2 and D3. 

```
SoftwareSerial  SUART(2, 3); //SRX of UNO = 2, STX of UNO = 3
```
Next, for both, we start the communication in the setup section. 

```
SUART.begin(9600);
```
In [slave](https://github.com/ninomcgowan/StompBox3000/tree/main/slave), to read the transmitted data, we check if there is data transmitted and then read it.
```
while (!SUART.available()) {}
byte b1 = SUART.read();
```
From the transmitter side, it's simply a write function to send the data. 
```
SUART.write(data)
```
Note: since the communication sends the data byte by bytes, we need to do some "conversion" to send an integer. 
Basically, a byte is relevant to 256. So, we split the number into two parts, the division result and the remainder.
```
SUART.write(number / 256);
SUART.write(number % 256);
```
Then, from the receiver, we reverse the process to have the actual number back. Below is the piece of code from the [slave](https://github.com/ninomcgowan/StompBox3000/tree/main/slave).
```
byte b1 = SUART.read();
byte b2 = SUART.read();
val = b1*256  + b2;
```



# OLED Display

## What is OLED Display?

<p align="center">
<img width="700" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/OLED.jpeg">

<p align="center">
<b> Image 1 - OLED display

OLED (Organic Light-Emitting Diode) Display is an alternative to the LCD display. If you have worked with LCD display before, we may have known that LCD display requires a lot of connections, which is so bothersome. OLED Display is so much better to use, and we are going to use the left one showed in image 1. 

If you are into how the OLED display works, please refer to this [link](https://www.explainthatstuff.com/how-oleds-and-leps-work.html). For now, we will move on to use it in our project.

## How to interface it with Arduino

### Description

In this project, we use the OLED display to display the current effect that is played. Due to the limitation in memory of the Arduino, we use another Arduino to extend the memory, and SUART communication is used to connect the two Arduinos. 

### Hardware - Schematics

The figure below shows you how to connect the OLED display to the Arduino.

<img align="right" width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/3461d7f15cdd8bc90e157fdbc8022a721c957da2/Images/oled.png">

&emsp; <b>Table 2 - Interface OLED

|     Parts     |     Ports     |
| ------------- | ------------- |
| OLED SDA      |   Analog A4   |
| OLED SCL      |   Analog A5   |
| OLED VCC      |     5V        |
| OLED GND      |     GND       |

<br/><br/>

## Software - Coding

Firstly, we need to install the correct library for the OLED. For the OLED I bought, I used U8glib.h library. Some OLEDs from Adafruit use the Adafruit library, so double-check what you need by looking at the part you bought.
```
#include "U8glib.h"
```
It's pretty simple to use the OLED. Follow this syntax to set the display
```
  u8g.firstPage();
  do
  {
    // print something in here
  } while (u8g.nextPage());
```
In this project, we use u8g.drawBitmapP() function to draw what we want to show. Please refer to this [link](https://miliohm.com/how-to-draw-or-print-bitmap-to-oled-display-arduino/) to see the steps of drawing images on the OLED. Basically, you need to create the BMP files, and I use paint software on Microsoft to create them. Then, LCD Assistant is used to generate the bit array. Finally, in the code, we draw them as follows: 

```
u8g.drawBitmapP( 0, 0, 16, 64, echo); // echo is the name of the array I generated
```

