The PPUdigitizer is a small modification board for the NES game console. It will passively listen to the data transfer between the PPU and the rest of the system and reconstructs the screen information in a semi-digital form. This can be upscaled with a Lumacode-compatible upscaler to pixel perfect digital signal.

![mario](https://github.com/c0pperdragon/LumaCode/assets/10912724/da0327cd-5231-4f74-a596-80d5793987c0)

## Compatibility
The current release of the board supports the PAL variants of the PPU, as well as most NTSC variants. NTSC support was developed and tested with the most common 2C02G. When the board detects NTSC, it assumes this PPU type and expects some very specific (buggy) behaviour. In case of other NTSC variants, where this behaviour is different (not buggy anymore), some visual glitches may appear. I expect this to happen for example in the game Bubble Bobble when more than 4 objects (players, enemies, bubbles) are on the same horizontal line. 

## Use alongside a NESRGB
The board can be installed alongside an existing NESRGB installation. But for NTSC machines, you need to disable the sync fix feature 
of the NESRGB, as it will interfere with the working of the PPUdigitizer and causes it to show garbage data. 
Since version 5 of the NESRGB, the synx fix can be disabled from the menu, for earlier models with a solder jumper (J10).

## Mod kit contents
The mod kit contains the FPGA board and a length of two-write cable to solder it to the RF output jack. 

![kit](https://github.com/c0pperdragon/LumaCode/assets/10912724/15810321-67d4-4165-bfbc-98aa6ad9464e)

## Installation

### Preparation
You need to disassemble the NES to get to the mainboard. Locate the PPU and see where it has the notch so you can install the PPUdigitizer in correct orientation. The PPUdigitizer will go to the underside of the mainboard to avoid the need to desolder the original PPU. This will probably even work when you already have a NESRGB installed on the topside.

Put some tape for electric insulation at the target location.

![tape](https://github.com/c0pperdragon/LumaCode/assets/10912724/10c0a7bb-805f-4867-9a32-e3a72d9852d6)

### Placement
Put the holes at the sides of the PPUdigitizer over the corresponding solder points of the PPU. Take care of the orientation. The two extra pads labeled GND and LUM need to be at the opposite end of the notch on the PPU.
  
![placement](https://github.com/c0pperdragon/LumaCode/assets/10912724/9ec50524-508f-4f9a-ba2b-e4fac7cfd404)

### Soldering
Fill the holes with as much solder needed to make good contact. You don't need to solder all the pins. In the first board revision, those pins are marked with white rectangles. Later revisions (the ones with a larger central chip) show all pins with rectangles that do need to be soldered. If you are unsure, just solder all 40 pins.

Attach the two wires of the cable to the GND and LUM pads.

![mounted](https://github.com/c0pperdragon/LumaCode/assets/10912724/5ef996ef-e8ef-4807-b90e-05801798e71e)

### Repurpose the RF connector

As the RF modulator is largely obsolete by now, you can re-purpose its output jack for the Lumacode signal. To do that cut the PCB traces around the contact for the inner connector. Cut your wires to the minimum size required to reach this position.
Then solder the one wire coming from the LUM pad to the point for the inner connector and solder the other wire to some nearby GND point. 

![rfmodulator](https://github.com/c0pperdragon/LumaCode/assets/10912724/806ed9cb-8e65-461c-929a-5736af332ece)

### Alternative way of install
If you prefer a solution where the PPUdigitzer can be removed again more easily, you can watch  
[Adrian Black's video](https://www.youtube.com/watch?v=w2LMjfoVHtE) on this topic. But here the installation process is more difficult as it
requires desoldering the PPU first.

## Extra palettes for the RGBtoHDMI

The current software for the RGBtoHDMI comes with one palette for the NES. If you want to have more options, you can install these additional palettes from this archive:
[rgbtohdmi-nes-palettes.zip](https://github.com/user-attachments/files/36216318/rgbtohdmi-nes-palettes.zip)

Copy the files from the .ZIP directly onto the root directory of the SDcard holding the RGBtoHDMI software. The files should directly go into the palettes folder, as they are already organized that way.

## Details on color encoding

For every pixel of the NES, the Lumacode signal contains 3 samples. With 4 luma levels per sample this gives 64 possible combinations that repesent an index in the NES palette. 

A lesser known feature of the NES are the 3 color emphasis bits by which the programmer can additionally modify these colors by boosting either of the R,G,B channels. This emphasis bits are normally used to affect the whole screen so it is not necessary to transfer it on a per-pixel basis. Conveniently, several of the 64 colors indizes only show a black color, so these values can be used to modify the emphasis bits. The modified bits will be in effect until further modification.

Emphasis is calculated using the default RGB values in this way: For any active emphasis bit, the corresponding color channel gets boosted by a factor of 1.2 and the other two channels get diminished by a factor of 0.65. If multiple bits are active, the effects are cumulative. So for example if R and G are emphasised, the R and G channels are multiplied by 1.2*0.65 = 0.78 and B is multiplied by 0.42. If all three bits are set, all channels are multiplied by 0.51.

This is the full encoding scheme. All colors with RGB values 000000 are always just black, regardless of the emphasis bits.  

sample 1 | sample 2 | sample 3 | raw index | NES color  | emphasis  | default RGB
-------- | -------- | -------- | --------- | ---------- | --------- | -----------
0        | 0        | 0        | 0         | blanking   | off       | 000000
0        | 0        | 1        | 1         | blanking   | B         | 000000
0        | 0        | 2        | 2         | blanking   | G         | 000000
0        | 0        | 3        | 3         | blanking   | GB        | 000000
0        | 1        | 0        | 4         | blanking   | R         | 000000
0        | 1        | 1        | 5         | blanking   | R B       | 000000
0        | 1        | 2        | 6         | blanking   | RG        | 000000
0        | 1        | 3        | 7         | blanking   | RGB       | 000000
0        | 2        | 0        | 8         | 00         | unchanged | 59595f
0        | 2        | 1        | 9         | 01         | unchanged | 00008f
0        | 2        | 2        | 10        | 02         | unchanged | 18008f
0        | 2        | 3        | 11        | 03         | unchanged | 3f0077
0        | 3        | 0        | 12        | 04         | unchanged | 550055
0        | 3        | 1        | 13        | 05         | unchanged | 550011
0        | 3        | 2        | 14        | 06         | unchanged | 550000
0        | 3        | 3        | 15        | 07         | unchanged | 442200
1        | 0        | 0        | 16        | 08         | unchanged | 333300
1        | 0        | 1        | 17        | 09         | unchanged | 113300
1        | 0        | 2        | 18        | 0A         | unchanged | 003311
1        | 0        | 3        | 19        | 0B         | unchanged | 004444
1        | 1        | 0        | 20        | 0C         | unchanged | 004466
1        | 1        | 1        | 21        | 0D, border | unchanged | 000000
1        | 1        | 2        | 22        | 10         | unchanged | aaaaaa
1        | 1        | 3        | 23        | 11         | unchanged | 0044dd
1        | 2        | 0        | 24        | 12         | unchanged | 5511ee
1        | 2        | 1        | 25        | 13         | unchanged | 7700ee
1        | 2        | 2        | 26        | 14         | unchanged | 9900bb
1        | 2        | 3        | 27        | 15         | unchanged | aa0055
1        | 3        | 0        | 28        | 16         | unchanged | 993300
1        | 3        | 1        | 29        | 17         | unchanged | 884400
1        | 3        | 2        | 30        | 18         | unchanged | 666600
1        | 3        | 3        | 31        | 19         | unchanged | 336600
2        | 0        | 0        | 32        | 1A         | unchanged | 006600
2        | 0        | 1        | 33        | 1B         | unchanged | 006655
2        | 0        | 2        | 34        | 1C         | unchanged | 005588
2        | 0        | 3        | 35        | 1D, ?E, ?F | unchanged | 080808
2        | 1        | 0        | 36        | 20         | unchanged | eeeeee
2        | 1        | 1        | 37        | 21         | unchanged | 4488ff
2        | 1        | 2        | 38        | 22         | unchanged | 7777ff
2        | 1        | 3        | 39        | 23         | unchanged | 9944ff
2        | 2        | 0        | 40        | 24         | unchanged | bb44ee
2        | 2        | 1        | 41        | 25         | unchanged | cc5599
2        | 2        | 2        | 42        | 26         | unchanged | dd6644
2        | 2        | 3        | 43        | 27         | unchanged | cc8800
2        | 3        | 0        | 44        | 28         | unchanged | bbaa00
2        | 3        | 1        | 45        | 29         | unchanged | 77bb00
2        | 3        | 2        | 46        | 2A         | unchanged | 22bb22
2        | 3        | 3        | 47        | 2B         | unchanged | 22bb77
3        | 0        | 0        | 48        | 2C         | unchanged | 22bbcc
3        | 0        | 1        | 49        | 2D         | unchanged | 444444
3        | 0        | 2        | 50        | 30         | unchanged | eeeeee
3        | 0        | 3        | 51        | 31         | unchanged | 99ccff
3        | 1        | 0        | 52        | 32         | unchanged | aaaaff
3        | 1        | 1        | 53        | 33         | unchanged | bb99ff
3        | 1        | 2        | 54        | 34         | unchanged | dd99ff
3        | 1        | 3        | 55        | 35         | unchanged | ee99dd
3        | 2        | 0        | 56        | 36         | unchanged | eeaaaa
3        | 2        | 1        | 57        | 37         | unchanged | eebb99
3        | 2        | 2        | 58        | 38         | unchanged | eedd88
3        | 2        | 3        | 59        | 39         | unchanged | bbdd88
3        | 3        | 0        | 60        | 3A         | unchanged | 99dd99
3        | 3        | 1        | 61        | 3B         | unchanged | 99ddbb
3        | 3        | 2        | 62        | 3C         | unchanged | 99ddee
3        | 3        | 3        | 63        | 3D         | unchanged | aaaaaa
