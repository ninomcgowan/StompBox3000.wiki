In conclusion, our team took on the problem of processing and altering signals and built a customizable effects pedal. Our prototype was able to read audio signals from a 3.5 mm jack into the Arduino's ADC, and then output them to a speaker. This prototype's output had low resolution and output due to the Arduino's inability to produce analog signals, instead of outputting PWM waves to mimic AC audio signals. With the proof of concept, we added a board that had SRAM modules and a dedicated DAC to expand on the amount of effects we could do and minimize noise. The SRAM allowed us to save clips of the signal and perform real-time reversals. The board also had a 12-bit as opposed to the Arduino's 10-bit ADC, which improved the clarity of the signal after processing.

A list of the things we learned:
* how to build the circuitry and code to read and write audio signals through an Arduino
* how the Arduino's ADC works, and how the Arduino writes "analog" signals
* how to work as a team and hold each other accountable
* how to use the AudioHacker board and how its libraries work
