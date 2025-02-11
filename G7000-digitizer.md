This board can be installed into a vintage Philips Videopac G7000 game console to create a lumacode representation of the display. This 
lumacode signal can be processed with a compatible upscaler to deliver a pixel-perfext HDMI display.

The circuitry is quite simple as all video information is available in digitual form, so all that is needed is to serialize the
4-bit color information to lumacode which can be done with a flip-flip and a multiplexer.
 
![G700digitizer](https://github.com/user-attachments/assets/fcc1604a-27c1-4ac1-943d-6ffe6cb374b1)

This is the backside of the main board where the mod board is installed to. As this machine natively only provides a single RF output,
an A/V mod is a good option in any case even when no G7000digitizer is installed. There are quite some resources available online how to do this,
as this is beyond the scope of this documentation.

![Main board](https://github.com/user-attachments/assets/0f11464b-c815-4b5c-8e59-190f16575408)

To keep the installation simple, it is easiest to leave the main board in place. You then need to determine where the main video IC is located, so you can solder the mod board to its underside. I don't know how consistent the board layout is between different revisions.  In any case it must be a 24-pin IC and properly located near the RF modulator. The mod board denotes pin 1 and the other pins are numbered in clockwise order (because it is mounted to the underside). You can check if you have the correct IC and orientation, see that pin 14 is GND, pin 28 is +5V and pin 1 is CLK (which will show on a multimeter as a voltage somewhere in between). Solder the contacts of the mod board marked with white boxes to the main board. 

In addition, two signals (VIDEO and CSYNC) need to be taken from the PAL encoder IC which should also be nearby. See the picture about how to do that. To make sure you find the correct IC and it orientation even with a slightly different mainboard layout, you can check signal continuity from the video chip to this 16-pin IC on the following pins: 18,19,20 to 10,13,12 . Again remember that the pin numbering in clockwise because you look at the underside.
Solder wires from the VIDEO1 pad to pin 11 of the PAL encoder, and from CSYNC1 to pin 8. 

The lumacode signal and its GND can be taken from the LUM anbd GND pads and brought out of the case using some RCA connector (I propose a black one).

![Closeup](https://github.com/user-attachments/assets/f458bf99-93fe-4f16-8a5a-bbc5dffe0779)

