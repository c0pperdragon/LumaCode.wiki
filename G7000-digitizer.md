This board can be installed into a vintage Philips Videopac G7000 game console to create a lumacode representaion of the display. This 
lumacode signal can be processed with a compatible upscaler to deliver a pixel-perfext HDMI display.

The circuitry is quite simple as all video information is available in digitual form, so all that is needed is to serialize the
4-bit color information to lumacode which can be done with a flip-flip and a multiplexer.
 
![G700digitizer](https://github.com/user-attachments/assets/fcc1604a-27c1-4ac1-943d-6ffe6cb374b1)

This is the backside of the main board where the mod board is installed to. As this machine natively only provides a single RF output,
an A/V mod is a good option in any case even when no G7000digitizer is installed. There are quite some resources available online how to do this,
as this is beyond the scope of this documentation.

![Main board](https://github.com/user-attachments/assets/0f11464b-c815-4b5c-8e59-190f16575408)

To installation simple, it is easiest to leave the main board in place. You then need to determine where the main video IC is located, so you can solder the mod board to its underside. I don't know how consistent the board layout is between different revisions.  In any case it must be a 24-pin IC and properly located near the RF modulator. 

![Closeup](https://github.com/user-attachments/assets/f458bf99-93fe-4f16-8a5a-bbc5dffe0779)

