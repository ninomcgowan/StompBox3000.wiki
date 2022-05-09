### What is Reverse Effect?

This is a pretty simple effect, and the name tells everything. This effect will reverse the audio sample. It's also straightforward to implement this effect. The idea is to store an audio sample in the memory and read the memory backward. Refer to the later section to see in detail how we implement it in coding.

### How to Implement the Reverse Effect

<p align="center">
<img width="500" height="130" src="https://github.com/ninomcgowan/StompBox3000/blob/f20ab207e4f390c80d2070d88c7c16b4301726bf/Images/reverse-diagram.png">
<p align="center">
<b> Image 1 - Diagram for Reverse Effect

Image 1, again, shows the idea of how to implement the reverse effect. First, we will need to read the input signal, which is the analog signal, and convert to the digital signal:

```
 input = AudioHacker.readADC();
```

Then we write the signal into the memory. Here we use SRAM number 0 to store information for the reverse effect. We will store within two bytes, and hence increase our write_address by two units:

```
 AudioHacker.writeSRAM(0, writeAddress_Reverse, (byte *)&input, 2);
 writeAddress_Reverse += 2; // each sample uses 2 bytes. Write forward in memory.
```

Whenever we have enough data in the SRAM to read, we will read the SRAM in the backward direction. Note that we store the playback reversed signal in the output_Reverse variable.

```
  AudioHacker.readSRAM(0, readAddress_Reverse, (byte *)&output_Reverse, 2);
  readAddress_Reverse -= 2; // each sample uses 2 bytes. Read backwards in memory.
```

To play the reverse signal, we simply convert our output signal from digital back to analog:

```
    AudioHacker.writeDAC(output_Reverse);
```

It's pretty simple, right? Let's go to the next section to see how it sounds. One note is that since we need to have enough a certain amount of audio sample to playback, there is initially a delay when you first switch to the effect. 

### Video Demonstration

Here is the [Youtube link](https://youtu.be/yD9j0BP6wDw?t=23) to see how the reverse sounds.

<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/50fb7c1140df3b015fa13aa905b7c4bcaf751e11/Images/reverse.gif">
