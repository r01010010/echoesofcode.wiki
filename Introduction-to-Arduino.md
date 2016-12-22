# Introduction to Arduino

This introduction assumes you know some basics in programming and what arduino is. If this is your case and you've just bought your Arduino and don't know where to start from, this is your guide!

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

## Which Arduino?

There are more than one arduino, actually there are A LOT. Each of them with a different preconfiguration and hardware "extension"s. The most famous one is "Arduino UNO", cheap and basic. Another very famous arduino is YUN, which includes a wifi card.

More info at [https://www.arduino.cc/en/Main/Products](https://www.arduino.cc/en/Main/Products)

## Arduino UNO Specifications
- Microcontroller	ATmega328P
- Operating Voltage	5V
- Input Voltage (recommended)	7-12V
- Input Voltage (limit)	6-20V
- Digital I/O Pins	14 (of which 6 provide PWM output)
- PWM Digital I/O Pins	6- 
- Analog Input Pins	6
- DC Current per I/O Pin	20 mA
- DC Current for 3.3V Pin	50 mA
- Flash Memory	32 KB (ATmega328P)
- of which 0.5 KB used by bootloader
- SRAM	2 KB (ATmega328P)
- EEPROM	1 KB (ATmega328P)
- Clock Speed	16 MHz
- LED_BUILTIN	13
- Length	68.6 mm
- Width	53.4 mm
- Weight	25 g

## Arduino UNO Anatomy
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

## Extensions & Components
These are the most basic extensions

|Name	 |Image | |
|---|---|---|
|  Led Lights 		| <img src="http://www.garrettelec.com/images/components/OPTOELECTRONICS/LD-LED.jpg" height="100px">  	| Useful for indicating status |
|  Breadboard 		| <img src="https://cdn-shop.adafruit.com/970x728/64-02.jpg" height="100px">  | You really need to understand this one, check [this link](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard) |
|  Jumper Cables 	| <img src="http://robot-hk.com/products/400/ACB-0126-001b.png" height="100px">  | No need explanation |
|  Resistors | <img src="https://store.arduino.cc/bmz_cache/a/aa71199ac02d8b3e872b6a42f4fbb13e.image.447x354.jpg" height="100px">  | To change voltage as needed |
|  Sensors | <img src="http://www.robotshop.com/media/files/images/advance-sensor-set-arduino-large.jpg" height="100px">  | All kind of them, humidity, temperature, movement, sound, etc |
|  LCD's | <img src="https://www.arduino.cc/en/uploads/Tutorial/lcd_photo.png" height="100px">  | To show info |
|  Shields | <img src="https://arduinoshields.files.wordpress.com/2013/01/7-seg_shield-03rs.jpg" height="100px">  | Extensions to put on top of arduino, one after another. A typical one is the ethernet one or the SD storage |
| etc | ... | Potenciometers, switches, buttons, motors, battery, batteries, etc




## Where do I start?

Now you know the basic concepts, try to program basic sketches. There is a place called arduino playground where you can find lot of them:

http://playground.arduino.cc/Projects/Ideas#Easy

## Arduino IDE

<img src="https://cdn-learn.adafruit.com/assets/assets/000/002/179/medium800/learn_arduino_ide_serial_moniotor_button.jpg?1396780247">

Download the Arduino IDE [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software)

The two parts are the __file editor__ and the __serial monitor__, which will show all messages sent to the serial.

## Language
Arduino IDE uses its own language also called 'Arduino'. When you 'send' a sketch (as arduino programs are known) to your arduino board this one restarts following the sketch sent.

Here is the [language reference](https://www.arduino.cc/en/Reference/HomePage), check it out.

However the most basic stuff to know is that there are two parts: setup and loop.

```c
// this part is executed everytime arduino starts
void setup(){
	// this line starts communication with Serial Monitor
	Serial.begin(9600);
	// this writes to the serial
	Serial.println('Hello Serial');
}

// this is executed one time after another
void loop(){
	// this line tells the arduino to enter the loop again in 2 seconds
	delay(2000) 
}
```

## An example

```c
#include "RTClib.h" // Clock Library
#include <SD.h> // SD Component Library

const int sensorPin = A0; // Variable for the pin A0
const int chipSelect = 10;  // SD card pin select
File logfile; // Variable for the file to generate and write to the sd
RTC_DS1307 RTC; // Variable to control the clock

void setup() {

  Serial.begin(9600); // Start access to the console

  if (!SD.begin(chipSelect)) // Check if there's a SD card
    Serial.println("No SD card detected."); // Serial.print or Serial.println writes to the IDE console
  else
    Serial.println("SD card initialized.");

  char filename = "LOGGER.CSV";
  logfile = SD.open(filename, FILE_WRITE); // This opens or create the file of name "LOGGER.CSV"

  Serial.print("Writing in file: ");
  Serial.println(filename);

  // connect to RTC
  if (!RTC.begin())
    Serial.println("No RTC detected.");
  else
    Serial.println("RTC detected, capturing data.");

}

void loop()
{

  DateTime now; // Set variable with DateTime data

  now = RTC.now();
  int hum = analogRead(sensorPin); // analogRead gets analog info from the pin indicated

  logfile.print(now.unixtime()); // seconds since 1/1/1970
  logfile.print(", ");
  logfile.println(hum);
  logfile.flush();

  delay(2000); // Wait 2000 milliseconds to do loop() again
}

```
