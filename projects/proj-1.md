---
layout: post
title: 'Race Car Dashboard PCB'
description: 'Custom dashboard PCB and firmware for the ARG26 electric race car, from component selection through competition at FSAE 2026.'
image: /assets/img/thumbs/dash.jpg
context: 'Summer 2025 to June 2026. Cornell Racing (Formula SAE Electric), ARG26 car.'
skills: ['Altium Designer', 'PCB bring-up', 'Embedded C++', 'CAN bus', 'SPI', 'Display graphics', 'Harnessing']
---

I designed, built, and programmed the dashboard for ARG26, the electric race car built by my project team at Cornell. It is the main interface between the car and everyone who works with it: it shows the driver speed, battery charge, and system state, and it gives the rest of the team debug screens for the car's internal systems.

I took it from a blank page to competition, including the part selection, schematic, layout, soldering, testing, firmware, and integration. The car went on to place 9th at FSAE 2026 with the dash on board.

<div class="fig-row">
{% include fig.html src="proj-1/SZ679642.webp" alt="ARG26 race car on track" cap="ARG26 on track." %}
{% include fig.html src="proj-1/image.webp" alt="Dashboard showing the tractive system active at 493 volts" cap="The dash running, with the tractive system active." %}
</div>

#### Build log

**6/20/26:** Full race car performed at FSAE 2026, placing 9th.

**2/28/26:** Mounted the dashboard on the race car, reading internal states correctly!

{% include fig.html src="proj-1/dashoncar.webp" alt="Dashboard mounted in the car" w="450" %}

**1/20/26:** Designed multiple custom screens for different debugging modes, communicating data from the car's internal systems. Tested physical integration with the chassis and set up driver input.

<div class="fig-row">
{% include fig.html src="proj-1/DebugV2.webp" alt="Dashboard running a debug screen on the bench" %}
{% include fig.html src="proj-1/DebugFin.webp" alt="Dashboard screen in the editor" %}
</div>

**12/8/25:** Added library support by forking FT81xMania's GDSTx repository. This let me use advanced EVE display list commands on my specific hardware.

**11/15/25:** Wrote custom low-level code to drive the graphics coprocessor directly, by manipulating registers in its RAM. First graphics on the screen!

<div class="fig-row">
{% include fig.html src="proj-1/screen.webp" alt="First graphics on the display" %}
{% include fig.html src="proj-1/helloworld_code.webp" alt="Low-level code driving the screen" %}
</div>

**10/25/25:** Tested the onboard CAN bus. Made a custom harness and successfully sent and received data over CAN.

{% include fig.html src="proj-1/IMG_0583.webp" alt="CAN bus test setup" w="400" %}

**10/24/25:** Continuity tested the entire board, then found and fixed the physical errors (shorted terminals and faulty components).

{% include fig.html src="proj-1/IMG_0584.webp" alt="Fully assembled board" w="400" %}

**10/20/25:** Board arrived. Assembled it with a solder oven and hand soldering.

{% include fig.html src="proj-1/IMG_0556.webp" alt="Board being prepared for soldering" w="400" %}

**10/4/25:** Revised the board, finalized the layout, and ordered it.

<div class="fig-row">
{% include fig.html src="proj-1/schematic3D.webp" alt="3D view of the board" cap="3D view." %}
{% include fig.html src="proj-1/schematic2D.webp" alt="Board layout" cap="Layout." %}
</div>

**9/29/25:** Finished the [Preliminary Design Report](https://docs.google.com/document/d/1wmj2EkKXVpfNvsFNHgp13AmDA0lCqhSfUNw64zUEh54/edit?usp=sharing) and got feedback from professors.

**9/20/25:** Finished the first layout of the board.

**8/14/25:** Presented my research in a [Summer Design Report](https://docs.google.com/document/d/1WKc7Q3VKmvlFOh2o1Y_aCp5rCdYjmxY-hWMD89qIQBE/edit?usp=sharing) and started the layout in Altium.

**Summer '25:** Researched dashboard design, picked out components, and diagrammed the board's functions.
