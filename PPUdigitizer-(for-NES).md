The PPUdigitizer is a small modification board for the NES game console. It will passively listen to the data transfer between the PPU and the rest of the system and reconstructs the screen information in a semi-digital form. This can be upscaled with a Lumacode-compatible upscaler to pixel perfect HDMI.

![mario](https://github.com/c0pperdragon/LumaCode/assets/10912724/da0327cd-5231-4f74-a596-80d5793987c0)

## Compatibility
The current release of the board only supports the PAL variant of the PPU. I will make an NTSC-compatible version as soon as I get hold of an actual NTSC NES.

## Mod kit contents
The mod kit contains the FPGA board and a length of two-write cable to solder it to the RF output jack. 

![kit](https://github.com/c0pperdragon/LumaCode/assets/10912724/15810321-67d4-4165-bfbc-98aa6ad9464e)

## Installation

### Preparation
You need to disassemble the NES to get to the mainboard. Locate the PPU and see where it has the notch so you can install the PPUdigitizer in correct orientation. The PPUdigitizer needs to go to the underside of the mainboard to avoid the need to desolder the original PPU. This will probably even work when you already have a NESRGB installed on the topside.

Put some tape for electric insulation at the target location.

![tape](https://github.com/c0pperdragon/LumaCode/assets/10912724/10c0a7bb-805f-4867-9a32-e3a72d9852d6)

### Placement
Put the holes at the sides of the PPUdigitizer over the corresponding solder points of the PPU. Take care of the orientation. The two extra pads labeled GND and LUM need to be at the opposite end of the notch on the PPU.
  
![placement](https://github.com/c0pperdragon/LumaCode/assets/10912724/9ec50524-508f-4f9a-ba2b-e4fac7cfd404)

### Soldering
Fill the holes with as much solder need to make good contact. You don't need to solder the points that are inside the white rectangle markings (but it does not hurt if you do).   

Attach the two wires of the cable to the GND and LUM pads.

![mounted](https://github.com/c0pperdragon/LumaCode/assets/10912724/5ef996ef-e8ef-4807-b90e-05801798e71e)

### Repurpose the RF connector

As the RF modulator is largely obsolete by now, you can re-purpose its output jack for the Lumacode signal. To do that cut the PCB traces around the contact for the inner connector. Cut your wires to the minimum size required to reach this position.
Then solder the one wire coming from the LUM pad to the point for the inner connector and solder the other wire to some nearby GND point. 

![rfmodulator](https://github.com/c0pperdragon/LumaCode/assets/10912724/806ed9cb-8e65-461c-929a-5736af332ece)

## Details on color encoding

