The Pico-6502 allows configuration of the aspects of the system. This is done with configuration files. Here are some of the features:

* The user has an option to select what configuration files to use, when the unit starts up.
* Common configurations can be stored in a file, and included by other files.
* You can define values that can be used for conditionals or substitutions.
* You can have conditionals blocks, depending on values that are set.
* You can substitute values into the configuration, depending on values that are defined.

# Special Characters Used In Configuration

The following are special characters configuration file:

* Asterisk '*' - This is used for comments. When the configuration parser see an an asterisk, everything after it is ignored.
* Carat '^' - This is used in the character sequences to indicate an escape character.

# Configuration List File

If the file *config-list.txt* exists, it will be loaded, and a menu is display to select the configuration file that you want. If this file does not exist, the *config.txt* file will be used.

An example of a file would be the following:

    First Configuration,config.txt
    Second Configuration,config2.txt

* The first part of the line is the description that is displayed in the menu.
* The second part of the line is the file that will be read for the configuration

# Configuration File

The configuration files contain the configuration for the device. You can set some things to automatic. 

If the config-list.txt file is not found, the system looks for the config.txt file, and reads that

If the file does not exist, the defaults are used:

## ROM-FILE

    ROM-FILE=roms.txt (Default roms.txt)

## Serial Flow Control.

Flow control allow the Pico to tell the terminal to stop sending data, when it is sending to much. When it's keyboard buffer is full, it will tell the terminal to stop sending. Once the buffer has more room, it tells the terminal to continue sending. 

    SERIAL-FLOW=0

Values are:

* 0 = Auto (Default)
* 1 = None
* 2 = RTS/CTS
* 3 = XON/XOFF

## LCD Installed State

This lets the system know if the LCD Display is installed. This prevents the programs from trying to access it, if it is not there. This could cause the program to hang, if it is not there.

    LCD-INSTALLED=1

The values are as follows:

* 0 = No (Default)
* 1 = Yes

## Sound Pins

The device has the ability to play three tones, with the proper hardware attached. This hardware attaches to some of the Picos GPIO pins. The configuration would be as follows

    SOUND1-PIN=28
    SOUND2-PIN=27
    SOUND3-PIN=26

* SOUND1-PIN is Pin to use for sound 1. Default 28. Set to 0 to disable.
* SOUND2-PIN is Pin to use for sound 2. Default 26. Set to 0 to disable.
* SOUND3-PIN is Pin to use for sound 3. Default 25. Set to 0 to disable.

## I/O Emulation

This is the mode that will be used for I/O emulation. The default is 0 (automatic). If the default is used, the device attempts to initialize the external I/O board. If it fails, it reverts to 1 (None).

    IO-EMULATION=0

I/O Emulation
* 0 = Auto
* 1 = None
* 2 = Full 6522 (VIA) support (Future) (Pico GPIO)
* 3 = I/O Only (Pico GPIO)
* 4 = Full 6522 (VIA) support (Future) (Expansion Board)
* 5 = I/O Only (Expansion Board)

## I/O Pins if Pico GPIO for VIA

If we are using the Pico's GPIO, You can specify the pins that translate into the Port A and Port B I/O. If this is section is not specified, not pins will be defined.

Specify whether the pin is a VIA pin or not for the Pi Pico. Values are:
* VIA - VIA I/O pin
* RESERVED - Pin is used by something else

The VIA pins start with PA0, going up to PA7. The next pin is PB0, going up to 
PB7. If there is more VIA pins specified than actual pins, they are ignored. If
you don't have 16 VIA pins, the rest are not assigned to a pin on the Pi Pico.

    GPIO-0=RESERVED  * Serial RX
    GPIO-1=RESERVED  * Serial TX
    * --             * GND
    GPIO-2=RESERVED  * Serial CTS
    GPIO-3=RESERVED  * Serial RTS
    GPIO-4=RESERVED  * SD Card MISO
    GPIO-5=RESERVED  * SD Card CS
    * --             * GND
    GPIO-6=RESERVED  * SD Card SCLK
    GPIO-7=RESERVED  * SD Card MOSI
    GPIO-8=VIA       * PA0
    GPIO-9=VIA       * PA1
    * --             * GND
    GPIO-10=VIA      * PA2
    GPIO-11=VIA      * PA3
    GPIO-12=VIA      * PA4
    GPIO-13=VIA      * PA5
    * --             * GND
    GPIO-14=VIA      * PA6
    GPIO-15=VIA      * PA7
    *-------------------------------
    GPIO-16=VIA      * PB0
    GPIO-17=VIA      * PB1
    * --             * GND
    GPIO-18=VIA      * PB2
    GPIO-19=VIA      * PB3
    GPIO-20=VIA      * PB4
    GPIO-21=VIA      * PB5
    * --             * GND
    GPIO-22=VIA      * PB6
    * --             * RUN
    GPIO-26=VIA      * PB7
    GPIO-27=RESERVED * Unused
    * --             * GND
    GPIO-28=RESERVED * Unused
    * --             * VREF
    * --             * 3V3
    * --             * EN
    * --             * GND
    * --             * VSYS
    * --             * VBUS

