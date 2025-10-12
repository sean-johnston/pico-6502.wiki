Welcome to the  wiki for the fork of the pico-6502!

This is a fork of the project at [https://github.com/jfoucher/pico-6502](https://github.com/jfoucher/pico-6502)

That project emulated the 65C02, and by default, ran a version of TaliForth, hard-coded into the firmware. You could run a different program, by encoding an array with the ROM image, and using that to execute the ROM. To me, it seemed very limiting.

I had watched Ben Eater's videos on the his breadboard 6502 computer. I wanted to play around with the 6502, but I didn't want to use EEPROMs burn the images, every time I wanted to change something. I thought that I could use a micro-controller, to emulate the ROM. That way I could send the ROM to the micro-controller, and have the 6502 access the micro-controller like a ROM. I saw that there would be a challenge to get the timing right, and the micro-controller may not be able to react to the memory requests fast enough. I would have to make the processing run at a slower speed.

I then found this project, to emulate a 65C02. I saw that I could add some hardware, to allow load a ROM, and executing it.

# Serial Interface

The original emulator used the Pico's USB port for communicating with emulator. At the Pico level you can use printf to output to the serial port, and getch to read from the keyboard. In the emulator you could send a character out to memory location $F001, and read a key from memory location $F004.

I found that if I reset the Pico or power cycled it, I would lose my serial connection. I decided to use a serial interface, connected to UART0, of the Pico. I used a MAX2323 breakout to connect a USB serial adapter. This breakout had a 9 pin DB9 connector. I would disconnect the serial cable, when I was not using it. I also didn't lose the connection, unless I disconnected it from the USB port.

I connected it to GPIO 0 and 1, and enabled UART0 in the CMakeList.txt file. The input and output would be mirrored in both UART0 and the Pico USB connector.

Refer to the [Hardware Page](Hardware) for more information able the hardware.

# Selectable ROMs

## SD Card Interface

Before I would be able to select ROMs, I needed to a file system. I could add an SD card interface, that will allow me to read and write to an SD card. I had a good SD card breakout box, that I had used for projects on the Arduino. I found a wiring diagram and a library to communicate with the device. The no-OS-FatFS-SD-SPI-RPi-Pico library seemed to work for me. I would need to modify it later, to work with the Pico 2.

## Selecting ROMs

Once I got the file system working. I modified the code on the Pico, to read a list of ROMs from a file. In the file, I had a description of the ROM, and the start location for the ROMs. Later I would expand what was in the file.

I then converted the TaliForth ROM image from an array, to a binary image, that I sorted on the SD card. I then added this to rom list.

I added code to read from the ROM list, and display a menu of the ROMs. The user would select from the menu, and the ROM would be loaded from the SD card.

I added code to store the ROM image into the memory of the emulator, and start. I commented out the code to that loaded the image from the header file.

I was able to select and run TaliForth.

Note: This Wiki is a work in progress. I will be filling out the information, as I have the time.

# WOZMon

One of the things that Ben Eater did, was to get WOZMon working on his 6502 breadboard computer. I wanted to get it working on the emulator. I downloaded the code from Ben Eater's GitHub page. I modified the input and output to work with the emulator ($F001 for output, and $F004 for input). This reduced the code size down a bit from the original. I compiled it, and included it on the ROMs list. I could now manipulate things in memory and run 6502 programs.

# Microsoft BASIC

One of the things that I wanted to do, is run Microsoft BASIC on the emulator. I had watched the Ben Eater videos of making it work on his 6502 breadboard computer. I cloned that code from Ben Eater's GitHub repo, and created a new version, from watching the videos. I needed to change the BIOS routines, so that they communicated with the I/O in the emulator. Ben Eater was using a 6551 chip to do the terminal I/O. I didn't need any of that code. I just needed the memory locations $F001 and $F004. I had the code similar, without the extra BASIC commands. The only difference was the terminal I/O. 

# Loading And Saving Files On The SD Card

Since I had the SD card, I wanted to have a way to load and save programs to SD card. I decided that the files could be saved in the **data** directory on the SD card.

## Saving A File

## Loading a file

# Cataloging Files On The SD Card

# Deleting Files On the SD Card

# Edit Command

# Expanded I/O

# LCD Display

## LCDCMD And LCDPRINT Commands

# Configuration

## Mapping A Character To A Output Sequence

## Mapping an Input Sequence To A Character
