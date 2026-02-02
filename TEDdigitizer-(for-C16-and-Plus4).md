The TEDdigitizer is a small modification board for the C16 and Plus/4 home computers. It can be installed by putting it between the TED chip and its socket and connecting the output to the existing RF jack. Using a compatible upscaler (the 
[RGBtoHDMI](https://github.com/hoglet67/RGBtoHDMI/wiki) for example), you get pixel-perfect HDMI. 

## Mod kit contents

The kit contains the FPGA board and a cable with clips for solderless installation.

![kit](https://github.com/user-attachments/assets/3ae9486e-fa1e-4171-a3c2-4725dac24bd0)

## Theory of operation

The TEDdigitizer listens to the digital signals that run between the TED and the rest of the system. From this information it can extrapolate what the TED intends to show on the screen and it creates a lumacode signal that encodes all pixels in a form that then be losslessly upscaled to HDMI. This signal is similar to a standard video signal but color is encoded in a different way. For checking if the TEDdigiitzer itself works, you can feed this lumacode signal into any TV with a standard composite video input. The picture will be black&white with fine vertical stripes that encode the colors.

## Installation in a C16

For this computer an installation is possible without soldering. 
* First remove the TED from the socket and insert the TEDdigitzer instead.
* Connect the provided clip leads to the 2-pin header denoted GND and LUM. 
* Open the metal can of the RF modulator
* Cut the metal strip that connects the inner part of the RF socket with the modulator. This may require a side-cutter as the metal may be quite sturdy. Make sure it is really disconnected.
* Use the clips to connect to the metal shielding (from GND) and to the inner contact of the RF output jack (from LUM). This connection may be a bit unreliable. For proper installation it would be better to use soldering if possible.
* Put the TED chip into the TEDdigitizer  
* When you don't use the clips but can solder the wires instead you can also put back the top of the RF modulator can.

![install](https://github.com/user-attachments/assets/36ad0b5a-499e-47d7-ac3c-efe4eda5486a)

## Installation in a Plus/4

This machine is much more crampted and installation is more complicated and requires soldering and desoldering equipment.
* Take the mainboard out of the machine.
* Take the lid off the can where the TED is located.
* Remove the TED chip. Be careful to remember the correct orientation of the chip.
* Check if the TEDdigitizer can fit in its place. There may be a component (an inductor?) that also needs to be relocated. The LUM/GND output pins of the TEDdigitizer also need to be removed or bent upwards as they will not fit inside the metal shielding.
* Put the TEDdigitzer into the socket. 
* Prepare the RF output jack like for the installation in the C16.
* Solder wires from the GND/LUM holes to the RF output jack. If you want to close the lid of the RF can later, bring the wires through one of the holes. 
* Put the TED into the TEDdigitizer.
* In order to be able to put back the lid of the metal can (also for purposes of heat dissipation) you will need to bend the 
metal strip that is in contact with the TED.

## Details on color encoding

The TED has a color palette of 16 different hues, each with 8 possible luminance levels. The total number of colors is not 128 as you would expect, but 121 as all colors with the hue "black" are just black regardless of what luminance is selected. To encode this colors, 7 bits are needed per pixel (4 for hue, 3 for luminance).

The way lumacode works, 2 bits are transfered with each sample. So in order to transfer 7 bits, 4 samples would be needed, wasting one bit. Because the necessary transfer rate is already too high to work reliably, I designed an encoding that combines two pixels into 7 samples without waste.

The color for each pixel can be defined as a 7-bit vector B0-B6 with B0-B3 containing the hue and B4-B6 containing the luminance.
The data for each pixel pair X,Y is transfered in the following order.

sample   | most significant bit | least significant bit
--       | --                   | --
0        | X6                   | Y6
1        | X5                   | X4
2        | X3                   | X2
3        | X1                   | X0
4        | Y5                   | Y4
5        | Y3                   | Y2
6        | Y1                   | Y0

In addition to compacting the bits in this way, the time duration in each scan line to transfer this data is also stretched by a factor of 7:6. This is possible by using the time span normally allocated to the color burst to transfer useful screen data. Using this method, the data transfer rate is reduced to 3 samples for every tick of the TED pixel clock. This incidentially is exactly the sample rate used for lumacode on the Atari 8-bit machines (both PAL and NTSC respectively) which does work but seems to be right at the edge of what can reliably be done with this solution.
 
PAL RGB values used by the RGBtoHDMI
Lum|Hue:0 | 1    | 2    | 3    | 4    | 5    | 6    | 7    | 8    | 9    | 10   | 11   | 12   | 13   | 14   | 15   
-- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | -----
  0|000000|202020|651517|004643|5b0a6a|005101|202190|3a3a00|592300|4c2f00|1e4800|661031|004b2d|0b2f7e|2d1995|0e4e00
  1|000000|404040|722224|045350|681777|085e09|2d2e9d|474700|663000|593c00|2b5500|731d3e|04583a|183c8b|3a26a2|1b5b00
  2|000000|606060|7c2c2e|0c5d5a|722181|126813|3738a7|515100|703a05|634600|355f00|7d2748|0b6244|224695|4430ac|256500
  3|000000|808080|8b3b3d|1b6c69|813090|217722|4647b6|606000|804912|725503|446e00|8c3657|1a7153|3155a4|533fbb|347404
  4|000000|9f9f9f|ad5d5f|3d8e8b|a352b2|439944|6869d8|828212|a16b34|94771e|669012|ae5879|3c9375|5377c6|7561dd|569620
  5|000000|bfbfbf|d18183|61b2af|c776d6|67bd68|8c8df5|a6a636|c58f58|b89b42|8ab436|d27c9d|60b799|779bea|9985f7|7aba44
  6|000000|dfdfdf|e79799|77c8c5|dd8cec|7dd37e|a2a3ff|bcbc4c|dba56e|ceb158|a0ca4c|e892b3|76cdaf|8db1f6|af9bff|90d05a
  7|000000|ffffff|ffcdcf|adf2f0|fcc2ff|b3f7b4|d8d9ff|ecec82|fbdba4|f5e68e|d6f382|ffc8e7|acf4e5|c3e6ff|e5d1ff|c6f690

NTSC RGB values used by the RGBtoHDMI
Lum|Hue:0 | 1    | 2    | 3    | 4    | 5    | 6    | 7    | 8    | 9    | 10   | 11   | 12   | 13   | 14   | 15   
-- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | -----
0  |000000|202020|580902|00373d|4b0056|004000|20116d|202f00|4b1500|372200|093a00|5d0120|003f20|002b56|370667|004202
1  |000000|404040|782922|08575d|6b1f76|156009|40318d|404f00|6b3409|574200|285900|7d2140|035f40|154b76|572687|086222
2  |000000|606060|984942|27777d|8b3f96|358029|6051ac|606f13|8b5429|776219|487919|9c4160|237f60|356b96|7746a7|278242
3  |000000|808080|b86962|47969d|aa5fb6|55a049|8071cc|808e33|aa7449|978139|689939|bc6180|439e80|558bb6|9766c6|47a262
4  |000000|9f9f9f|d88882|67b6bd|ca7fd6|74c069|9f90ec|9fae53|ca9469|b7a158|88b958|dc809f|63be9f|74abd6|b786e6|67c282
5  |000000|bfbfbf|f7a8a2|87d6dd|ea9ff6|94e089|bfb0ff|bfce72|eab489|d7c178|a8d978|fca0bf|82debf|94cbf6|d7a6ff|87e2a2
6  |000000|dfdfdf|ffc8c2|a7f6fd|ffbfff|b4ffa9|dfd0ff|dfee92|ffd4a9|f6e198|c8f998|ffc0df|a2fedf|b4eaff|f6c5ff|a7ffc2
7  |000000|ffffff|ffe8e2|c7ffff|ffdfff|d4ffc9|fff0ff|ffffb2|fff4c9|ffffb8|e8ffb8|ffe0ff|c2ffff|d4ffff|ffe5ff|c7ffe2