## <a name="mapping-output-chars"></a>Mapping Output Characters

You can map characters between 1 and 255 to characters sequences, such as Unicode characters or ANSI character sequences.

For each mapping add an entry with a key beginning with "OUT_MAP_" followed by the ASCII value of the key to map. If you put
a '$' before the ASCII value, it will be interpreted as a hexidecimal number. This is then followed by an equal sign.

Example: Mapping the 160 in hex would be OUT_MAP_$A0=, or in decimal OUT_MAP_160=.

You can specify 3 different sequences:

### Comma delimited sequences

This is a sequence of decimal or hex values for the sequence. If you put a '$' in front of
the number, it will be treated as a hex number. An example is above.

### Unicode character

This is the unicode value which will be translated to a UTF-8 sequences. To specify it, put a U as
the first character.

Examples:
* OUT_MAP_200=UE0F0 will map the unicode E0F0 to the decimal character 200 decimal.
* OUT_MAP_$C8=UE0F0 will map the unicode E0F0 TO the hex character C8, which is 200 decimal.

An example of mapping the characters to Unicode for the Commodore characters set is in the config.txt in the SD card image. 
You need to use the C64 Pro Mono font, in your terminal, to see the font.

### ANSI escape sequence

If you put '^' as the first character it will translate it as an ANSI escape sequence. The '^'
is translated as the escape character.

Example:

    OUT_MAP_$1C=^[31m

This will map the forground color red to hex ASCII character 1C.

If you put '|' (pipe characters) in a ANSI sequence, this will be treated as a parameter in the ANSI sequence. For each
pipe character, the character following the ANSI sequence will be used to fill the parameter.

Example:

If you have the sequence:

    ^[|;|H

and the two character following the sequence is:

    10 and 20

The sequence will be sent out as:

    ^[10;20H

### Alternate Output Mappings

You can specify an alternate maps by the following;

OUT_MAP_\<mapped character\>:\<mapping set\>=\<mapping\>

Examples:

* OUT_MAP_$0A:$01=UE0F0
* OUT_MAP_$0A:1=UE0F0
* OUT_MAP_160:1=UE0F0
* OUT_MAP_160:$01=UE0F0

If you what to map the main one, leave off the mapping set, specify 0.

To select the alternate mapping 1, in MS-BASIC, run the following:

PRINT CHR$(0);CHR$(1)

If you want to use the main set, run the following:

PRINT CHR$(0);CHR$(0)

You only need to map the characters that already exist in the main set. If you do not map it in the alternate set, it will use the one in the main set.

Currently, you can not have alternates for input mappings.

## <a name="mapping-input-chars"></a>Mapping Input Characters

You can map a input sequence to a character. This is useful when you want to map a key that outputs a sequence of character, such as cursor keys or other keys that output and ANSI escape sequence. An ANSI sequence starts with an '^', which indicates an escape. To map in input character, do the following:

IN_MAP_<ascii>=<ansi-sequence>

An example is to map the HOME key is as follows:

    IN_MAP_$13=^[1~   * HOME

## <a name="config-directives"></a>Configuration Directives

You can have directives in you configuration file. These are parsed before the actual reading 
of configuration file. This get the file ready to read.

### Directives

The directives are as follows:

* !DEFINE(key,value) - Defines a key/value pair that can be used for conditional or substitutions. If you invoke the key with
a different value, the value will be replaced, with the new value.
* !INCLUDE(filename) - Includes another file into the current file, at this place.
* !IFDEF(key) - If the key is defined, the block between this directive and the !ELSE or !ENDIF will be included in the file.
* !IFNDEF(key) - If the key is not defined, the block between this directive and the !ELSE or !ENDIF will be included in the file.
* !IFEQ(key,value) - If the key is equal to the value, the block between this directive and the !ELSE or !ENDIF will be included in the file.
* !IFNE(key,value) - If the key is not equal to the value, the block between this directive and the !ELSE or !ENDIF will be included in the file.
* !ELSE - The text between this directive and the !ENDIF will be included, if the if condition is false.
* !ENDIF - Terminates the if condition. Must have an equal number of if condition, to match the endif.

You can nest if conditions.

### Substitution

You can substitute values in the define, into the text. You can do this by putting the following in the text:

    ${key-to-define}

key-to-define - The key to a !DEFINE that you did earlier. If a value is not defined, an empty string is substituted.

Example:

If you did the following in early in the code:

    !DEFINE(abc,substitution)

And you did the following text

    This is ${abc} text.

The output would be:

    This is substitution text.


