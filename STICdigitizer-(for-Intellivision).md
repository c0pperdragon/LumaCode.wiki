This board can be installed into a vintage Intellivision game console to create a lumacode representation of the display. This 
lumacode signal can be processed with a compatible upscaler to deliver a pixel-perfext digital display.

![frogbog](https://github.com/user-attachments/assets/4281310d-ad89-4307-80e6-dd58b5678445)


## Theory of operation

The circuitry is quite simple as all video information is available in digital form, so all that is needed is to serialize the
5-bit color+sync information to lumacode which can be done with a flip-flop, a multiplexer and some logic gates.
 
## Installation details

Solder the mod board to the underside of the mainboard, just under the STIC chip. Use the "1" marking to get the orientation correct.
Bring out the lumacode signal with some wire and maybe install a permanent RCA socket to the case. 

To avoid using  the RF signal altogether, consider installing an A/V mod. Please refer to other sources on how to do this, as this goes beyond the scope of this documentation.

There is a [great video](https://www.youtube.com/watch?v=12d2WdSuGCs) from Mark showing how to do this installation.

## Fix for sync problems with the OSSC, RetroTINK

Unfortunately, the Intellivision creates a sync signal that some upscalers can not process. The simple STICdigitizer circuit directly uses
this sync to create lumacode from, and these upscalers can also not handle this, either.
But I can provide a possible fix for this using a Raspberry Pi Pico or some clone board with the RP2040 controller. 
These parts can be found pretty cheaply and there are some very small variants that have fewer IO pins, but you only need GPIO0 - GPIO5.

Once you have a Pico, you can install the necessary firmware using any computer like this: Hold the "BOOTSEL" button pressed while plugging 
the board into your computer using a USB cable. The board will then show up as a USB storage device. You just copy the firmware (the .uf2 file) 
into the root folder of this device and that installs the firmware. 

[syncfixer_1_0.zip](https://github.com/user-attachments/files/33532336/syncfixer_1_0.zip)

The Pico board can then be placed close the the STICdigitizer, possibly fixing it to the mainboard with some double-sided tape.

Wiring the Pico to the STICdigitizer requires running a few wires as specified by this table and picture:

Signal      | STICdigitizer location | Pi Pico pins 
----------- | ---------------------- | ------------
GND         | Pin 1                  | GND 
+5V         | Pin 20                 | VBUS
CSYNC       | denoted side of R3     | GP0
LUMACODE    | denoted side of R4     | GP1 - GP5

<img width="379" height="708" alt="syncfix" src="https://github.com/user-attachments/assets/c8421996-be06-4448-b759-02d58dbd40fa" />

All 5 pins GP1 - GP5 need to be connected together because a single pin is not powerful enough to pull the lumacode output sufficiently 
down to create the necessary sync pulse. 5 pins together are not yet perfect, but probably good enough.


## Details on color encoding

The Intellivision uses a 16-color palette so every pixel needs 4 bits to encode its color. This is done by two lumacode samples, the first encodes the two most significant bits, the second sample the two least significant bits. Assignment of colors to these indizes are given by this table:

Index | Color        | RGB value used RGBtoHDMI
----- | ------------ | -------------------------------
0     | Black        | 000000
1     | Blue         | 002dff
2     | Red          | ff3e00
3     | Tan          | c9d464
4     | Dark Green   | 00780f
5     | Green        | 00a720
6     | Yellow       | faea27
7     | White        | fffcff
8     | Gray         | a7a8a8
9     | Cyan         | 5acbff
10    | Orange       | ffa600
11    | Brown        | 3c5800
12    | Magenta      | ff3276
13    | Light Blue   | bd95ff
14    | Yellow-Green | 6ccd30
15    | Purple	     | c81a7d
