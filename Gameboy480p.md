The Gameboy480p is a small modification board for the classic Gameboy (a.k.a. DMG) that upgrades the headphone jack to also output a video signal alongside
the audio. 

<img alt="screen" src="https://github.com/user-attachments/assets/49e40755-468b-4ebd-8df2-8a4121a97bb7" />

## Mod kit 

The kit consists of a small PCB with a 3.5mm TRRS jack that replaces the existing headphone output jack together with some wires and a mounting bracket
(already sitting on the PCB in this picture).

<img alt="kit" src="https://github.com/user-attachments/assets/80ee3b5e-1040-4e6c-a94a-7bb48fbba091" />


## Output port

The stereo output port is replaced by a socket of the same size but with one more connection (a TRRS jack instead of the TRS). The pinout is the same as for the A/V port on a Raspberry Pi. Unfortunately, many other devices also use a TRRS jack and their pinouts vary pretty unpredictably. Cables and adapters are available with sometimes no or wrong documentation, so be extra careful on what to buy. A wrong cable will not do any damage, but will just not work.

### Pin assignment of the tip-ring-ring-sleeve connector 

contact | signal
------- | -----------
tip     | audio left
ring 1  | audio right
ring 2  | ground
sleeve  | video

### Video signal 
The mod creates a 480p signal with 60Hz (approx.) that can be directly fed into any TV with a component video input. Connect it to the Y input which is the only one necessary for a black&white image. With many TVs it is necessary to also connect something to the Pb input to switch to the YPbPr mode. 
In this case you can use some spare RCA cable for this purpose.  

Upscalers like the OSSC or Retrotink will handle the 480p signal just fine. As you manually chose the inputs, nothing needs to be connected to Pb.

My reason for using 480p and not 240p is that the Gameboy's vertical resolution is 144 lines which would look very small on a 240p display. By trippling the lines to 432 this now fits reasonable well on a 480p display and by some coincidence the pixels are nearly square when generated with a rate of 8.192 MHz.

### Operation modes 
To allow using the Gameboy as usual, the mod detects what is plugged into the A/V port and adjusts operation accordingly.

mode        | audio             | video          | detected by
----------- | ----------------- | -------------- | -------------------------------
no cable    | internal speaker  | disabled       | video is not terminated
headphones  | on output port    | disabled       | short between video and ground
A/V cable   | on output port    | active         | 75 ohm termination on video

This auto-detection should work for most cases. One exception could be a head-set with a microphone on the "sleeve" contact. This could be miss-detected as having no cable connected and audio will come from the internal speakers.

## Power consumption

When the Gameboy is powered from batteries, power consumption is an important issue. These are my measurements of power draw directly from the batteries.

configuration               | power draw without any cartridge 
--------------------------- | -------------------------------- 
original, no mod installed  | 40 mA
no display detected         | 47 mA
display active              | 63 mA

A game cartridge will increase the power consumption, but this will depend on the type of cartridge. My flash-based univeral cartridge already draws about 60 mA by itself. 

The battery live will not be dramatically reduced by the mere presence of the mod when not actually using the video output. For longer game sessions using the video output on an external display, you should consider using a power supply, as you are already stationary anyway.

## Installation

### Ribbon cables
The mod board comes with 2 3-wire ribbon cables that need to be soldered to the board in a preparatory step. Solder from the bottom side as show in the picture. 

<img alt="cables" src="https://github.com/user-attachments/assets/c888aa8d-27de-46a1-9e71-8c324f5254fa" />

### Remove existing audio board
To open the Gameboy, you will probaby need a specific screwdriver that was invented by Nintendo to prevent children from destroying their device. This looks similar to a regular philips screwdriver, but it has a 3-way blade. As far as I know, this can be sourced from various places, but I don't know any details.  

After opening the Gameboy (there are also screws inside the battery compartement) you don't need to detach the top and bottom parts. You can just flip it open a little to access everything you need. I prefer to not disconnect the flat cable because I am afraid that the contacts are brittle after this time.   

Then unscrew the audio connector board and desolder the 4 cables.

<img alt="removed" src="https://github.com/user-attachments/assets/2794c0cd-6ee5-4d98-b650-a68c479f60bc" />

### Solder in the mod board

Put the mod board in the place of the original audio board. Be careful to not lose the mounting bracket in the process. Solder the 4 wires that were attached to he original board now to the mod board in the exact same positions. Do not yet screw the board to the case, you will still need to access the trimmer potentiometer later.

<img alt="placement" src="https://github.com/user-attachments/assets/44e80a24-852c-4310-acec-0e16fa884365" />

### Solder the data lines. 

The signal marked on the mod board with DATA1, DATACLK, DATA0 need to be connected to the three test point contacts as shown on the picture. 
I think this test points are universaly available on all board variants of the original Gameboy.

<img alt="data" src="https://github.com/user-attachments/assets/8ba6a89d-c17a-4f49-8658-cf6fa736ef70" />

### Solder power and the oscillator

Your board layout may be different to the picture here. To find where to pick up GND and 5V, you could use a multimeter. These power rails are 
basically accessible everywhere on the board.

It is a bit more tricky to determine from where to get the 4.194 MHz clock signal. On my picture, the wire that connects to it is the one 
half hidden by the other wire (sorry for the bad pictures). If your board looks different, and you also do not have access to an oscilloscope 
to find the signal, you may try to touch the cable to various solder points in the area when the device is connected and running and see
if you get a video signal.
If you do have an oscilloscope, you can find 2 points that have the clock, but one will have a stronger signal. This is where you need to connect 
the wire.

<img alt="power_and_osc" src="https://github.com/user-attachments/assets/640def8d-fe0b-4726-9e3c-8c1fc4525767" />

### Calibrate the oscillator input (optional)

The mod uses the 4.194 MHz clock to generate its output signal with a 8.388 MHz pixel clock. It can do this only by using both
the rising and falling edge of the input clock. In order to get equally long even and odd pixels, there may be some calibration of the
input clock comparator necessary. This can be done with a screwdriver to slightly adjust the potentiometer on the mod board. Use the 
video output on the monitor to get all pixels equally long. You can look at the ® on the start screen of the Gameboy that is visible
when no cartridge is present. The individual pixels on the diagonal line should all look identical.
Alternatively you can use an oscilloscope to check the video output where every pixel should be present for a multiple of 120ns.

<img alt="calibrating" src="https://github.com/user-attachments/assets/c554a0cd-82fc-4e28-ab16-f10042adfad6" />

### Final

Screw the mod board and the bracked to the device case using the original screws. Close the case and screw everything together as it was. You could consider marking the headphone port to know it now provides video as well.

