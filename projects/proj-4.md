---
layout: post
title: 'Battery Management System Test PCB'
description: 'A high voltage test board for verifying the battery management system on the ARG25 electric race car.'
image: /assets/img/thumbs/bms.jpg
context: 'Cornell Racing (Formula SAE Electric), ARG25 car.'
skills: ['Altium Designer', 'High voltage PCB', 'PCB bring-up', 'Bench testing']
---

I designed and built a test board for the battery management system (BMS) on ARG25, Cornell Racing's electric race car. The BMS has to know the voltage of the battery pack at all times to keep it safe, and this board let us check on the bench that it was reading it correctly.

The board has a high voltage section that handles over 120 V, separated from a low voltage section fed through voltage dividers. I designed it, assembled it, brought it up, and ran the tests with it. This was my first project in Altium Designer. I went on to use it for [the dashboard on the next car, ARG26](/projects/proj-1).

<div class="fig-row">
{% include fig.html src="proj-4/schematic3D.webp" alt="3D view of the board" cap="3D view." %}
{% include fig.html src="proj-4/layout2D.webp" alt="Board layout" cap="Layout, with the high voltage section in red at the top." %}
</div>
