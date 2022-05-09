# Arduino Shield Board
## What is it?

The Arduino shield we purchased allows you to perform real-time digital signal processing by recording audio samples into memory and playing them back. Stemming from this we manipulated the audio to build effects and synthesize entirely new sounds. This was all done in the Arduino IDE. Figure 1 shows how the shield looks like, and you definitely buy one for yourself following this [link](https://nootropicdesign.com/audio-hacker/).

<p align = "center">
<img src = "https://github.com/ninomcgowan/StompBox3000/blob/b5ca181274722d35a683592328607650e1d3bd10/Images/audioHacker-assembled.png" width="500">
</p>
<p align = "center">
<b>Figure 1 - Overview of the Shield
</p>

High quality 12-bit ADC and 12-bit DAC. Realtime ADC sampling and output to DAC at 44.1 kHz.
256K SRAM for recording/playback of audio samples. No SD card is needed! High-speed SRAM allows fast access to audio data for realtime processing and mixing.
Record about 9 seconds of high quality audio at 22 kHz with 12-bit resolution to SRAM. Much longer samples can be recorded at lower frequency and/or resolution. See memory capacity below.

## Features

### [3.5mm Jacks](https://www.cuidevices.com/product/resource/sj2-3581x-smt.pdf)

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167283895-a4393215-edd5-4825-a29b-d5a2878ed6ed.png">

 - The stereo input is converted to mono, and the output is always mono. Solder pads are provided for input and output in case you want to use different types of connectors.
<br/>

### [Bypass Switch ](https://www.nkkswitches.com/pdf/MSnonilluminated.pdf)

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167283916-529271f8-ede8-4d29-a41a-38cfcae9dfff.png">

 - allows you to hear the input signal (after it has been converted to mono) on the output. This switch allows you to compare the original signal with the processed output of the Audio Hacker.
<br/>

### [Preamp Gain](https://www.piher.net/pdf/PS6_PSx6.pdf)

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167284009-3b4ebb38-2b70-423c-b977-586bf153ea5a.png">

 - allows you to amplify weak input signals.
<br/><br/>


### [Output Volume](https://www.digikey.com/en/products/result?s=N4IgTCBcDaIIwAYAEBrA9gCwLZIIYFcATASzSQAc0AXEAXQF8g)

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167284054-e42b1461-2cfe-49dd-a0af-4fd020cc40ab.png">

 - allows you to amplify weak output signals.
<br/><br/>


## Memory Capacity 

The Audio Hacker has 256K of serial SRAM to store audio samples. You can store multiple samples if you divide the memory into banks or chunks, but there is an upper bound on the total amount of audio that can be recorded. The amount of audio that can be stored depends upon the sample rate and the bit resolution. Both of these affect the quality of the audio. Higher quality means less capacity.

## Integrated Circuit Breakdown

### [MCP3201 ADC IC](https://ww1.microchip.com/downloads/en/DeviceDoc/21290F.pdf)

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167284160-a40e3888-8602-4f2e-9572-fa77273a5bfc.png">

- The Microchip Technology Inc. MCP3201 device is a successive approximation 12-bit Analog-to-Digital (A/D) Converter with on-board sample and holds circuitry.  Communication with the device is done using a simple serial interface compatible with the SPI protocol. The device is capable of sample rates of up to 100 ksps at a clock rate of 1.6 MHz.

### [MCP4921 DAC IC](https://ww1.microchip.com/downloads/en/DeviceDoc/22248a.pdf) 

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167284139-16c3e293-6a74-430a-9de2-9603d4fd719a.png">

- single-channel 8-bit, 10-bit, and 12-bit buffered voltage output Digital-to-Analog Converters (DACs), respectively. The devices operate from a single 2.7V to 5.5V supply with an SPI-compatible Serial Peripheral Interface. The devices include double-buffered registers, allowing synchronous updates of the DAC output using the LDAC pin.

### [23LCV1024 SRAM IC](https://ww1.microchip.com/downloads/en/DeviceDoc/25156A.pdf) (x2) 

<img align="right" width="200" height="100" src="https://user-images.githubusercontent.com/98726670/167284082-b1d940ae-05c9-4e64-a661-e8ab2c670c55.png">

- 1 Mbit Serial SRAM device. The memory is accessed via a simple Serial Peripheral Interface (SPI) compatible serial bus. The bus signals required are a clock input (SCK) plus separate data in (SI) and data out (SO) lines. Access to the device is controlled through a Chip Select (CS) input. This device also supports unlimited reads and writes to the memory array, and supports data backup via an external battery/coin cell connected to pin 7.

## Schematic & Board Design

<img align="right" width="400" height="300" src="https://user-images.githubusercontent.com/98726670/166178568-c6d609c6-92ff-4ab8-a8f3-3b541c71427b.png">

<img width="400" height="300" src="https://user-images.githubusercontent.com/98726670/166178839-2e7834a7-d743-4733-849e-130164fba99e.png">

The schematic on the left above shows how the components on the board are connected while the model on the right above shows how the schematic looks in the real PCB layout. This was rendered in Altium designer.

