Welcome to the StompBox3000 wiki! This is where our team puts external information on our project. This includes an introduction to our wonderful team, a progression timeline, prototyping, demos, and hardware and software overviews. 

## What is StompBox3000?

The StompBox3000 is a DSP device that takes an analog signal from a guitar and is able to perform real-time effects on the signal. We first built a prototype that input a signal from a 3.5mm jack and output the same signal using pulse-width modulation. However, the Arduino lacked the power to do real-time DSP so we began researching other options after our working prototype. The Audio-hacker shield is found, from which we were able to use the libraries to do effects, including [echoing](https://github.com/ninomcgowan/StompBox3000/wiki/Echo-Effect), [reversing](https://github.com/ninomcgowan/StompBox3000/wiki/Reverse-Effect), [lowering the pitch](https://github.com/ninomcgowan/StompBox3000/wiki/Low-Pitch-Effect), and [frequency filtering](https://github.com/ninomcgowan/StompBox3000/wiki/Filter-Effect). 

## What is Guitar Pedal?

Guitar pedals are used to add effects to your guitar. However, these can be expensive and not customizable. Most pedals are hardware solutions, and therefore not changeable. Below is an MXR M101 Phase 90 Guitar Effects Pedal. As an alternative, the StompBox3000 allows us to have control over how the pedal changes the signal because it uses an embedded approach. 
<br/>

<p align = "center">
<img src = "https://user-images.githubusercontent.com/64760108/167430779-354ecbc7-6b60-4795-b875-0a78cacef34b.jpg" width="400" height="500">
</p>
<p align = "center">
<b>Image 1 - MXR M101 Phase 90 Guitar Effects Pedal
</p>




