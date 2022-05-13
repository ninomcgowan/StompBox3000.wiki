## Description

In our initial attempt, we wanted to build everything from scratch. This included all of the electronics involved in amplifying the signals as well as coding in the embedded system. We drafted our I/O circuit by following prototype block diagram shown in Image 1 below:
 
<p align = "center">
<img src = "https://user-images.githubusercontent.com/98726670/166182052-414891a9-41bd-4c0a-bcc3-ca732df9d38b.png" width="400" height="400">
</p>
<p align = "center">
<b>Image 1 - The Block Diagram of the Prototype
</p>

Basically, the idea is to read the analog input (the audio input) with one of the Arduino's analog pin, then amplify the signal, and process the signal. However, we first try to get the input and play the original sound first to check if our I/O circuit works. After processing the signal, we play back that signal by using writeAnalog and get that output to a speaker. The next section will give an insight to the design.

## Schematics
### Input Amplification Circuit

In this section, we built a circuit to amplify the signal before the input signal reached the Arduino. We obtained the schematic for the input, shown in Image 2 below, and got it working with the Arduino on March 18th. You can go straight to the Video Demonstration section below to see how it works. The reason why we use this amplification circuit is that the signal from the 3.5 mm jack is too small to get accurate readings from.

<img src = "https://user-images.githubusercontent.com/98726670/166180865-9e2ba37a-2d30-46a5-9355-17bb0e3bfb93.png" width="400" height="400">           | <img src = "https://user-images.githubusercontent.com/98726670/166183522-d01b023a-d5de-4c6e-af45-531e95493051.jpg" width="600" height="400"> 
:-------------------------:|:-------------------------:
  Image 2 - The Schematics of Input Circuit |  Image 3 - Input 10kHz Signal

We are also curious on how the signal looks like. So, we use an oscilloscope to probe the signal. You can see the waveform of the signal in Image 3 above. Note that it is an original signal without being processed (which means no effects playing).

### Output Amplification Circuit

Again, we need to amplify the signal as an output. We used the LM386 to amplify the output signal. Image 4 shows the circuitry we used with that amplifier, which was derived from its datasheet.

There are two ways, so far we know, that can output the signal. One is to use analogWrite, and the other is to the PWM wave which substituted a real analog signal. We tried both, but we end up using the analogWrite because that is the only one working in this case. The output signal then went into amplification circuitry via the op amp and then to a 8 W speaker.

<p align = "center">
<img src = "https://user-images.githubusercontent.com/98726670/166179034-2cfd9ab8-5122-4a80-80ed-1e3a33ffe5df.png" width="600" height="400">
</p>
<p align = "center">
<b>Image 4 - The Schematics of the Prototype
</p>

We run the circuit multiple times. Sometimes it works, as shown in the Video Demonstration section; sometimes, it has a lot of noise. So, we decide to use the oscilloscope again to see the waveforms of the signal. Image 5 shows the waveforms of the output signal, and it turns out that the signal has a lot of noises. 

We used dialectric capacitors from source to ground to reduce the noise of the signal. We used the map function, which converted the 10 bit value from the Arduino's adc to the 8 bit output that the Analog Write function uses. Finally, we replaced bad wires to make the signal clearer. This fully functional input and output prototype was obtained, and you can see a much better waveform in Image 6. 

<img src = "https://user-images.githubusercontent.com/98726670/166183541-c70d03a3-4293-4702-9a04-d9c8721d1717.jpg" width="500" height="400">           | <img src = "https://user-images.githubusercontent.com/98726670/166183528-ae7848a1-28f6-468f-b9cf-98a16d2b7bf6.jpg" width="500" height="400"> 
:-------------------------:|:-------------------------:
  Image 5 - Noisy Output Signal |  Image 6 - Corrected Output Signal

## Video Demonstration

By combining the input and output circuit, we successfully get the audio input and play it back. Although attaching the capacitor helps us to reduce the noise, wiring on the breadboard is still bad to get a constantly good outcome. 
Here is the [video link](https://youtu.be/Q9FgCc7oREU) to show how the circuit we built from scratch works.
We completed the prototype by April 5th.
<p align="center">
<img src="https://github.com/ninomcgowan/StompBox3000/blob/0d1fbd303e6351421a934ce31b22bbdd527bbbb5/First_Attempt_Demonstration.gif" width="600" height="400">

## Why we found a different approach

Although it was a good experience making this circuit, our focus began shifting more to electronics rather than to the embedded system. So instead of reinventing the wheel, we decided to purchase a ready-made shield that we could easily manipulate within the system. Please refer to this [Alternative Option](https://github.com/ninomcgowan/StompBox3000/wiki/Alternative-Option) page to see more details about the shield that we picked.