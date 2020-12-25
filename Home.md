# DFRobot MiniQ 2WD v1.0

This wiki page covers some of the features of the MiniQ 2WD v1.0 and how to use them.

-Note as of August 2014 DFRobot replaced the MiniQ 2WD with version 2.0. While base functionality of this library should still be applicable to the new version, it remains untested. Some features of v1.0 are not present on v2.0 and vice-versa. Please keep this in mind if using this library with v2.0.

## Table of Contents

- [DFRobot MiniQ 2WD v1.0](#dfrobot-miniq-2wd-v10)
  * [Table of Contents](#table-of-contents)
  * [Overview](#overview)
  * [Package Contents](#package-contents)
  * [Sensors & Actuators](#sensors---actuators)
    + [Motors](#motors)
    + [Encoders](#encoders)
    + [Push Buttons](#push-buttons)
    + [Obstacle Detection](#obstacle-detection)
    + [Tactile Sensors (custom addition)](#tactile-sensors--custom-addition-)
    + [IR Remote](#ir-remote)
    + [Directional Light](#directional-light)
    + [Line Detection](#line-detection)
    + [Voltage Sensing](#voltage-sensing)
    + [LEDs and Buzzer](#leds-and-buzzer)
    + [Wireless](#wireless)
  * [Programming](#programming)
  * [Library Functions](#library-functions)
    + [Custom ISRs](#custom-isrs)
  * [Further Documentation](#further-documentation)
  * [Other](#other)
  * [Disclaimer](#disclaimer)

## Overview

The DFRobot MiniQ 2WD is a smaller version of the DFRobot MiniQ 4WD. It provides
the user with a capable two wheel differential drive platform and comes pre-loaded
with a wide array of different sensors. Powered off of four AA batteries, the MiniQ
2WD provides an easy way to begin your adventure into robots.

At the core of the robot is an Atmel Atmega328p, the same chip found on the Arduino
Nano. This allows the MiniQ 2WD to be directly compatible with many of the Arduino
libraries and the Arduino IDE.

## Package Contents

Your DFRobot MiniQ 2WD should contain one of each of the following:

- MiniQ 2WD Robot
- USB A to mini B cable
- (Wireless) Programming breakout board (Xbee USB adapter) w/ male header
- IR remote control
- DFRobot CD-ROM (optional)

## Sensors & Actuators

The MiniQ 2WD comes with many on-board sensors to take in inputs and control it
and comes with some outputs as well. These are explained more in the following sections.

### Motors

The motors are controlled by setting the direction and then writing an analog value.
The direction is a single bit with Forward = 1 and Backward = 0.
The power is controlled by writing an analog voltage to the power pin. This
analog voltage is really just a PWM signal. This allows for controlling the motor
using the analogWrite() function.

The pinout with the Atmel chip is as follows:

- Right power = PD5 (9)
- Right direction = PD4 (2)
- Left power = PD7 (11)
- Left direction = PD6 (10)

### Encoders

The encoders on the wheels are gear tooth counters. They trigger an external
interrupt every time a gear tooth passes by. There are a total of 12 teeth
on each wheel. Each wheel is about 4cm in diameter making the resolution of
each tick on the counter to be about 1.05cm. The count can be handled in a separate
ISR that catches every tick and uses the current direction of the motor
control to determine if the count should be incremented or decremented.

Since the tick count will change as the wheel spins, it is important to check
the count often to make sure you have moved the distance you would like and correct
accordingly. You can either either poll the count number and check for changes,
or you can add your own code to the ISR. It is important that you make ISRs
fast, as they will interrupt any other code running and will not relinquish control
until done. This means long running operations in an ISR may cause other ISRs
to not run when needed (and thus miss ticks on the other wheel).

The pinout with the Atmel chip is as follows:

- Right encoder = PD2 (32)
- Left encoder = PD3 (1)

### Push Buttons

The keys are all attached to an analog pin and create different level voltage
dividers to determine which key is pressed based on the voltage level.
Because of this, if all three keys are pressed at once then key one will be
detected, while keys two and three will not be detected. If keys two and three 
are pressed, key two will be detected. If keys one and three are pressed, then 
key one will be detected. The order of precedence is: k_one > k_two > k_three.

The pinout with the Atmel chip is as follows:

- Push buttons = PC5 (28)

### Obstacle Detection

The IR receiver (also used for the IR Remote), is found on the front center of the
robot. It is used to pick up the pulses sent out by the two IR LEDs to determine
if an object is present based on how much light is reflected back. It is capable
of determining if an obstacle is present to the right, the left, in front of, or
not present. It is not capable of determining the distance to an obstacle.

Potentiometer W2 is used to attenuate the amount of light output by the IR LEDs.
This allows for tuning of the amount of light emitted to reduce glare or possible
over exposure and allows for an overall more tunable experience.

The pinout with the Atmel chip is as follows:

- IR receiver = PB0 (12)
- Left IR LED = PB1 (13)
- Right IR LED = PB2 (14)

### Tactile Sensors (custom addition)

The IR obstacle detection above tends not to be the most robust method for detecting
objects in your path. Instead it is recommended that you wire up a pair of micro
switches, one on the front and one on the back. This will give a more robust way of
telling if a wall is in your way.

The wiring is as described. You wire the normally open (NO) node of the micro
switch to the cathode of the IR LED (negative terminal). You can wire switch one to
the right IR LED and switch two to the left IR LED. You do not need to remove the LEDs
for this to work. The common node of each micro switch is wired to ground through a 
1Kohm or 10Kohm pull down resistor. Both can be wired to the same resistor. The pull
down resistor is then wired to the ground on the robot. There are several options for
doing this. The easiest is to connect the resistor to a single standard 0.1" pitch
receptacle, and then plug the receptacle onto the bottom-left pin of the ICSP header
(the pin closest to the batteries and wheel).

This setup will allow you to tell when you hit a wall or other object. Both IR LED pins
will be pulled low when you hit either switch one or switch two. This means you can't
detect direction, except by inferring it through your current direction of travel. In
theory, you could add more micro switches and determine which one was pressed based on
your current direction of travel.

To use the switches, you will need to set the IR LED pins to inputs and detect when they
are false. To regain use of your IR LEDs, simple change the pins to outputs and unplug the
pull-down resistor from the ICSP ground pin.

The pinout with the Atmel chip is as follows:

- Switch 1 = PB1 (13)
- Switch 2 = PB2 (14)

### IR Remote

The center sensor on the front of the robot is the IR receiver (also used for
the obstacle detection). It can pick up pulses sent out by IR sources.
This can include the on-board IR LEDs or a separate IR remote control 
(such as the one that comes with the kit). With a remote, the robot can be 
given commands. The decoding of the of the IR signal is fairly involved and is
not covered in this wiki.

The pinout with the Atmel chip is as follows:

- IR receiver = PB0 (12)

### Directional Light

The two black sensors on the front are light intensity sensors. They are wired
together in a voltage divider through the W1 potentiometer. This configuration
allows for the determining the direction of a light source. The higher the light
intensity to the right, the lower the voltage ratio and vice-versa. This value is
tunable using the W1 potentiometer to correct for any bias or create bias to 
one side or the other.

The pinout with the Atmel chip is as follows:
- Direction light divider = PC4 (27)

### Line Detection

Line detection uses five IR reflectivity sensors on the bottom of the robot.
The reflectivity will depend on the surface texture and color, thus making
it possible to detect different colors and thus lines. These sensors are analog
and return a value based on the reflectivity. The more reflective, the higher the value.

The higher the reflectivity, the higher the value (e.g. black is around 2.0 while white is closer to 4.8).
The values for any given surface will range significantly between sensors based on many different factors.
Always use a range of values when doing comparisons for detecting different surfaces.
For best results, detect either a black line on a white surface or a white line on a black surface.

The pinout with the Atmel chip is as follows:

- Left most IR reflectivity = PC0 (23)
- Left middle IR reflectivity = PC1 (24)
- Middle IR reflectivity = PC2 (25)
- Right middle IR reflectivity = PC3 (26)
- Right most IR reflectivity = ADC7 (22)

### Voltage Sensing

The supply voltage is wired to the robot as well through a 1/3 voltage divider.

The pinout with the Atmel chip is as follows:

- Supply voltage = ADC6 (19)

### LEDs and Buzzer

Two LEDs are present for the user to control, one red and one green. They are located
on the front left side of the robot.

Four blue LEDs are mounted on the bottom. These LEDs are wired directly to the 
power and cannot be controlled by the user.

A small piezo buzzer is present. It is capable of a range of various tones. It can
be used with the tone() function to produce various pitches.

The pinout with the Atmel chip is as follows:

- Red LED = PB4 (16)
- Green LED = PB5 (17)
- Buzzer = PB3 (15)

### Wireless

The DFRobot MiniQ 2WD robot platform uses standard Xbee compatible radios to communicate
wirelessly. The robot use the Rx/Tx USART module of the microcontroller to send
and receive data. For those more familiar with the Arduino libraries, this
functionality is obtained through the Serial library (most commonly associated
with the USB port).

The DFRobot MiniQ 2WD has two points where the USART is found: in the USART header
at the front of the robot and at the wireless headers in the back. Both of these
ports use the same Rx/Tx pins (as this chip has only one USART module), therefore
both wired and wireless serial communication cannot be used at the same time.

Compatible radios include any Xbee based radio (such as those made by Digi International).
These radios are usually 3.3V (instead of 5V), come in several different communication
protocols (such as Bluetooth, ZigBee, DigiMesh, IEEE 802.15.4, and IEEE 802.11 b/g/n (aka Wi-Fi)),
and have a similar/compatible pin layout (so they're interchangeable).
You must be careful thought to make sure all the radios you are networking are
using the same protocol. While they are pin compatible, they can only communicate
to other radios using the same protocol.

The wireless port on the DFRobot MiniQ 2WD should be able to accept any Xbee
based radio, as it converts voltages to 3.3V levels and is pin compatible with
most common Xbee based radios.

For more information and to make sure you are using compatible radios, see
[Sparkfun's Xbee Guide](https://www.sparkfun.com/pages/xbee_guide).

## Programming

There are two options to program it: via the serial programmer provided or via
a separate ICSP programmer. This guide will focus on the former method. For more
information about ICSP programming, see the [Arduino guide](http://arduino.cc/en/Hacking/Programmer).

The five pin breakout on the front right of the robot provides a breakout for
5V input, ground, serial transmit (TX) and receive (RX), and reset (RST). The
MiniQ 2WD comes loaded with the Arduino Atmega bootloader. This allows for programming
the Atmega chip without the need for any special programmers. All that is needed
is something that can communicate over TTL serial and control the reset pin. The
provided programmer does just that.

To program, simply plug the programmer board into a USB port on your computer.
A red power LED should come on. If you are running Windows, your PC will recognize
the programmer and install the proper drivers. The computer will recognize your
programmer as an Arduino Uno. If it does not or for installing the drivers see
[Getting Started with Arduino](http://arduino.cc/en/Guide/HomePage) and follow the
guide as if the programmer is an Arduino Uno (because in a sense it is).

Once the drivers have been installed for the programmer, plug the programmer into
the male headers on the front left side of your robot. Make sure that the power
LED is facing towards the front (the pins are labeled on both the programmer and
the robot so you can get the orientation correct).

On your Arduino IDE under the Tools menu, select the Serial Port that corresponds
to your programmer. Change the Board type under the Tools menu to be
"Arduino Nano w/ ATmega328".

You are now ready to program your board. You can find all the information about
the library functions along with examples in the rest of this repository.

## Library Functions

Documentation on the library can be found in the "docs" directory of this repository.
The documentation can be viewed as Doxygen generated html, LaTex or man pages.
Examples of most functionality is also included as part of the library.

[Library Documentation (pdf)](docs/latex/refman.pdf)

[Library Documentation (html)](http://bstadick.bitbucket.org/dfrobot2wd/class_d_f_robot2_w_d.html)

### Custom ISRs

Two functions are declared for the user to call custom code when
the right encoder and left encoder interrupts are triggered.
To use them, the user can define the following functions:


`void EncRISR(void) // right encoder ISR call`

`void EncLISR(void) // left encoder ISR call`


To use these functions, the user must include

`
\#define ENCISR
`

at the very top of the file (before the includes).

## Further Documentation

Examples from DFRobot and other third parties can be found int the "documentation"
directory in the source of this repository. This directory also includes other
tutorials, schematics, information pages and more provided by DFRobot and other
third parties.

## Other

The blue power button present is a latching button and will latch on when pressed
and latched off when pressed again.

The robot can be powered through 4 AA batteries or via the programmer. Note that
powering via the programmer will limit the amount of current the robot can draw
and thus all functionality (such as the motors) may not function properly. The
input voltage must be between 3.6V and 6V.

If rechargeable AA batteries are used, the robot may be charged by a 6V DC power
supply plugged into the charge port on the back of the robot. The charger should
be center pole positive and have a coaxial connector of 3.5mm OD x 1.35mm ID (type H).
The batteries should be NiMH AA batteries ranging from 1.2V to 1.5V. The robot
should be powered off when charging. Do not charge LiPo or LIB batteries in the
robot. You cannot power the robot through the charge port. 

The reset button (RST) will reset the microcontroller when pressed. This is the 
equivalent of power cycling. All RAM will be cleared and the program will be 
started from the beginning. The button is found on the back of the robot.

## Disclaimer

This library and the code within is provided as is and is not warrantied or
guaranteed to work. A licenses for use is provided in the source.

This repository, the code hosted and this wiki developed and maintained by a third
party not associated with DFRobot, Arduino or any other company or organization
mentioned herein. For technical support on the robot, contact DFRobot. For support
on the use of any of the library code, contact the repository owner, as stated
in the library source files.

Files contained in the documentation folder of this repository come from DFRobot
and other third parties and are re-hosted here for your convenience. Please contact
the appropriate parties in regards to those documents and examples.