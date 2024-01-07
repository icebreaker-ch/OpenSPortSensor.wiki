This software has been successfully tested on these boards:
- Arduino Sparkfun Pro Micro
- Arduino Nano
- Arduino Pro Mini Atmega 328
- Arduino Pro Mini Atmega 168

Some of the hardware-differences are handled, using C++ Preprocessor-Flags in the [platformio.ini](https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/platformio.ini) file. For example, the HardwareSerial stream object is called `Serial1` on the Sparkfun Pro Micro Board, but `Serial` on other Boards.

So, if you want to build the software on other platforms as PlatformIO, you have to provide the Flags in an appropriate way.

Not all boards support the same capabilities on all pins. E.g. the Arduino Sparkfun Pro Micro provides a PCI (Pin Change Interrupt) on pins 8, 9, 10, 14, 15 and 16 and if you want to use Software-Serial for the SPort-communication, you have to choose one of these pins for the connection to the receiver.