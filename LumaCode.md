## Overview 

LumaCode is an interface standard for transfering digital video data from retro computers. Its main application is to be used for machines that do not already expose the video signal in a digitally usable form. Because of its simplicity, the necessary hardware to generate the LumaCode signal for a specific machine can made quite cheaply. The main effort to translate this signal to something to be used for an actual monitor or TV can then be done by an external upscaler. This upscaler is probably more expensive but can be shared by multiple retro computers.

## Mechanical interface

Machines supporting LumaCode output provide a standard RCA (a.k.a. Cinch) jack somewhere on their exterior. In many cases this can be a re-purposed RF output jack which has become obsolete long ago anyway. In other cases an extra RCA jack needs to be added.

## Electrical interface

The signal closely resembles a standard compositive video signal with the same 75ohm termination required at the receiver. For this reason it is possible to just plug it into any TV that has a SDTV input jack. The image will then show some grayscale pattern rougly resembling the original picture. 
Output impedance is specified as 75 ohm and with a matching 75 ohm termination at the receiver, it will directly see the specified voltages (everything is DC coupled).

All information is transfered in a semi-digital form, which means all visible data is encoded using 4 different voltage levels. A 5th level is used for the sync signal. With 4 different levels, 2 bits of information can be transfered at each sample point.

| bit pattern | voltage  |
| ----------- | -------- |
| Sync tip    |  0.00 V  |
| 00          |  0.31 V  |
| 01          |  0.53 V  |
| 10          |  0.74 V  |
| 11          |  0.96 V  |

The bits of multiple sample points can be joined to form a longer digital number (high bits first) that then represents the color of a single pixel. For example, the Commodore 64 has 16 colors that can be encoded with 2 samples. The specifics of the encoding depends on the machine and is described in its own subpage.
