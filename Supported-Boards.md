This software has been successfully tested on these boards:
- Arduino Sparkfun Pro Micro
- Arduino Nano
- Arduino Pro Mini Atmega 328
- Arduino Pro Mini Atmega 168 (tiny projects only)

Some of the hardware-differences are handled, using C++ Preprocessor-Flags in the [platformio.ini](https://github.com/icebreaker-ch/OpenSPortSensor/blob/main/platformio.ini) file. For example, the HardwareSerial stream object is called `Serial1` on the Sparkfun Pro Micro Board, but `Serial` on other Boards.

So, if you want to build the software on other platforms than PlatformIO, you have to provide the Flags in an appropriate way.

Not all boards support the same capabilities on all pins. E.g. the Arduino Sparkfun Pro Micro provides a PCI (Pin Change Interrupt) on pins 8, 9, 10, 14, 15 and 16 and if you want to use Software-Serial for the SPort-communication, you have to choose one of these pins for the connection to the receiver.

Differences also exist for the I2C Ports. The Arduino Pro Micro uses Pins D2 and D3 for SDA and SCL whereas on most other boards the same signals are on A4 and A5.


Here my recommendations for pin assignment for the boards I tested:

| Signal | Usage         | Pro Micro | Pro Mini | Nano |
| ---    | ---           | ---       | ---      | ---  |
|RX      |Hardware Serial| RX1       | RXD      | RX0  |
|TX      |               | TX1       | TXD      | RXD  |
|RX/TX   |Software Serial| D8        | D8       | D8   |
|SDA     |I2C Bus        | D2        | ADC4     | A4   |
|SCL     |               | D3        | ADC5     | A5   |

Please refer to the Pinout-Diagrams for your specific board.
## Where is the ESP32 support?
* The differences between the EPS32 and the Atmel Atmega processors are too big. To really have a support for such different CPU architectures, I would have to insert a lot of conditional compiling statements (`#ifdef`) into the code, which I don't want to do.
* The ESP32 boards have a 3.3V logic, so you have to put a level converter, at least between the RC Receiver (5V or more) and the ESP32
* Software Serial is not easy supported (you need an external Library for doing that). To connect them to a Receiver (3 Pins and inverted logic), you need the described RS232 Inverter.
* The ESP32 board is quite bigger than the Atmel boards, if you have little space in your model.