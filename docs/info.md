## How it works

This project displays the NUS Formula SAE logo in colour on a VGA monitor and bounces it around the screen, like a DVD screensaver.

**VGA timing.** A sync generator (`hvsync_generator`) produces standard 640×480 @ 60 Hz VGA timing from a 25.175 MHz clock. Two counters track the beam position: `hpos` counts 0–799 across each line and `vpos` counts 0–524 down each frame. The generator outputs the HSYNC and VSYNC pulses the monitor needs, plus a `display_on` signal that is high only inside the visible 640×480 area.

**No frame buffer.** The design doesn't store an image of the screen. Instead it works out the colour of each pixel at the moment the monitor draws it ("racing the beam").

**Logo ROM.** The logo is stored as a 128×128 bitmap with 2 bits per pixel, giving four colours: black, white, red and blue. It is held as two 1-bit planes of 2048 bytes each, written as constants in Verilog, so synthesis turns them into fixed logic rather than memory.

**Drawing the logo.** For each pixel, the design subtracts the logo's top-left position from the beam position to get coordinates relative to the logo. If they are inside the logo area, they are halved and used to look up the ROM. Halving makes each bitmap pixel a 2×2 block, so the logo appears 256×256 on screen. A small palette turns the 2-bit colour number into RGB222:

| Index | Colour | RGB222 |
|-------|--------|--------|
| 0 | Black (background) | 00 00 00 |
| 1 | White | 11 11 11 |
| 2 | Red | 11 00 00 |
| 3 | Blue | 00 10 11 |

Outside the visible area and outside the logo, the output is black.

**Animation.** Once per frame, just after the last visible line, the logo moves 1 pixel horizontally and 1 pixel vertically. When it reaches a screen edge, it reverses direction on that axis.

## How to test

1. Connect a TinyVGA PMOD to the output pins (`uo_out`) and plug a VGA monitor into it.
2. Set the clock to 25.175 MHz (25 MHz also works on most monitors).
3. Pull `rst_n` low to reset, then release it.
4. The NUS Formula SAE logo should appear in white, red and blue on a black background, bouncing diagonally around the screen at 1 pixel per frame (60 pixels per second).

No inputs are used: `ui_in` and `uio_in` can be left unconnected.

You can also try the design without hardware in the Tiny Tapeout VGA Playground (https://vga-playground.com) by pasting in the Verilog source.

## External hardware

- TinyVGA PMOD (RGB222 VGA output), connected to the dedicated outputs `uo_out`
- VGA monitor (must support 640×480 @ 60 Hz)
