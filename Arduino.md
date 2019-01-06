## Choosing the right Arduino

There are numerous Arduino compatible hardware nowadays and choosing the right one can be a bit difficult. There are some things to keep in mind when choosing one.

Here are some guidelines:

1. Make sure it has enough PWM pins.
2. Check if any hardware sensors require 5v tolerance. Some boards only support 3.3v.
3. Make sure it has enough Digital and Analog I/O pins.


## Prototype Arduino Pinout

For the 2nd prototype, we used Teensy 3.2 by PJRC. For specific pin type please take a look at [their website](https://www.pjrc.com/teensy/pinout.html).

### For motor control
* 4 digital input pins for motor direction for each side
* 1 digital pin for motor standby mode
* 1 PWM pin for motor speed control (For more accurate motor control, please use 2 PWM pins; one for each side)


### For camera mount control
* 2 PWM pins for Servo motor control (Each for tilt and pan)


### For Ultrasonic sensors
* 3 pins for echo
* 3 pins for trig

Please check the **operating voltage** for ultrasonic sensors.


### Misc
* 1 pin for status indicator. (We've used pin 13 which is connected to an on-board LED and have used it as a status indicator)

## Communicating with Raspberry Pi
In our prototype, we've used serial to connect RPi with Arduino. We chose this method because it seemed to be the simplest, yet fast way to make a connection between RPI and Arduino. In our design, Arduino both receives power and make serial connection to RPI using RPI's usb port. Our example uses a baud rate of 57,600. Please take a close look at [the official Arduino article](https://www.arduino.cc/en/Serial/Begin), [a guide to serial in Raspberry Pi](https://elinux.org/RPi_Serial_Connection) and [an article about baud rate](https://arduino.stackexchange.com/questions/296/how-high-of-a-baud-rate-can-i-go-without-errors).

* If you encounter an issue with slow response time, it's most likely due to not properly setting the timeout in RPI.
* If you encounter an issue with unrecognizable characters, it's most likely because of different baudrate.
* If it merely doesn't work, please check the port again. Your port might be different from ours and the port for Arduino in RPI can change as well.


## For more information

Please check out the arduino code in [this folder](https://github.com/Rezar/ODBot/tree/master/arduino).
Some information (like ones in README.md) was based on the first prototype, but it should have fairly similar information.

