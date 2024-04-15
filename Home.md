Background:

The IR remote and receiver is a common device used in many applications such as televisions. The remote works by sending a unique series of light pulses depending on which button is pressed. The light is picked up by the receiver and converted into a binary signal for the microcontroller to process. The signal consists of a start signal, the specific command, the address of the remote, and a stop signal so it can be ready to pick up the next signal sent from the remote.   
![image](https://github.com/gartneb3/ECE484_AVR_IR_Remote/assets/158392727/3b80bfa1-9ede-4a63-aa91-7bf57b789d60)

Overview:

This repository provides a solution on using an IR remote and receiver on an Arduino Uno R3 using an AVR toolchain to compile low-level embedded C and upload it to the Arduino.

Circuit Setup:

Wiring for this circuit is shown in the diagram below. This schematic has the output assigned to pin 11. Ensure VCC goes to 5V and GND goes to an appropriate ground pin.
![image](https://github.com/gartneb3/ECE484_AVR_IR_Remote/assets/158392727/b2b27aae-b876-4d36-bf0d-afd0ee256a3e)

Video Demonstration:

A video demonstration of the project can be found here: https://www.youtube.com/shorts/Ko67-etwHF8

































