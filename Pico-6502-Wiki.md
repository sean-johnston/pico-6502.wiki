Welcome to the  wiki for the fork of the pico-6502!

This is a fork of the project at [https://github.com/jfoucher/pico-6502](https://github.com/jfoucher/pico-6502)

That project emulated the 65C02, and by default, ran a version of TaliForth, hard-coded into the firmware. You could run a different program, by encoding an array with the ROM image, and using that to execute the ROM. To me, it seemed very limiting.

I had watched Ben Eater's videos on the his breadboard 6502 computer. I wanted to play around with the 6502, but I didn't want to use EEPROMs burn the images, every time I wanted to change something. I thought that I could use a micro-controller, to emulate the ROM. That way I could send the ROM to the micro-controller, and have the 6502 access the micro-controller like a ROM. I saw that there would be a challenge to get the timing right, and the micro-controller may not be able to react to the memory requests fast enough. I would have to make the processing run at a slower speed.

I then found this project, to emulate a 65C02. I saw that I could add some hardware, to allow load a ROM, and executing it.

# Serial Interface

The original emulator used the Pico's USB port for communicating with emulator. At the Pico level you can use printf to output to the serial port, and getch to read from the keyboard. In the emulator you could send a character out to memory location $F001, and read a key from memory location $F004.

I found that if I reset the Pico or power cycled it, I would lose my serial connection. I decided to use a serial interface, connected to UART0, of the Pico. I used a MAX2323 breakout to connect a USB serial adapter. This breakout had a 9 pin DB9 connector. I would disconnect the serial cable, when I was not using it. I also didn't lose the connection, unless I disconnected it from the USB port.

I connected it to GPIO 0 and 1, and enabled UART0 in the CMakeList.txt file. The input and output would be mirrored in both UART0 and the Pico USB connector.

Refer to the [Hardware Page](Hardware#TTL_To_RS232_Interface) for more information about the hardware.

# Selectable ROMs

## SD Card Interface

Before I would be able to select ROMs, I needed to a file system. I could add an SD card interface, that will allow me to read and write to an SD card. I had a good SD card breakout box, that I had used for projects on the Arduino. I found a wiring diagram and a library to communicate with the device. The no-OS-FatFS-SD-SPI-RPi-Pico library seemed to work for me. I would need to modify it later, to work with the Pico 2.

Refer to the [Hardware Page](Hardware#SD Card Module) for more information about the hardware.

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

# Extended Basic I/O

Aside from the output and input of characters to and from the terminal, I added some additional basic I/O. This would assist in allowing the emulator to do things like loading and saving files to the SD card, listing the files on the SD card, and deleting files on the SD card.

## Addition Basic I/O Memory Location

Aside from the out character ($F001) and in character ($F004), there  are other memory locations for sending data to the PI Pico to be processed. The following list of memory location are used:

* $F001 (61441) - Output character\
* $F002 (61442) - File Mode - This set the mode that the data that the PI Pico will be expecting to read or write.
* $F003 (61443) - File Out Data - This is the location that the data will be sent, to the PI Pico, if the file mode is set expect it.
* $F004 (61444) - Input character
* $F005 (61445) - File In Data - This is the location that the data will be read, from the PI Pico, if the file mode is set to send data.
* $F006 (61446) - Debug I/O Enable - If this location is set to 1, debug information is output for I/O operations. (I may extend this to have debug levels)
* $F007 (61447) - LCD State - This location can be read, to determine if the LCD is installed. This is set from the configuration file. It is mostly used by Microsoft BASIC to determine whether to initialize the LCD. If the LCD is not install, BASIC will hang. (May need to have a different way to determine this)
* $F008 (61448) - Low byte for sound (More about this later)
* $F009 (61449) - High byte for sound (More about this later)

## File Modes

By setting the File Mode, you have the PI Pico behave different way for different data. The File Modes are as follows:

* $00 (0) - File Mode Idle - Resets all buffers and go into an idle mode. This is useful to get the Basic I/O to a known state.
* $FF (255) - Set the file name to use - The Pico is expecting at $F003 (61443), a byte with the length of the filename, and a number of bytes, of that length, for the filename. This can also include a directory path.
* $FE (254) - Send The Save Data - The  Pico is expecting a byte containing the high byte of the length of the data, a byte containing the low byte of the length of the data, and the number of bytes of data to follow.
* $FD (253) - Save The Data - If there is a filename set, and data sent, the an attempt to save the file is made. A result code is set is location $F003 (61443). This can be read after the operation. If it is zero, it was successful. If it is not, there was an error.
* $FC (252) - Read The Data - If there is a filename set, $F005 (61445) will be setup to read data from the file of the filename. If the operation failed, a non-zero value will be in location $F003 (61443). If the value is zero, there will be data available. The first byte is the high byte of the length of the data. The next byte is the low byte of the length of the data. The a number of bytes follow until you reach the end of the length. If data is read after the length, zero is returned, and an error code is stored in $F003 (61443).
* $FB (251) - Catalog - This returns the catalog of the data directory. If a filename is specified with $FF (255), a directory path is used. $F005 (61445) will be setup to read data from the catalog. If the operation failed, a non-zero value will be in location $F003 (61443). If the value is zero, there will be data available. The first byte is the high byte of the length of the data. The next byte is the low byte of the length of the data. The a number of bytes follow until you reach the end of the length. If data is read after the length, zero is returned, and an error code is stored in $F003 (61443)
* $FA (250) - Delete A File - This deleted the file specified from the data directory, including a path, if specified.

## Setting The Filename

Before saving, loading, deleting, and optionally the cataloging, you need to set the filename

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
