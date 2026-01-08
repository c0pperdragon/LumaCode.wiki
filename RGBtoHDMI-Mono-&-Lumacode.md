This is a specialized RGBtoHDMI board that is best suited for Lumacode support. In conjunction with a standard Raspberry Pi Zero and the latest software, this gives a complete HDMI upscaling solution for retro machines with monochrome video as well as for machines modded to create Lumacode.

![rgbtohdmi](https://github.com/c0pperdragon/LumaCode/assets/10912724/3355eda7-4e0a-4b31-b67d-a411ec3f882b)

### Quick start guide

These are the steps to get the RGBtoHDMI itself working when you already have a Lumacode-modded machine or a machine with mono output (installation for those are handled on their respective documentation pages).

1. Download and install the latest [software relase](https://github.com/hoglet67/RGBtoHDMI/releases). Installation is done by simply unpacking all the files on a FAT32-formatted microSDcard and putting this into the Pi. For the latest features you can also try to use the newest 
[beta release](https://github.com/IanSB/RGBtoHDMI/releases).
2. Put the RGBtoHDMI board on the 40-pin connector of the Raspberry Pi.
3. Connect a USB power supply and a monitor/TV with a miniHDMI cable to the Pi.
4. Connect your retro machine to the RGBtoHDMI with the provided RCA cable.
5. Turn on everything.
6. Enter the RGBtoHDMI settings menu using the menu button. 
7. Navigate to the profile selection and chose the suitable profile for your machine. Basically every machine that is supported by the RGBtoHDMI is listed here, grouped by manufacturer.
8. In the rare case that there are visual glitches with the initial setup, you can use the "Sampling Menu" to tweak various voltages and timings. 

Full documentation and instructions are found on the [RGBtoHDMI wiki](https://github.com/hoglet67/RGBtoHDMI/wiki).

Note: For wiring up the variant of the RGBtoHDMI with the 6-pin analog input connector, please check these 
[specific instructions](https://github.com/c0pperdragon/LumaCode/wiki/Overview#wiring-up-the-rgbtohdmi).

### Basic on audio support

This board can be retro-fitted with an audio encoder. This will take a mono audio signal from the first ring of the TRRS input jack (the lumacode is taken from the tip of the connector) and allows the Raspberry Pi software to inject the audio signal into the HDMI data stream.
Variants of this board with pre-installed audio encoder are also available on my store.

### Stereo audio modification

If you already have the RGBtoHDMI Mono & Lumacode with mono Audio, you can also modify it to support stero audio input as well. For this you need a cable with a TRRS (tip,ring,ring,sleeve) connector. These contacts need to deliver lumacode, left audio, right audio, ground. Take care to get a cable where the common ground is at the sleeve. There are other cables available where ground is on the second ring instead. These will not work.
Add a wire from the still unconnected pin of the TRRS socket to the solder pad labeled "Right". On the underside of the board is the solder jumper JP8. This is normally closed with a solder blob to allow additional grounding of the sleve when using the normal TRS connector. For use with your new cable, you need to open this jumper by removing the solder.
 
