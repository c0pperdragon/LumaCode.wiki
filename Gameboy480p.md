The Gameboy480p is a small modification board for the classic Gameboy that upgrades the headphone jack to also output a video signal alongside
the audio. 

<img alt="screen" src="https://github.com/user-attachments/assets/49e40755-468b-4ebd-8df2-8a4121a97bb7" />

## Output port

The stereo output port is replaced by a socket of the same size but with one more connection (a TRRS jack instead of the TRS). The pinout is the same as for the A/V port on a Raspberry Pi. Unfortunately, many other devices also use a TRRS jack and their pinouts vary pretty unpredictably. Cables and adapters are available with sometimes no or wrong documentation, so be extra careful on what to buy. A wrong cable will not do any damage, but will just not work.

### Pin assignment of the tip-ring-ring-sleeve connector 
contact | signal
--------+---------
tip     | audio left
1. ring | audio right
2. ring | ground
sleeve  | video

### Video signal 
The mod creates a 480p signal with 60Hz (aprox.) that can be directly fed into any TV with a component video input. Connect it to the Y input which is the only one necessary for a black&white image. With many TVs it is necessary to also connect something to the Pb input to switch to the YPbPr mode. 
In this case you can use some spare RCA cable for this purpose.  

Upscalers like the OSSC or Retrotink will handle the 480p signal just fine. As you there manually chose the inputs, nothing needs to be connected to Pb.

My reason for using 480p and not 240p is that the Gameboy's vertical resolution is 144 lines which would look very small on a 240p display. By trippling the lines to 432 this now fits reasonable well on a 480p display and by some coincidence the pixels are nearly square when generated with a rate of 8.192 MHz.
