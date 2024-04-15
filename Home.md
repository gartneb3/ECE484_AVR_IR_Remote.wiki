Background
The IR remote and receiver is a common device used in many applications such as televisions. The remote works by sending a unique series of light pulses depending on which button is pressed. The light is picked up by the receiver and converted into binary code for the microcontroller to process. The signal consists of a start signal, the specific command, the address of the remote, and a stop signal so it can be ready to pick up the next signal being sent.   

Overview
This repository provides a solution on using an IR remote and receiver on an Arduino Uno R3, using an AVR toolchain to compile low-level embedded C and upload it to the Arduino. The example functionality given here intends for the user to connect a serial terminal (PuTTY, Tera Term, etc.) after uploading to the Arduino, at which point distance measurements in centimeters will be outputted every 0.2 seconds.

Circuit Setup
Basic wiring for this circuit is shown in the diagram below. This schematic assumes that TRIG has been assigned to pin 2 and ECHO to pin 3. Ensure VCC goes to 5V and GND goes to an appropriate ground pin. Note: for pin configurations, see ultrasonic.h. See the README for more details.
image

Embedded Analysis
To interface with the ultrasonic sensor, the embedded C must correctly configure and interface with the appropriate built-in timers and pin interrupts on the Arduino. The Arduino Uno features pin interrupts on pins 2 and 3 (INT0 and INT1). Thus, the HC-SR04's ECHO output is restricted to one of these pins (to avoid a polling solution). Depending on which pins are selected in the configuration file (ultrasonic.h), different registers on the Arduino will be configured. Both configurations are shown and explained below.
// Register configurations for ECHO on pin 2
EIMSK |= (1 << INT0); // Enables interrupt on pin 2 (INT0) through the external interrupt mask register (EIMSK)
EICRA |= (1 << ISC00); // Any logical change on INT0 generates an interrupt request

// Register configurations for ECHO on pin 3
EIMSK |= (1 << INT1); // Enables interrupt on pin 3 (INT1) through the external interrupt mask register (EIMSK)
EICRA |= (1 << ISC10); // Any logical change on INT1 generates an interrupt request
In addition, a hardware timer must be configured with the desired prescaler to time the response of each echo. In this design, a prescaler of 64 is used. That is, the 16MHz clock is divided by 64, resulting in a 250kHz clock.

// Configure Timer1
TCCR1B = (0 << CS12) | (1 << CS11) | (1 << CS10); 
After configuring all timers and interrupt pins, an interrupt is attached to the appropriate interrupt pin through the interrupt service routine (ISR).

ISR(INTERRUPT_VECT) {
    if (PIN_PORT & (1 << ECHO_PIN)) {
        TCNT1 = 0;
    } else {
        counter = TCNT1;
    }
}
Using the ISR with the configurations above, each time a logical change is detected on the ECHO pin, the timer's counter is reset.

Video Demonstration
A video demonstration of the project can be found here.

































