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

This is the interface to the SD Card. You can use any module that allows you to connect SD card. The one that I use includes level converters and voltage regulators. If you use one that does not, do not connect a voltage greater than 3.3v. If you do, you will damage the SD card. Most adapters connect the pins pins directly to the SD code. For the interface I am using, you must connect 5v to VCC, or the SD card adapter will not work.

The connections are as follows:

* MISO to GP4
* CS to GP5 (You can connect this pin to ground, since there is only one SPI device. The pin can be repurposed for other things)
* SCK to GP6
* MOSI TO GP7
* VCC to +5v
* GND to Ground

#### I/O Expansion Module

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/MCP23017.png" width = "400px" >

The connections are as follows:

* VCC to +3.3v
* GND to Ground
* SDA to GP20
* SCL to GP21
* INTA to GP19 (This can be disconnected. It is currently not being used by the firmware)
* INTB to GP18 (This can be disconnected. It is currently not being used by the firmware)

#### 1602A LCD Module

2 Pack HD44780 1602 LCD Display Module DC 5V 16x2 Character Blue Blacklight
Visit the LGDehome Store

https://www.amazon.com/dp/B079M3GWFG

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/LCD.jpg" width = "400px" >

#### 10K Trimmer Pot

Any potentiometer will do, as long as it is 10K. This is for the contrast
control on the LCD. If you are not using the LCD, you don't need to get
the potentiometer.

DGZZI 10k Trim Potentiometer 8PCS Breadboard Trim Potentiometer with Knob 
for Arduino Raspberry Pi 3386MP-103 3Pins 0-10K Ohm

https://www.amazon.com/dp/B07ZYVS2W6?ref=ppx_yo2ov_dt_b_fed_asin_title

#### Jumper Wires

Any kind of wires will do, depending on how you are hooking them up.

#### Audio Amplifier and Speaker

To do sound, we need an amplifier and speaker.

If you want to but one completely assembled, you can get this on Amazon:

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/amp.png" width = "400px" >

WWZMDiB LM386 Mono Audio Amplifier 200 Times Circuit Design with 10K Adjustable Resistor 5~12V

https://www.amazon.com/dp/B0CCJ5G8YR?ref=ppx_yo2ov_dt_b_fed_asin_title

If you want to build the amp yourself, here is a schematic:

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/amp-circuit.png" width = "400px" >

<br>
Speaker can bought on Amazon here:

2 Pack 2" 8ohm 3w Full Range Speakers, DIY Speaker Kit for Replacement Speakers, Complicable with Arduino Speaker

https://www.amazon.com/dp/B0DYDT1KTW?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1

## Wiring Diagram

Below is the wire diagram for my unit. I also have one that only has the Pi
Pico, RS232 interface, and SD card. In this repo I also included the 3D 
models to attach the module with 1mm x 3 mm screws.

<img src="https://github.com/sean-johnston/pico-6502/raw/master/images/raspberry-pi-pico-wiring.png">

