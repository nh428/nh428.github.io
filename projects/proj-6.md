---
layout: post
title: 'FPGA Bird Tracker'
description: 'Real-time motion tracking in Verilog, running live on an ECP5 FPGA, from a camera sensor through frame differencing to a TFT display.'
image: /assets/img/thumbs/fpga.jpg
context: 'Summer 2026 to present. Personal project.'
skills: ['Verilog', 'ECP5 FPGA (ULX3S)', 'Icestudio', 'Clock domain crossing', 'Image processing', 'SPI and RGB display', 'Simulation']
---

I am building an embedded system that can spot a bird, track it, and eventually turn a camera to follow it. Everything runs in hardware on a Radiona ULX3S FPGA board, with no processor involved. An OV7670 camera streams video in, the FPGA picks out what is moving, and a 2.1" round TFT screen shows the result. The tracker is up and running on the board with the live camera.

This project was inspired by my internship mentor and my grandfather, an avid ornithophile.

{% comment %}
Upload these to assets/img/projects/proj-6/ with exactly these names. Each one shows up on the page by itself once the file exists.
  tracker_demo.mp4       tracker running live: hand or object moving, crosshair following it
  tracker_setup.jpg      whole setup in one photo: board, camera, and screen
  tracker_closeup.jpg    close-up of the screen with the white motion mask and magenta crosshair
{% endcomment %}
{% include fig-when-uploaded.html src="proj-6/tracker_demo.mp4" alt="The tracker running live on the board" cap="The tracker running live on the FPGA." %}
<div class="fig-row">
{% include fig-when-uploaded.html src="proj-6/tracker_setup.jpg" alt="FPGA board wired to the camera and round screen" cap="The full setup: FPGA board, camera, and screen." %}
{% include fig-when-uploaded.html src="proj-6/tracker_closeup.jpg" alt="Round screen showing the motion mask and crosshair" cap="Live motion mask, with the crosshair on the target." %}
</div>

{% include fig.html src="proj-6/tracker_sim.webp" alt="Two synthetic frames of a bird flying past a tree, and the tracker's output showing only the bird's motion with a magenta crosshair" cap="Simulation of the tracker's Verilog with two test frames. The sky, hills, and tree cancel out, and the crosshair lands on the motion." %}

#### How it works
My first plan was to find birds with Sobel edge detection, building on [Angelo Jacobo's project](https://github.com/AngeloJacobo/FPGA_RealTime_and_Static_Sobel_Edge_Detection). The trouble with edges is that everything has them: trees, rooftops, and clouds all light up along with the bird. What makes a bird stand out is that it moves, so I switched to comparing each frame to the one before it.

For every pixel in a 480x480 window, the FPGA:
1. Converts the color to grayscale
2. Reads the same pixel from the previous frame out of memory, then writes the new one in its place
3. Marks the pixel white if the two differ by at least a set threshold
4. Adds the pixel's position to a running total, so that at the end of the frame, dividing by the count gives the center of the motion

That center is drawn as a crosshair on the screen. Buttons on the board adjust the threshold live and toggle the crosshair.

#### Technicals

##### Three clocks
The camera, the processing, and the screen all run at different speeds: capture samples at 100 MHz, motion processing runs at 25 MHz, and the display runs at 18 MHz. Passing data between clocks carelessly gives you corrupted pixels that are miserable to debug, so each crossing is handled on purpose. An asynchronous FIFO with Gray-coded pointers carries pixels from capture to processing. The finished image is handed to the display through a request and acknowledge handshake.

##### Memory
The previous frame and the display image are both stored in the FPGA's on-chip block RAM, using 147 of the 208 blocks. Keeping everything on chip meant I didn't need the external SDRAM at all. The display image is double buffered and only swaps between screen refreshes, so there is no tearing. If the screen falls behind, it skips an image, but the tracker still compares every single camera frame.

##### Doing the math in hardware
Finding the center takes two divisions per frame. A single-cycle divider would be big and slow, so I used a pair of restoring dividers that work out one bit per clock and finish in 27 cycles, which is nothing compared to the length of a frame.

##### Handling bad input
The design counts pixels and lines as they arrive. If the camera glitches and sends a malformed frame, that frame is thrown out and never used for comparison. Motion that covers only a few pixels (noise) or more than a quarter of the image (the whole camera moved) doesn't produce a target.

#### Next steps
- Take it outside and tune the threshold on real birds
- Mount the camera on two servos and steer it to keep the bird centered
- Track more than one object. Right now, everything moving shares a single center, and that center lands between where the bird was and where it is
- Save video clips to the onboard SD card

#### Progress log

**Fall 2026:** Tracker running on the board, with live video from the camera.

**11/14/26:** Replaced edge detection with the frame difference tracker. Verified it in simulation with still scenes, moving targets, and malformed frames. The full design fits on the board's FPGA and meets timing on all three clocks.

**7/7/26:** Powered the screen and wrote to it over SPI and an RGB interface. Created an FSM in Icestudio to initialize the screen and send pixels to it.

<div class="fig-row">
{% include fig.html src="proj-6/IMG_3623.webp" alt="Round TFT screen showing a color test pattern" cap="First color test pattern." %}
{% include fig.html src="proj-6/FSM.webp" alt="Verilog for the screen control state machine" cap="Part of the screen control FSM." %}
</div>

**7/2/26:** Wired the screen.

<div class="fig-row">
{% include fig.html src="proj-6/IMG_3577.webp" alt="TFT screen wired to the FPGA board" %}
{% include fig.html src="proj-6/IMG_3578.webp" alt="Close-up of the TFT screen and breakout wiring" %}
</div>
