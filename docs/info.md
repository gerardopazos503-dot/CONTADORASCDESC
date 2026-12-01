<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a 4-bit hexadecimal up/down counter with an internal frequency divider, seven-segment display outputs, and a 4-bit external DAC interface.
The design uses a 50 MHz input clock. A 26-bit divider counts 50,000,000 clock cycles and generates a one-cycle enable pulse (tick_1hz), allowing the counter to update once per second.
The counter operates from 0 to F and wraps around automatically. Its direction is controlled by ui_in[1]:

1: Count up.
0: Count down.

The manual reset (ui_in[0]) is active high, while the global reset (rst_n) is active low.

## How to test

1.Configure the input clock to 50 MHz.
2.Apply the global reset (rst_n = 0), then release it.
3.Set ui_in[0] = 1 to reset the counter manually.
4.Set ui_in[1] to select the counting direction.
5.Observe the seven-segment outputs and the 4-bit DAC interface.

The counter updates once per second with a 50 MHz input clock. A different input frequency changes the update interval proportionally.

## External hardware

A compatible seven-segment display with appropriate current-limiting resistors and driver circuitry.
An external 4-bit DAC connected to uio_out[3:0].
External components must comply with the chip's GPIO electrical limits and share a compatible ground reference.
