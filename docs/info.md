<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The design generates a 640×480 VGA signal using a 25.175 MHz clock. The sync generator tracks the current pixel position and produces the horizontal and vertical sync signals.

A 128×128 bitmap ROM supplies the logo image. The design draws it at a moving position, shifting it by one pixel per frame and reversing direction when it reaches the display edges. The palette provides its foreground color; pixels outside the logo are black. ui[0] enables tiling, and ui[1] selects between a fixed palette color and a color that changes when the logo bounces.

## How to test

Run the project’s Cocotb testbench. It drives the clock and reset, checks the VGA sync timing, captures three frames, and compares them with reference images. You can also inspect the output frames to check the logo’s movement and the ui[0] and ui[1] controls.

For a hardware test, connect the TinyVGA PMOD to a VGA-compatible display and observe the output.

## External hardware

A TinyVGA PMOD and VGA-compatible display are needed for physical output. No external hardware is needed for simulation.
