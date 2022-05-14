## What is Filter Effect?

The audio filters are the electronic circuits designed to amplify or attenuate a certain range of frequency components. This helps eliminate the unwanted noise from the audio signal and improves the tone of the output audio. Filters play a major role in telecommunication and audio electronics. In this project, we implement three basic filters: low pass, bandpass, and high pass filter. Let's go to the next section to see how we implement them in the coding.

## How to Implement the Filter Effect

```
feedback = (long)filterResonance + (long)(((long)filterResonance * ((int)255 - (255-filterCutoff))) >> 8);
```
For a given filterResonance and filterCutOff (both of which can either be explicitly defined or obtained using a potentiometer connected to the example code set up in this repository) we calculate a variable feedback which is used to determine the kind of effect we want on our initial input signal.


To get a filter, we need two cutoff frequencies. In the code, buf0 and buf1 are set as the low and high cutoff frequency of the filter. 
Then, we only need to read the signal, and subtract the signal from the cutoff frequencies as follows:

```
int reading = AudioHacker.readADC() - 2048;
int highPass = reading - buf0;
int bandPass = buf0 - buf1;
```
After getting the reading from the ADC we scale it down so that we can manipulate it to our liking by subtracting it by 2048 (so that it is within the Arduino's capacity to manipulate). After that we decrease the reading by buf0 which as mentioned serves as the frequency cutoff and removes all the signals above the buf0 threshold.
The bandpass however only allows signal between the range of buf0 and buf1 and is thus stored.
```
int tmp = highPass + (feedback * bandPass >> 8);
buf0 += ((long)filterCutoff * tmp) >> 8;
buf1 += ((long)filterCutoff * (buf0 - buf1)) >> 8;
```
The tmp variable holds both the highpass and the bandpass response in it which is used accordingly so that we don't have to declare high pass and band pass again and again. It is also shifted 8 bits so as to differentiate the two signals. 
Since the signal progresses, we need to recalculate the cutoff frequencies. 


All three filters are included in the above code. Next step is to assign appropriate output signal to the reading variable. Specifically, buf1 is used to generate low pass filter: This line of code only ensures that signals below the buf1 threshold are stored in reading if it is in low pass mode.
```
reading = buf1;
```
bandPass is used to generate band pass filter. This is just the difference between high and low frequencies allowing only those to pass in bandpass mode:
```
reading = bandPass;
```
highPass is used to generate high pass filter This is set to the raw reading value minus the threshold of the frequency:
```
reading = highPass;
```
Final step is to play the signal as follows:
```
playbackBuf = reading + 2048;
AudioHacker.writeDAC(playbackBuf);
```

After the reading is set to the desired effect, it is then scaled back up to be output by the ADC.

## Video Demonstration

Here is the [Youtube link](https://youtu.be/yD9j0BP6wDw?t=32) to see how the echo sounds.

<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/cdce925fe0d58d8809f0659afd3687447868d9ad/Images/filter.gif">