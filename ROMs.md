When the device boots up, one of things that is looks for is the roms.txt file. This file contains item that reference the ROM images. It is used to produce a menu, that you can select which ROM to run.

The ROM image will contain the code that be executed when the is selected. The image, when loaded, must extend to the location $FFFF, so that the CPU vectors NMI, RESET, and IRQ are included. The RESET vector contains the address to start executing code.

The roms.txt contains lines with the following information:

* ROM description - The description that will be shown in the menu
* ROM file - The ROM file to load. This is a binary image, and is located in the root of the SD card.
* ROM start - The starting location to load the ROM. It can be a decimal number, or a hexadecimal number, if a '$' is put in front of the address.
* VIA memory location - This is where the registers for the VIA I/O will be in memory. The default is $D000.
* I/O memory location - This is where the registers for the I/O will be in memory. This includes register for character in and out, basic I/O, and sound. The default is $F000.

An example file would be the following:

    * ROM desc.    ,ROM file       ,ROM start    , VIA ,I/O 
    Taliforth      ,forth.bin      ,$8000        ,$D000,$F000
    WOZMon.        ,wozmon.bin     ,$fe00        ,$D000,$F000
    Microsoft Basic,msbasic.bin    ,$a000        ,$D000,$d100
    Hello World    ,hello-world.bin,$ff00        ,$D000,$F000
    Echo           ,echo.bin       ,$ff00        ,$D000,$F000
    LCD Test       ,lcd.bin        ,$fe00        ,$D000,$F000
