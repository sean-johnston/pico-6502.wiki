This page describes the hardware used for the Pico 6502 project.

#### Pi Pico

You can use any of the Pi Picos. (Pico, Pico W, Pico 2, Pico 2 W, Pico 2 H)

#### Pi Pico Breakout Board (Optional)

Freenove Breakout Board for Raspberry Pi Pico 1 2 W H WH, Terminal Block 
Shield HAT with Pin Header, GPIO Status LED

https://www.amazon.com/dp/B0BFB53Y2N?ref=ppx_yo2ov_dt_b_fed_asin_title

This a a breakout board that I used to allow connecting the Dupont jumper
wires to the different modules.

#### TTL To RS232 Interface

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/ttl-rs232.jpg" width = "400px" >

This is an interface to connect a RS232 cable to the Pi Pico on UART0. The one that I am
using, has the flow control pins. You can connect the USB serial cable directly to the 
pins if you don't want to do the RS232. You can even just use the Pico USB serial.

Connect the following pins to the following GPIO pin and power. If you use a different TTL to RS232 interface, you may need to swap the RX and TX pins. Sometimes they are marks for interface and other times they are marked for the thing that you are connected to.

The connections are as follows:

* RX to GP0
* TX to GP1
* CTS to GP2 (If you don't have this connector, jumper GP2 to ground. This will allow firmware to auto-sense the handshaking)
* RTS to GP3 (You can leave this disconnected, since it is not used by the firmware. This pin can be repurposed for other things)
* VCC to 3.3v
* GND to Ground

#### SD Card Module

This is the interface to the SD Card. You can use any module that allows you to connect SD card. The one that I use includes level converters and voltage regulators. If you use one that does not, do not connect a voltage greater than 3.3v. If you do, you will damage the SD card. Most adapters connect the pins pins directly to the SD code. For the interface I am using, you must connect 5v to VCC, or the SD card adapter will not work. The PI Pico talks to the SD Card using the no-OS-FatFS-SD-SPI-RPi-Pico library.

The connections are as follows:

* MISO to GP4
* CS to GP5 (You can connect this pin to ground, since there is only one SPI device. The pin can be repurposed for other things)
* SCK to GP6
* MOSI TO GP7
* VCC to +5v
* GND to Ground

#### I/O Expansion Module

The MCP23017 module allow you to extend the GPIO pin, using I2C. This gives you 16 GPIO pins while taking up only 2 GPIO. This I/O is a bit slower than the direct GPIO, on the PI Pico, since it requires more cycles to set them. The module is manipulated by setting and reading registers in the module, via I2C. The I/O can be done with the PI Pico's GPIO pins as well. 

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/MCP23017.png" width = "400px" >

The connections are as follows:

* VCC to +3.3v
* GND to Ground
* SDA to GP20
* SCL to GP21
* INTA to GP19 (This can be disconnected. It is currently not being used by the firmware)
* INTB to GP18 (This can be disconnected. It is currently not being used by the firmware)

#### 1602A LCD Module

The LCD module is connected up to the I/O emulation, either by connecting it to the MCP23017 module, or directly to the PI Pico's GPIO pins, depending on the way the emulator is configured. It is recommended, that if you connect to the Pico's GPIO pins, that you use level shifters or line buffers, to prevent damage to the GPIO pins.

The LCD seems to want +5 volts for the power. This is mostly for the contrast control. If I connect +3.3 volt for contrast, I do not get anything on the display. The display itself may be fine with +3.3 volts, but I have not tested it.

Looking down on the display, from the top, the pins are numbered 1 to 16, from left to right.

The connections are as follows:

* 1 - GND to Ground
* 2 - VDD to +5v
* 3 - VO to center of 10K pot (Contrast. Center with +5 and ground on the outer connectors)
* 4 - RS to PB4
* 5 - RW to PB5 (Read/Write)
* 6 - E to PB6 (Enable)
* 7 - D0 Not connected
* 8 - D1 Not connected
* 9 - D2 Not connected
* 10 - D3 Not connected
* 11 - D4 to PB0
* 12 - D5 to PB1
* 13 - D6 to PB2
* 14 - D7 to PB3
* 15 - A to +5 volts (Anode Back-light voltage)
* 16 - K to Ground (Cathode Back-light ground)

#### 10K Trimmer Pot

Any potentiometer will do, as long as it is 10K. This is for the contrast
control on the LCD. If you are not using the LCD, you don't need to get
the potentiometer.

#### Audio Amplifier and Speaker

If you want to do sound on the PI Pico, you need an amplifier and speaker.

You can get the modules assemble or build the circuit yourself. I used the LM386 Mono Audio Amplifier

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/amp.png" width = "400px" >

If you want to build the amp yourself, here is a schematic:

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/amp-circuit.png" width = "400px" >

The connections are as follows:

* VCC to +3.3 volt or +5 volts
* IN to GP28
* GND to ground
* OUT to speaker

## Wiring Diagram

Below is the wire diagram for my unit. I also have one that only has the Pi
Pico, RS232 interface, and SD card. In this repo I also included the 3D 
models to attach the module with 1mm x 3 mm screws.

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/raspberry-pi-pico-wiring.png">

