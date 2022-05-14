## What is Low Pitch Effect?
Low Pitch effect or as some of our team likes to call it, "The 8-bit video game effect" is meant to simulate the sound of an old SNES sound chip. Back in those days, sound could not be emulated using recordings or instruments and therefore sound was recorded in the form of samples which were then used to make the many iconic themes that we have heard. Our team always had a soft spot for these kinds of music and thus we made a filter that would turn any audio it receives into something akin to what you might hear from an SNES. 

## How to Implement the Low Pitch Effect

We are implementing the low pitch effect in real time using granular synthesis algorithm. Granular synthesis is rather complex, but it involves dividing the sample up into small fragments called “grains." When playing back a sample, if we want the pitch higher, we play the grain at a higher speed, but we play it over and over again until it takes the same amount of time as the grain played at original speed. Likewise, to lower pitch, we play each grain at a slower speed, but move onto the next grain sooner so that the overall sample has the same duration.

```
#define GRAINSIZE 512
byte counterMod = 2;

 AudioHacker.writeDAC(output);
 signal = AudioHacker.readADC();
 buf[writeAddress] = signal;

 counter++;
 if (((counter % counterMod) != 0) || (normal)) {
    output = buf[readAddress];
    readAddress++;
  
    // cross-fade output if we are approaching the end of the grain
    // mix the output with the current realtime signal
    unsigned int distance = GRAINSIZE - writeAddress;
    if (distance <= 16) {
      // weighted average of output and current input yields 16 bit number
      unsigned int s = (output * distance) + (signal * (16-distance)); 
      s = s >> 4; // reduce to 12 bits.
      output = s;
    }
  }
  
  writeAddress++;
  if (writeAddress >= GRAINSIZE) {
    writeAddress = 0; // loop around to beginning of grain
    readAddress = 0;
  }
```

## Video Demonstration

Here is the [Youtube link](https://youtu.be/yD9j0BP6wDw?t=14) to see how the low pitch sounds.

<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/50fb7c1140df3b015fa13aa905b7c4bcaf751e11/Images/low_pitch.gif">