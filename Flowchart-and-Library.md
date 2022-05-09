## Flowchart

In this section, we will give you an overview of how to use the system. Image 1 summarizes what we had in this project.

<p align = "center">
<img src = "https://github.com/ninomcgowan/StompBox3000/blob/57aab992bf406eac0b987770be3b5569e0d44b6c/OVerview-Diagram.png" width="500">
</p>
<p align = "center">
<b>Image 1 - Overview Diagram
</p>

Basically, two buttons are used to select different effects. Those two buttons are already on the shield board, which were described in [Hardware page](https://github.com/ninomcgowan/StompBox3000/wiki/Alternative-Option) already. Those effects are displayed on the OLED which allows the users to know which effect is playing.

<p align = "center">
<img src = "https://github.com/ninomcgowan/StompBox3000/blob/364c353ed4a5368f9def7f5e9d862ea60036a3d9/Images/two-button-function.gif">

The rightmost button is used to move forward, and the left one is used to move backward. There are six effects in total, which will be described in detail in the next sections:
* [Echo Effect](https://github.com/ninomcgowan/StompBox3000/wiki/Echo-Effect) - A short sample is recorded and played after the original sound with some delay time. 
* [Low Pitch Effect](https://github.com/ninomcgowan/StompBox3000/wiki/Low-Pitch-Effect) - Plays the sound in a lower tone.
* [Reverse Effect](https://github.com/ninomcgowan/StompBox3000/wiki/Reverse) - Basically stores 3 seconds of the audio sample and plays it in reverse.
* [Filter Effect](https://github.com/ninomcgowan/StompBox3000/wiki/Filter-Effect) - This includes low pass, bandpass, and high pass filters.

## Library

One amazing thing about this board is that it comes with a [library](https://github.com/ninomcgowan/StompBox3000/tree/main/audio-hacker-master) which allows us to use the shield much easier. Let me introduce you to some important functions in the library.

From the description of the [shield](https://github.com/ninomcgowan/StompBox3000/wiki/Alternative-Option), we all know that the shield has two SRAMs on it. To write to the SRAMs, these are the functions that we use to utilize the memory. 
```
void writeSRAM(byte chipNumber, long address, byte data);
void writeSRAM(byte chipNumber, long address, byte *buf, int len);
void writeSRAM(byte chipNumber, long address, unsigned int data);
```
Remember we have two SRAMs, so one of them will have 0 for the chipNumber argument here and 1 for the other one. You can select which SRAMs to write to with this argument. Then it takes the address that you want to write to the chip. Also, you can write to it a byte, a buffer, or an integer up to your demand. 

Similarly, you can read the SRAMs with similar functions. One is used to read a byte, and the other is used to read a buffer of data.
```
byte readSRAM(byte chipNumber, long address);
void readSRAM(byte chipNumber, long address, byte *buf, int len);
```
Another two important functions are to read and to convert the signal from analog to digital back and forward. 
```
unsigned int readADC();
void writeDAC(unsigned int signal);
```



