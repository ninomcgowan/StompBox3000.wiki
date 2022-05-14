## What is Filter Effect?

The audio filters are the electronic circuits designed to amplify or attenuate a certain range of frequency components. This helps eliminate the unwanted noise from the audio signal and improves the tone of the output audio. Filters play a major role in telecommunication and audio electronics. In this project, we implement three basic filters: low pass, bandpass, and high pass filter. Let's go to the next section to see how we implement them in the coding.

## How to Implement the Filter Effect

To get a filter, we need two cutoff frequencies. In the code, buf0 and buf1 are set as the low and high cutoff frequency of the filter. 
Then, we only need to read the signal, and subtract the signal from the cutoff frequencies as follows:

```
int reading = AudioHacker.readADC() - 2048;
int highPass = reading - buf0;
int bandPass = buf0 - buf1;
int tmp = highPass + (feedback * bandPass >> 8);
buf0 += ((long)filterCutoff * tmp) >> 8;
buf1 += ((long)filterCutoff * (buf0 - buf1)) >> 8;
```

All three filters are included in the above code. Next step is to assign appropriate output signal to the reading variable.Specifically, buf1 is used to generate low pass filter:
```
reading = buf1;
```
bandPass is used to generate band pass filter:
```
reading = bandPass;
```
highPass is used to generate high pass filter:
```
reading = highPass;
```
Final step is to play the signal as follows:
```
playbackBuf = reading + 2048;
AudioHacker.writeDAC(playbackBuf);
```

## Video Demonstration

Here is the [Youtube link](https://youtu.be/yD9j0BP6wDw?t=32) to see how the echo sounds.

<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/cdce925fe0d58d8809f0659afd3687447868d9ad/Images/filter.gif">