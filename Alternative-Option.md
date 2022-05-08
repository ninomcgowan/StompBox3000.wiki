# Arduino Shield Board
## What is it?

The Arduino shield we purchased allows you to perform real-time digital signal processing by recording audio samples into memory and playing them back. Stemming from this we manipulated the audio to build effects and synthesize entirely new sounds. This was all done in the Arduino IDE.

High quality 12-bit ADC and 12-bit DAC. Realtime ADC sampling and output to DAC at 44.1 kHz.
256K SRAM for recording/playback of audio samples. No SD card is needed! High-speed SRAM allows fast access to audio data for realtime processing and mixing.
Record about 9 seconds of high quality audio at 22 kHz with 12-bit resolution to SRAM. Much longer samples can be recorded at lower frequency and/or resolution. See memory capacity below.

## Features

### 3.5mm Jacks
 - The stereo input is converted to mono, and the output is always mono. Solder pads are provided for input and output in case you want to use different types of connectors.

![image](https://user-images.githubusercontent.com/98726670/167283895-a4393215-edd5-4825-a29b-d5a2878ed6ed.png)

### Bypass Switch 
 - allows you to hear the input signal (after it has been converted to mono) on the output. This switch allows you to compare the original signal with the processed output of the Audio Hacker.


![image](https://user-images.githubusercontent.com/98726670/167283916-529271f8-ede8-4d29-a41a-38cfcae9dfff.png)

### Preamp Gain 
 - allows you to amplify weak input signals. For inputs from an MP3 music player (e.g. iPod) or computer, this potentiometer should be set to its lowest level (no gain).

### Mute/Unmute Button

### Output Volume

### Memory Capacity 
 - The Audio Hacker has 256K of serial SRAM to store audio samples. You can store multiple samples if you divide the memory into banks or chunks, but there is an upper bound on the total amount of audio that can be recorded. The amount of audio that can be stored depends upon the sample rate and the bit resolution. Both of these affect the quality of the audio. Higher quality means less capacity.

## Integrated Circuit Breakdown

### MCP3201 ADC IC 
- The Microchip Technology Inc. MCP3201 device is a successive approximation 12-bit Analog-to-Digital (A/D) Converter with on-board sample and holds circuitry.  Communication with the device is done using a simple serial interface compatible with the SPI protocol. The device is capable of sample rates of up to 100 ksps at a clock rate of 1.6 MHz.

### MCP4921 DAC IC 
- single-channel 8-bit, 10-bit, and 12-bit buffered voltage output Digital-to-Analog Converters (DACs), respectively. The devices operate from a single 2.7V to 5.5V supply with an SPI-compatible Serial Peripheral Interface. The devices include double-buffered registers, allowing synchronous updates of the DAC output using the LDAC pin.

### 23LCV1024 SRAM IC (x2) 
- 1 Mbit Serial SRAM device. The memory is accessed via a simple Serial Peripheral Interface (SPI) compatible serial bus. The bus signals required are a clock input (SCK) plus separate data in (SI) and data out (SO) lines. Access to the device is controlled through a Chip Select (CS) input. This device also supports unlimited reads and writes to the memory array, and supports data backup via an external battery/coin cell connected to pin 7.

## Schematic & Board Design
![image](https://user-images.githubusercontent.com/98726670/166178839-2e7834a7-d743-4733-849e-130164fba99e.png)

![image](https://user-images.githubusercontent.com/98726670/166178568-c6d609c6-92ff-4ab8-a8f3-3b541c71427b.png)
