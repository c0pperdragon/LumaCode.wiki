A small mod board to create a lumacode signal from 4-bit digital color information available in some retro computers.

<img width="420" height="262" alt="pick-axe-pete" src="https://github.com/user-attachments/assets/7e019c11-e033-4f20-b899-97034d967831" />

## Compatible computers

Some retro computers of the late 1970s and early 1980s expose their video color signal internally in digital form. 
For color depths of up to 4 bits this can faily easily be serialized into a lumacode signal using this board. For this to work, the pixel 
clock as well as the sync signal must also be available.   

Some computers that meet these criteria are: 
* Philips gamepack G7000
* Magnavox Odssey II
* Fairchild Channel F

## The mod board

![kit](https://github.com/user-attachments/assets/1d047232-86ca-44b7-8363-2ca39d401a35)

The board contains the necessary logic to turn 4 parallel digitial bits into a sequence of lumacode voltage levels. The sync signal is directly taken 
from the host machine and also mixed into the output.

## Connectors

![underside](https://github.com/user-attachments/assets/66f45bbc-9822-440a-89b4-3acee49e8d2a)

