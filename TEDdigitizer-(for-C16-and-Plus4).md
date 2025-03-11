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
* Remove the TED chip and desolder its socket.
* Check if the TEDdigitizer can fit in its place. There may be a component (an inductor?) that also needs to be relocated. The LUM/GND output pins of the TEDdigitizer also need to be removed as they will not fit inside the metal shielding.
* Use some tape to prevent shorting from the TEDdigitizer to various traces and vias on the main board.
* Solder the TEDdigitzer in place. 
* Prepare the RF output jack like for the installation in the C16.
* Solder wires from the GND/LUM holes to the RF output jack. If you want to close the lid of the RF can later, bring the wires through one of the holes. 
* Put the TED into the TEDdigitizer and tidy up the installation.

## Details on color encoding

