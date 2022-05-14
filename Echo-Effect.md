## What is Echo Effect?

In audio signal processing and acoustics, an echo is a reflection of sound that arrives at the listener with a delay after the direct sound. The definition is clear enough that shows the logics of how to implement it in coding. Indeed, to create the echo effect, the signal is saved and played cycles later while the signal itself is continuously playing. However, it's very hard to play two samples at the same time. What we actually do here is mixing the original sound with the echo. Let's move on to later section to know more details about it and see how we actually implement it in coding.

## How to Implement the Echo Effect

First, we will need to read the input signal, which is the analog signal, and convert to the digital signal as follows:

```
 signal = AudioHacker.readADC();
```
Then we'll write the signal into the memory. Here, we are using SRAM chip 1 as follows. Note that writeBuf is a buffer to keep track of what to store in the memory.
```
AudioHacker.writeSRAMPacked(1, address, writeBuf, signal);
```

To mix two signals, we will categorize the signals into two groups: the even cycles and odd cycles. In even cycle, we will play the original sound by setting the output signal to the original signal as follows:
```
 writeBuf = signal;
```
In odd cycle, we set the output signal 


When all is set, we will play the output signal by calling the function as follows:
```
AudioHacker.writeDAC(playbackBuf);
```
## Video Demonstration

Here is the [Youtube link](https://youtu.be/yD9j0BP6wDw?t=9) to see how the echo sounds.

<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/baebd29c1fd2841d27315f12e4b602a03e780487/Images/echo.gif">

