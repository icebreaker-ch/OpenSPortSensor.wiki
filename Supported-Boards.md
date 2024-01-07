This software has been successfully tested on these boards:
- Arduino Sparkfun Pro Micro
- Arduino Nano
- Arduino Pro Mini Atmega 328
- Arduino Pro Mini Atmega 168

Some of the hardware-differences are handled, using C++ Preprocessor-Flags in the [platformio.ini](https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/platformio.ini) file. For example, the HardwareSerial stream object is called `Serial1` on the Sparkfun Pro Micro Board, but `Serial` on other Boards.

So, if you want to build the software on other platforms as PlatformIO, you have to provide the Flags in an appropriate way.