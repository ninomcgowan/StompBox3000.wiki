## Description
In our initial attempt, we wanted to build everything from scratch. This included all of the electronics involved in amplifying the signals as well as coding in the embedded system. We drafted the following prototype block diagram:
 

<p align = "center">
<img src = "https://user-images.githubusercontent.com/98726670/166182052-414891a9-41bd-4c0a-bcc3-ca732df9d38b.png" width="400" height="400">
</p>
<p align = "center">
<b>Image 1 - The Schematics of the Prototype
</p>

## Schematics
### Input Amplification Circuit:
The following circuit was used before the input signal reached the Arduino. We obtained the schematic for the input, and got it working with the arduino on March 18th. All it is a simple amplification circuit, which is done because the signal from the 3.5 mm jack is too small to get accurate readings from.

<p align = "center">
<img src = "https://user-images.githubusercontent.com/98726670/166180865-9e2ba37a-2d30-46a5-9355-17bb0e3bfb93.png" width="400" height="400">
</p>
<p align = "center">
<b>Image 1 - The Schematics of the Prototype
</p>


Input 10kHz Signal measured on an oscilloscope:

<img src="https://user-images.githubusercontent.com/98726670/166183522-d01b023a-d5de-4c6e-af45-531e95493051.jpg" width="600" height="400">

### Output Amplification Circuit:
We used the LM386 to amplify the output signal. The circuit we used was derived from the datasheet.
We had the the Arduino output a PWM wave which substituted a real analog signal. This signal went into amplification circuitry via the op amp and then to a 8 W speaker.

![image](https://user-images.githubusercontent.com/98726670/166179034-2cfd9ab8-5122-4a80-80ed-1e3a33ffe5df.png)



Noisy Output Signal:

<img src="https://user-images.githubusercontent.com/98726670/166183541-c70d03a3-4293-4702-9a04-d9c8721d1717.jpg" width="600" height="400">

Corrected Output Signal:

<img src="https://user-images.githubusercontent.com/98726670/166183528-ae7848a1-28f6-468f-b9cf-98a16d2b7bf6.jpg" width="600" height="400">

We used dialectric capacitors from source to ground to reduce the noise of the signal. We used the map function, which converted the 10 bit value from the Arduino's adc to the 8 bit output that the Analog Write function uses. Finally, we replaced bad wires to make the signal clearer. This fully functional input and output prototype was completed by 

## Video Demonstration

Here is the [video link](https://youtu.be/Q9FgCc7oREU) to show how the circuit we built from scratch works.
We completed the prototype by April 5th.

<img src="https://github.com/ninomcgowan/StompBox3000/blob/0d1fbd303e6351421a934ce31b22bbdd527bbbb5/First_Attempt_Demonstration.gif" width="600" height="400">

## Why we found a different approach
Although it was a good experience making this circuit, our focus began shifting more to electronics rather than to the embedded system. So instead of reinventing the wheel, we decided to purchase a ready-made shield that we could easily manipulate within the system. Please refer to this [Alternative Option](https://github.com/ninomcgowan/StompBox3000/wiki/Alternative-Option) page to see more details about the shield that we picked.