## What is Echo Effect?

In audio signal processing and acoustics, an echo is a reflection of sound that arrives at the listener with a delay after the direct sound. The definition is clear enough that shows the logics of how to implement it in coding. Indeed, to create the echo effect, the signal is saved and played cycles later while the signal itself is continuously playing. However, it's very hard to play two samples at the same time. What we actually do here is mixing the original sound with the echo. Let's move on to later section to know more details about it and see how we actually implement it in coding.

## How to Implement the Echo Effect

In principle the way we made the filter was by always recording the input we receive through the headphone jack and playing both the audio that would just pass through the Arduino along with the few previous seconds of audio that was always being recorded. Let's go through certain parts of the code to demystify this. 
```
echoDelay = analogRead(0) * 30;
```

echoDelay is number of memory slots back into the past to read for the echo. It must always be a factor of 3 since 2 samples (the minimum amount of sound that can be stored) require at least 3-bytes of SRAM data.

### Reading the signal
```
if (evenCycle) {
    long echoAddress = address - echoDelay;
    if (echoAddress < 0) {
      echoAddress += MAX_ADDR;
    }
    AudioHacker.readSRAMPacked(0, echoAddress, readBuf);
    if ((!echoWrapped) && (echoAddress > address)) {
      // avoid reading from unwritten memory
      echo = 2048;
      readBuf[1] = 2048;
    } else {
      echo = readBuf[0];
    }
  } else {
    echo = readBuf[1];
  }
  if (echoDelay == 0) {
    echo = 2048;
  }
```
Since audio has 2 samples, the actual calculation of address and what to store in the echo itself is done only on even cycles of the CPU. Given the speed at which the Arduino operates, it is more than enough to feel instantaneous. The starting address of the echo is determined by subtracting the current address of the signal and subtracting it by the amount of echo we defined to want. Since an address cannot be zero, it is added by the constant MAX address to ensure it always is positive. After that, we read the audio in the following line and store it in readBuf. The readSRAMPacked function is used to read the digitized signal set at a given address in this case the echoAddress. After that, we ensure that the data being read is indeed not empty and dummy values (in this case 2048 since that is our sampling rate) are fed to the variables to ensure that they work. 

### Writing the signal
```
if (evenCycle) {
    writeBuf = signal;
  } else {
    AudioHacker.writeSRAMPacked(0, address, writeBuf, signal);
    address += 3;
    if (address > MAX_ADDR) {
      address = 0;
      echoWrapped = true;
    }
  }
```

This part is more straight forward. During even cycles, we set the writeBuff to equal the signal we take from the ADC. In odd cycles, we store it on the SRAM modules using the writeSRAMPacked function. You will notice that we increment the address by 3. As previously explained, this is due to the fact that 3 is the minimum number of memory address that we can write to and to seek the next sample would mean incrementing by three. If address exceeds the max, we set it back to 0 and set the echoWrapped flag to true so that it is dealt with appropriately in the read part of the program. 

### Adding the echo to the original signal
```
mix = signal-2048;
  echo = echo >> 1; // attenuate echo
  mix += (echo - 1024); // since we are dividing echo by 2, decrement by 1024
  if (mix < -2048) {
    mix = -2048;
  } else {
    if (mix > 2047) {
      mix = 2047;
    }
  }
  playbackBuf = mix + 2048;
```

After reading and writing the audio to the SRAM, we then create a variable mix used to temporarily store the addition of the regular signal and the echo. We decrement signal by 2048 to make room for the echo on the mix. We then attenuate the echo signal as well to ensure it matches the other audio that is playing. We also set the bounds for mix which for our device falls between -2048 and 2047. After all of the signals are added in a way that makes sense (namely within bounds), 2048 is added back into to mix which is set to playbackBuf which is the variable that is ultimately sent out of the ADC and is our final signal.

First, we will need to read the input signal, which is the analog signal, and convert to the digital signal as follows:

```
 signal = AudioHacker.readADC();
```
Then we'll write the signal into the memory. Here, we are using SRAM chip 1 as follows. Note that writeBuf is a buffer to keep track of what to store in the memory. The address is used to specify the starting index of the location where we write data. the 1 is just a measure to ensure that write is enabled.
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

