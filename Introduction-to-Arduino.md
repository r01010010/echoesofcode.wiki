# Introduction to Arduino

So you have your first arduino. First of all, you need to understand a bunch of basic concepts. 

## Concepts

- __Analog signal__ Is any continuous signal for which the time varying feature (variable) of the signal is a representation of some other time varying quantity, i.e., analogous to another time varying signal. For example, in an analog audio signal, the instantaneous voltage of the signal varies continuously with the pressure of the sound waves, this is, the pressure of the sound waves is translated to voltage degrees continously. The term analog signal usually refers to electrical signals; however, mechanical, pneumatic, hydraulic, human speech, and other systems may also convey or be considered analog signals.
- __Digital signal__ Is a representation of a sequence of discrete values which can only take on one of a finite number of values.
- __Resistor__ A resistor is an electrical component that limits or regulates the flow of electrical current in an electronic circuit. Resistors can also be used to provide a specific voltage for an active device such as a transistor. Resistance is meassured in ohms. Resistors have color bands on them that let you know what value they are. A 330Ω resistor will have color bands: Orange-Orange-Brown)
It doesn’t matter which way you plug in a resistor.
- __Pullup resistor__  a pull-up resistor is a resistor connected between a signal conductor and a positive power supply voltage to ensure that the signal will be a valid logic level if external devices are disconnected or high-impedance is introduced. They may also be used at the interface between two different types of logic devices, possibly operating at different logic levels and power supply voltages.
- __Pulldown resistor__ a pull-down resistor works in the same way but is connected to ground. It holds the logic signal at a low logic level when no other active device is connected.
- __Ground__ In electrical engineering, ground or earth is the reference point in an electrical circuit from which voltages are measured, a common return path for electric current, or a direct physical connection to the Earth.
- __Voltage__  Is the difference in electric potential energy between two points per unit electric charge. The voltage between two points is equal to the work done per unit of charge against a static electric field to move the test charge between two points and is measured in units of volts (a joule per coulomb).
- __Pin__ Are physical "ports" to be connected with cables to other hardware like sensors, lcs, etc. There are analog and digital pins.
- __PWM__ Pulse width modulation. Some pins use this method to send analog signals.
- __Anode__ The longer lead (leg) of a conector.
- __Cathode__ The shorter lead (leg) of a connector. 

## Arduino Anatomy
<img src="https://www.arduino.cc/en/uploads/Main/BoardAnatomy.svg"/>

1. __Digital pins__ Use these pins with digitalRead(), digitalWrite() , and analogWrite() (explained later). analogWrite() works only on the pins with the PWM symbol.
2. __Pin 13 LED__ The only actuator built-in to your board. Besides being a handy target for your first blink sketch, this LED is very useful for debugging.
3. __Power LED__ Indicates that your Genuino is receiving power. Useful for debugging.
4. __ATmega microcontroller__ The heart of your board.
5. __Analog in__ Use these pins with analogRead().
6. __GND and 5V pins__ Use these pins to provide +5V power and ground to your circuits.
7. __Power connector__ This is how you power your Genuino when it’s not plugged into a USB port for power. Can accept voltages between 7-12V.
8. __TX and RX LEDs__ These LEDs indicate communication between your Genuino and your computer. Expect them to flicker rapidly during sketch upload as well as during serial communication. Useful for debugging.
9. __USB port__ Used for powering your Genuino Uno, uploading your sketches to your Genuino, and for communicating with your Genuino sketch (via Serial. println() etc.).
10. __Reset button__ Resets the ATmega microcontroller.



## Language
Arduino IDE uses its own language also called 'Arduino'. When you 'send' a sketch (as arduino programs are known) to your arduino board this one restarts following the sketch sent.
