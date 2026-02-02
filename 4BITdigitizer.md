A small mod board to create a lumacode signal from 4-bit digital color information available in some retro computers.

<img width="420" height="262" alt="pick-axe-pete" src="https://github.com/user-attachments/assets/7e019c11-e033-4f20-b899-97034d967831" />

## Compatible computers

Some retro computers of the late 1970s and early 1980s expose their video color signal internally in digital form. 
For color depths of up to 4 bits this can faily easily be serialized into a lumacode signal using this board. For this to work, the pixel 
clock as well as the sync signal must also be available.   

Some computers that meet these criteria are: 
* Philips gamepack G7000
* Magnavox Odyssey II
* Fairchild Channel F

## The mod board

![kit](https://github.com/user-attachments/assets/1d047232-86ca-44b7-8363-2ca39d401a35)

The board contains the necessary logic to turn 4 parallel digitial bits into a sequence of lumacode voltage levels. The sync signal is directly taken 
from the host machine and also mixed into the output.

## Connectors

![underside](https://github.com/user-attachments/assets/66f45bbc-9822-440a-89b4-3acee49e8d2a)

The row of holes on the one side need to be connected to power (GND, 5V) and all necessary input signals. SYN is the composite synch signal. If the machine only provides seperate HSYNC and VSYNC, connect HSYNC here and VSYNC to VSY (which should be left unconnected otherwise). Color data goes to D0 - D3. 
The pixel clock needs to be provided at CLK. 

All inputs can also be inverted by closing the corresponding solder jumper. For the G7000, for example, this needs to be done for the sync signal.

The resulting lumacode signal and its accompanying ground return can be taken from the LUM and GND holes. 

## Install in a G7000 or Odyssey II

![install_g7000_labeled](https://github.com/user-attachments/assets/b1be40c5-2916-410a-aaeb-d4d09e7d7d8c)

There are various board layouts for this console. In my machine, the installation to the underside of the main board looks like the picture provided.

I used some double-sided tape to stick the mod board to a convenient location and wired up GND and 5V to some nearby solder points with silver wire. All the input signals are connected to the corresponding points on the underside of the PCB. Refer to the picture for where to take what. Also close the solder jumper labeled "INV SYN".

If you have a different board layout you may have to do some research on what is what. In any case, the main graphics chip is the only one with 28 pins, so should be easy to find. The second relevant IC has always 16 pins, as far as I know, so this should narrow down the possibilities. 

In any case it is never dangerous to solder to the wrong points here, as the mod boards uses this only for inputs and the worst thing to happen is that it will not work.


