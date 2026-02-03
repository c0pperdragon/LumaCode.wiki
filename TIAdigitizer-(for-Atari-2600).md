The TIAdigitizer is a small add-on board that can be installed into an Atari 2600 console to produce a Lumacode signal. This signal contains all the information of the video screen in a semi-digital form that can be losslessly processed. In conjunction with an RGBtoHDMI upscaler or some other compatible device, this will create a pixel-perfect display.

![pitfall](https://github.com/c0pperdragon/LumaCode/assets/10912724/5b8f358a-f30c-4cef-9c7f-4e9dd72a12d5)

## Mod kit contents

The mod kit comes with a 2-lead wire and an RCA jack for lumacode output that can be mounted to the case. Everything is designed for a solder-less install. You will need to drill a hole in the case, though.
![TIAdigitizer](https://github.com/c0pperdragon/LumaCode/assets/10912724/cbd9e3a6-e39c-4db2-8a27-92aa1d4a0d98)

## Installation

After taking apart the Atari 2600 to get to the TIA (the chip responsible to generate the graphics), you need to take the chip from the socket. Be careful to not bend any pins. Then insert the mod board (check orientation!) and put the TIA chip back on top.
![installation](https://github.com/c0pperdragon/LumaCode/assets/10912724/f99e1cd0-440a-4bdd-82a7-6d198c65b125)

Then find a way to bring the attached cable to a convenient spot on the case. This may be a bit fiddly when the main board is enclosed in a massive RF shielding, but there are always some slits to bring the cable through.
For ease of installation, the cable can be temporarily detached from the RCA jack so you can fit it into a hole in the case without having to solder anything.

## Audio

For a complete solution you also need to take care of the audio signal which is originally transmitted together with the video signal through the RF cable. This is not part of this mod, as there are many resources available on how to replace the RF output with composite video & audio. Providing composite video as a fallback solution is a good idea anyway, in my opinion.
 
![ports](https://github.com/c0pperdragon/LumaCode/assets/10912724/85070978-df19-478b-b2a3-aff6c3c5be15)
In my installation, the ports are colored as follows: 
* Yellow = Composite Video
* Red = Audio
* Black = LumaCode

## PAL or NTSC

Originally the Atari 2600 can play cartridges that are intended for a different TV standard then what the actual machine is built for. This did result in a non-standard output video signal that a TV may or may not accept. In any case the colors will look completely wrong.

The TIAdigitizer will work for any combination of PAL/NTSC machines and cartridges. The LumaCode signal only contains the logical color numbers, so the actual coloring is done by the upscaler (for example the RGBtoHDMI). By detecting the presence of a 50Hz or 60Hz signal, the upcaler can detect which type of game cartridge is running and can show the colors in the way it was intended by the game developer.

## Details of color encoding

The Atari 2600 can show 128 different colors (16 hues of 8 luminances). This would need 7 bits per pixel to be transfered. But because lumacode will always transfer a multiple of 2 bits (each sample point can have 4 different values), one bit would be wasted. Because the internal data bus aof the Atari allows setting 8 bits into each color register (even if the TIA itself can only use 7 of these), the TIAdigitizer uses a full range of 8 bits for each pixel. This might allow interesting expansions of the color space in the future, but until forther notice, all upscalers should just handle the least significant bit of being always 0.
Overall encoding is straight-forward: 4 consecutive samples are combined to an 8-bit value (higher bits first) that directly represents the Atari color index.

PAL RGB values as used by the RGBtoHDMI
hue| lum:0| 2    | 4    | 6    | 8    | 10   | 12   | 14
-- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
  0|000000|282828|505050|747474|949494|b4b4b4|d0d0d0|ececec
  1|000000|282828|505050|747474|949494|b4b4b4|d0d0d0|ececec
  2|805800|947020|a8843c|bc9c58|ccac70|dcc084|ecd09c|fce0b0
  3|445c00|5c7820|74903c|8cac58|a0c070|b0d484|c4e89c|d4fcb0
  4|703400|885020|a0683c|b48458|c89870|dcac84|ecc09c|fcd4b0
  5|006414|208034|3c9850|58b06c|70c484|84d89c|9ce8b4|b0fcc8
  6|700014|882034|a03c50|b4586c|c87084|dc849c|ec9cb4|fcb0c8
  7|005c5c|207474|3c8c8c|58a4a4|70b8b8|84c8c8|9cdcdc|b0ecec
  8|70005c|842074|943c88|a8589c|b470b0|c484c0|d09cd0|e0b0e0
  9|003c70|1c5888|3874a0|508cb4|68a4c8|7cb8dc|90ccec|a4e0fc
 10|580070|6c2088|803ca0|9458b4|a470c8|b484dc|c49cec|d4b0fc
 11|002070|1c3c88|3858a0|5074b4|6888c8|7ca0dc|90b4ec|a4c8fc
 12|3c0080|542094|6c3ca8|8058bc|9470cc|a884dc|b89cec|c8b0fc
 13|000088|20209c|3c3cb0|5858c0|7070d0|8484e0|9c9cec|b0b0fc
 14|000000|282828|505050|747474|949494|b4b4b4|d0d0d0|ececec
 15|000000|282828|505050|747474|949494|b4b4b4|d0d0d0|ececec

NTSC RGB values as used by the RGBtoHDMI
hue| lum:0| 2    | 4    | 6    | 8    | 10   | 12   | 14
-- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
  0|000000|404040|6c6c6c|909090|b0b0b0|c8c8c8|dcdcdc|ececec
  1|444400|646410|848424|a0a034|b8b840|d0d050|e8e85c|fcfc68
  2|702800|844414|985c28|ac783c|bc8c4c|cca05c|dcb468|ecc878
  3|841800|983418|ac5030|c06848|d0805c|e09470|eca880|fcbc94
  4|880000|9c2020|b03c3c|c05858|d07070|e08888|eca0a0|fcb4b4
  5|78005c|8c2074|a03c88|b0589c|c070b0|d084c0|dc9cd0|ecb0e0
  6|480078|602090|783ca4|8c58b8|a070cc|b484dc|c49cec|d4b0fc
  7|140084|302098|4c3cac|6858c0|7c70d0|9488e0|a8a0ec|bcb4fc
  8|000088|1c209c|3840b0|505cc0|6874d0|7c8ce0|90a4ec|a4b8fc
  9|00187c|1c3890|3854a8|5070bc|6888cc|7c9cdc|90b4ec|a4c8fc
 10|002c5c|1c4c78|386890|5084ac|689cc0|7cb4d4|90cce8|a4e0fc
 11|003c2c|1c5c48|387c64|509c80|68b494|7cd0ac|90e4c0|a4fcd4
 12|003c00|205c20|407c40|5c9c5c|74b474|8cd08c|a4e4a4|b8fcb8
 13|143800|345c1c|507c38|6c9850|84b468|9ccc7c|b4e490|c8fca4
 14|2c3000|4c501c|687034|848c4c|9ca864|b4c078|ccd488|e0ec9c
 15|442800|644818|846830|a08444|b89c58|d0b46c|e8cc7c|fce08c
