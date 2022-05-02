# Arduino Shield Board
## What is it?

The Arduino shield we purchased allows you to perform real-time digital signal processing by recording audio samples into memory and playing them back. Stemming from this we manipulated the audio to build effects and synthesize entirely new sounds. This was all done in the Arduino IDE.

High quality 12-bit ADC and 12-bit DAC. Realtime ADC sampling and output to DAC at 44.1 kHz.
256K SRAM for recording/playback of audio samples. No SD card is needed! High-speed SRAM allows fast access to audio data for realtime processing and mixing.
Record about 9 seconds of high quality audio at 22 kHz with 12-bit resolution to SRAM. Much longer samples can be recorded at lower frequency and/or resolution. See memory capacity below.

## Features

### 3.5mm Jacks
 - The stereo input is converted to mono, and the output is always mono. Solder pads are provided for input and output in case you want to use different types of connectors.

### Bypass Switch 
 - allows you to hear the input signal (after it has been converted to mono) on the output. This switch allows you to compare the original signal with the processed output of the Audio Hacker.

### Preamp Gain 
 - allows you to amplify weak input signals. For inputs from an MP3 music player (e.g. iPod) or computer, this potentiometer should be set to its lowest level (no gain).

### Mute/Unmute Button

### Output Volume

### Memory Capacity 
 - The Audio Hacker has 256K of serial SRAM to store audio samples. You can store multiple samples if you divide the memory into banks or chunks, but there is an upper bound on the total amount of audio that can be recorded.

The amount of audio that can be stored depends upon the sample rate and the bit resolution. Both of these affect the quality of the audio. Higher quality means less capacity. If lower-quality audio is sufficient for your project, you can store much longer samples.

## Integrated Circuit Breakdown

TS922IN or TLV2462 opamp IC - 

MCP3201 ADC IC - 

MCP4921 DAC IC - 

23LCV1024 SRAM IC (x2) - 

## Schematic & Board Design
![image](https://user-images.githubusercontent.com/98726670/166178839-2e7834a7-d743-4733-849e-130164fba99e.png)

![image](https://user-images.githubusercontent.com/98726670/166178568-c6d609c6-92ff-4ab8-a8f3-3b541c71427b.png)
