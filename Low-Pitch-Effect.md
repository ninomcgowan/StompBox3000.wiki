## What is Low Pitch Effect?
Low Pitch effect or as some of our team likes to call it, "The 8-bit video game effect" is meant to simulate the sound of an old SNES sound chip. Back in those days, sound could not be emulated using recordings or instruments and therefore sound was recorded in the form of samples which were then used to make the many iconic themes that we have heard. Our team always had a soft spot for these kinds of music and thus we made a filter that would turn any audio it receives into something akin to what you might hear from an SNES. 

## How to Implement the Low Pitch Effect

We are implementing the low pitch effect in real time using granular synthesis algorithm. Granular synthesis is rather complex, but it involves dividing the sample up into small fragments called “grains." When playing back a sample, if we want the pitch higher, we play the grain at a higher speed, but we play it over and over again until it takes the same amount of time as the grain played at original speed. Likewise, to lower pitch, we play each grain at a slower speed, but move onto the next grain sooner so that the overall sample has the same duration.

The code below shows how we implement that algorithm:
```
#define GRAINSIZE 512
byte counterMod = 2;
```
Grainsize is used to partially distort the signal and to give it the 80s synth aesthetic the SNES was known for. Counter mod is used to regulate how much of the signal we want to modulate to sound like an 8-bit system. 2 is the sweet spot as anything more makes it sound unrecognisable and anything less barely has any effect.
```
 AudioHacker.writeDAC(output);
 signal = AudioHacker.readADC();
 buf[writeAddress] = signal;
```
The following code is used to write the audio generated so far to the ADC while the next signal is simultaneously read. This is then written into the SRAM for manipulation.

```
 counter++;
 if (((counter % counterMod) != 0) || (normal)) {
    output = buf[readAddress];
    readAddress++;
```
After that, we then increment our counter which is checked against counterMod to determine if this sample is allowed to pass through or not. It is also allowed to pass through if the normal flag is turned on in which case this code only acts as a bypass. 

```    
    unsigned int distance = GRAINSIZE - writeAddress;
    if (distance <= 16) {
      // weighted average of output and current input yields 16 bit number
      unsigned int s = (output * distance) + (signal * (16-distance)); 
      s = s >> 4; // reduce to 12 bits.
      output = s;
    }
  }
  
  writeAddress++;
```
We then cross-fade output if we are approaching the end of the grain. Since we mix the output with the current realtime signal, we need to make sure that the 8-bit effect is only 12 bits as we have to set output equal to the addition of the current signal as well as the low pitch overlay which should not exceed 12 bits. This is achieved by shifting the mix by 4 bits to the right and we know if it is greater than 12 bits by calculating the distance using the writeAddress and GRAINSIZE.

After that we advance our writeAddress and continue our iterations.


## Video Demonstration

Here is the [Youtube link](https://youtu.be/yD9j0BP6wDw?t=14) to see how the low pitch sounds.

<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/50fb7c1140df3b015fa13aa905b7c4bcaf751e11/Images/low_pitch.gif">