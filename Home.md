Welcome to the **Llais y Brân** plugin page. In case you were wondering, "Llais y Brân" is Welsh for "the Crow's Voice." These plugins were written by Jim Finnis, a [lecturer in Computer Science](https://users.aber.ac.uk/jcf12/) at Aberystwyth University. This work has absolutely nothing to do with my work there!

[[Change Log]]

Here are the modules:

## Lliw
Takes a monophonic 1V/oct root note signal and generates a poly 1V/oct signal by adding semitones above that note. For example, to generate fifths, turn on the bottom button and the seventh button above. The buttons are laid out a bit like a keyboard, so these would be the buttons corresponding to C and G.

## Lliw 2
Much like the above, but while the first only outputs 1 poly channel per button pushed, this outputs a fixed number of channels (which can be changed with a knob although it will stop all output). A second output gives CV amplitudes for each channel being output by the Poly (pitch) output, and pushing a button now fades that pitch up. Pushing it again will fade it down. Five octaves of notes are now generated, all offset by the root coming on on the input. Switch between buttons for different octaves using the two red octave buttons.

A very simple use, with Lliw 2, and VCA, VCO and Audio modules:
* Lliw2 Poly out -> VCO pitch in (1V/oct)
* VCO audio out -> VCA channel in
* Lliw2 CV out -> VCA CV in
* VCA out -> Audio



## Octave Limiter
This has four channels which do the same thing. Each channel takes a poly 1V/oct signal, quantizes it, and makes sure it fits into 1, 2 or 3 octaves. Any note not within the octave is "wrapped around". For example, the input C3-D3-D4-C4-G5 would become C3-D3-D3-C3-G3 (assuming width of 1 octave). The starting note of the range can be set using the "note" knob, so you don't have to start on C.

## Poly Select
This takes a polyphonic signal and a CV signal. The CV is multiplied by the MUL parameter, and the resulting integer voltage is used to select a single channel from the poly signal, which is then output. If the selected channel is out of range it is "wrapped around" with the modulo operator.

An example: if the input is 0.4V, the multiplier is 5, the selected channel will be 0.4*5 = 2. 