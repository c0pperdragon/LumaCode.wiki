The VDPdigitizer is a small modification board for the Sega Master System game console. It will re-quantize the RGB signals comming from the Video Display Processor into digital 6-bit RGB values and serialize this to a Lumacode signal.
This can then be upscaled with a Lumacode-compatible upscaler to pixel perfect HDMI.

![capture12](https://github.com/user-attachments/assets/c7ee571f-a287-47e5-ae45-c8d1afcbc2dc)

## Mod kit

The kit consists of a small board and a short length of2-wire cable. 

![modkit](https://github.com/user-attachments/assets/ebf73c17-6c53-4b4c-9999-2d42fb78fdb8)

## Installation

I show the installation in my Master System II. For the original Master System it will be very similiar, but the signals can be found at slightly different places on the VDP. Connect wires from the holes at the edge of the mod board according to this table. It is not necessary to solder everything directly to the graphics chip, but you can use any place that is connected through a trace to the relevant pin. Use a multimeter to find the most convenient point for soldering. Power (GND and 5V) can be taken directly from the voltage regulator.

Signal    |  VDP pin (original) | VDP pin (SMS II)
--        | --                  | -- 
Green     | 28                  | 29
Blue      | 27                  | 28
Red       | 26                  | 27
CS (sync) | 29 ?                | 30
CLK       | 30 ?                | 35

The lumacode output can be wired to the analog RF output socket after cutting its traces to the original circuitry. GND goes to the outer shield and LUM to the inner conductor.

![installation](https://github.com/user-attachments/assets/13b66e01-f2bf-4a17-8d32-73579abb2b64)
