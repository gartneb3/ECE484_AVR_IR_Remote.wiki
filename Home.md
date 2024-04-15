Background:

The IR remote and receiver is a common device used in many applications such as televisions. The remote works by sending a unique series of light pulses depending on which button is pressed. The light is picked up by the receiver and converted into binary code for the microcontroller to process. The signal consists of a start signal, the specific command, the address of the remote, and a stop signal so it can be ready to pick up the next signal being sent.   

Overview:

This repository provides a solution on using an IR remote and receiver on an Arduino Uno R3, using an AVR toolchain to compile low-level embedded C and upload it to the Arduino. The example functionality given here intends for the user to connect a serial terminal (PuTTY, Tera Term, etc.) after uploading to the Arduino, at which an IR signal is decoded when a button from the remote is pressed.

Circuit Setup:

Basic wiring for this circuit is shown in the diagram below. This schematic assumes that TRIG has been assigned to pin 2 and ECHO to pin 3. Ensure VCC goes to 5V and GND goes to an appropriate ground pin. Note: for pin configurations, see ultrasonic.h. See the README for more details.
image
![image](https://github.com/gartneb3/ECE484_AVR_IR_Remote/assets/158392727/b2b27aae-b876-4d36-bf0d-afd0ee256a3e)


Embedded Analysis:

aaa

Video Demonstration:

A video demonstration of the project can be found here.

































