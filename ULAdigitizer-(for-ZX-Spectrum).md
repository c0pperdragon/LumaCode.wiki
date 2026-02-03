The ULAdigitizer is a small add-on board that can be installed into a ZX Spectrum microcomputer to produce a Lumacode signal. This signal contains all the information of the video screen in a semi-digital form that can be losslessly processed. In conjunction with an RGBtoHDMI upscaler or some other compatible device, this will create a pixel-perfect display.

![screenshot](https://github.com/c0pperdragon/LumaCode/assets/10912724/c44da364-8a31-42c3-aa2d-4a9cce16abaf)

## Mod kit contents

The mod kit comes with a short length of 2-lead wire and an RCA jack for lumacode output that can be mounted to the case. Due to the space constraints inside the ZX Spectrum, this mod requires soldering and you may need to drill a hole in the case if you want to use the provided RCA jack.

![kit](https://github.com/c0pperdragon/LumaCode/assets/10912724/a71ddbc6-f4ae-43cc-86e0-1b86e963d90b)

## Installation

The mod board needs to be installed on the underside of the ZX Spectrum main board with indivdual wires from some of the solder poins of the ULA socket to the corresponding solder pads on the mod board. This can be done easiest by using a longer wire that is cut after soldering each of the connections. The two pads denoted GND and LUM provide the lumacode signal that needs to be wired up to the output jack (GND goes to te outer shielding, LUM to the inner wire). 

![installation](https://github.com/c0pperdragon/LumaCode/assets/10912724/6f29174d-c6c1-4b68-8259-2487a280758d)

The provided output jack can be installed into the case by making only a half-hole in the top and in the bottom case parts. In this way you can still remove the main board from the case even with the RCA jack soldered to it.
Instead of using the extra RCA jack, you can also repurpose the original RF output jack to leave the computer unchanged at the outside (not shown here).

![RCA](https://github.com/c0pperdragon/LumaCode/assets/10912724/3818752f-959e-4808-aaec-725471f1b3fc)

## Details on color encoding

When connecting the new "lumacode" signal to a normal composite or mono video monitor or TV, you will get a grayscale picture where instead of each original pixel, you get two sub-pixels in one of 4 gray levels. I designed the encoding in a way that the average luminance of both sub-pixels roughly resembles the luminance of the original picture.

first half-pixel | second half-pixel | ZX Spectrum color | color name | RGB values used by RGBtoHDMI
-- | -- | -- | -- | --
0 | 0 | 0 | black | 000000
0 | 1 | 8 | black 2 | 000000
0 | 2 | 9 | light blue | 0000ff
0 | 3 | 3 | dark purple | d700d7
1 | 0 | 1 | dark blue | 0000d7
1 | 1 | 2 | dark red | d70000
1 | 2 | 11 | light purple | ff00ff
1 | 3 | 5 | dark cyan | 00d7d7
2 | 0 | 10 | light red | ff0000
2 | 1 | 4 | dark green | 00d700
2 | 2 | 13 | light cyan | 00ffff
2 | 3 | 14 | light yellow | ffff00
3 | 0 | 12 | light green | 00ff00
3 | 1 | 6 | dark yellow | d7d700
3 | 2 | 7 | gray | d7d7d7
3 | 3 | 15 | white | ffffff
