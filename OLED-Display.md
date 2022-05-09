## What is OLED Display?

<p align="center">
<img width="700" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/OLED.jpeg">

<p align="center">
<b> Image 1 - OLED display

OLED (Organic Light-Emitting Diode) Display is an alternative for the LCD display. If you have work with LCD display before, we may have known that LCD display requires a lot of connections, which is so bothersome. OLED Display is so much better to use, and we are going to use the left one showed in image 1. 

If you are into how the OLED display works, please refer to this [link](https://www.explainthatstuff.com/how-oleds-and-leps-work.html). For now, we will move on to use it in our project.

## What is SUART Communication?

There are three types of communication that you can implement on Arduino: I2C, SPI, and UART. UART, which stands for Universal Asynchronous Reception and Transmission, is a simple serial communication protocol that allows the host (Arduino) to communicate with serial devices. UART supports bidirectional, asynchronous, and serial data transmission. It uses 2 data lines to communicate with each other which are: TX (Pin 1) and RX (Pin 0) [1].
* TX – Used for transmitting
* RX – Used for receiving
 
They are connected between two devices (eg. USB on Arduino and computer)SUART stands for Soft Universal Asynchronous Receiver/Transmitter. It is a hardware device (or circuit) used for serial communication between two devices.

https://www.arduino.cc/en/Reference/softwareSerial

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
In addition to that, to enable SUART communication, we also need to connect D2 and D3 of the two Arduinos. Also, to make sure that they share the same ground, we connect two GND pins of them together. 

<img align="right" width="500" height="230" src="https://github.com/ninomcgowan/StompBox3000/blob/742d318e9a3abbb00774d29b702d40d262c35dbf/Images/SUART-Communication.PNG">

&emsp; <b>Table 2 - SUART Communication

|     Arduino 1 |    Arduino 2  |
| ------------- | ------------- |
|      D2       |       D3      |
|      D3       |       D2      |
|      GND      |       GND     |

<br/>

### Software - Coding
Once you set up your OLED with the Arduino shown the schematics section, you are ready to try this [testing code](https://github.com/ptyn7600/snake-game-tilting/blob/main/HelloWorld/HelloWorld.ino). It will print out "Hello World" to the screen, shown in Image 2 below. 

<p align="center">
<img width="600" height="500" src="https://github.com/ptyn7600/snake-game-tilting/blob/d679c64f318ea1b0a1182fe835c29d7803050e4f/Images/helloWorldOLED.jpg">

<p align="center">
<b> Image 2 - OLED display "Hello World"

If your OLED shows nothing, check your hardware setup again. Also, make sure you install the correct library for the OLED. For the OLED I bought, I used U8glib.h library. Some OLEDs from Adafruit use the Adafruit library, so double-check what you need by looking at the part you bought.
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
To set the font, simply use setFont(). In this game, we use two types of fonts:
```
// For big size font
u8g.setFont(u8g_font_gdr14r);
// For small size font
u8g.setFont(u8g_font_9x18);
```
To set the position to print:
```
u8g.setPrintPos(vertical, horrizontal);
```
To print something out:
```
u8g.print("Something here");
```
To draw a box:
```
u8g.drawBox(xLength, yLength, xStart, yStart);
```
To draw a frame of a box:
```
u8g.drawFrame(xLength, yLength, xStart, yStart);
```
That is all you need to know in the code to use the OLED display. In the last section, I will show you the code that we use frequently in the game.

## Using OLED Display in this Project