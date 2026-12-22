---
layout: post
title: 'FSAE High Voltage Harnessing and Peripherals'
description: 'High voltage cabling, control panel, and safety indicator design for the ARG27 electric race car, built by Cornell Racing for Formula SAE.'
image: /assets/img/thumbs/hv.jpg
context: 'Fall 2026 to present. Cornell Racing (Formula SAE Electric), Powertrain team. Part designer.'
skills: ['High voltage design', 'Harness design', 'Autodesk Inventor', 'Component selection', 'EMI and shielding', 'Safety compliance', 'Waterproofing']
---

After building the [dashboard for ARG26](/projects/proj-1), I moved to the high voltage side of the car for ARG27. I own the parts that carry power from the battery pack to the inverters, and from the inverters to the four in-hub motors, along with the control panel and the lights that tell everyone whether the car is safe to touch.

A fault here could seriously hurt the driver, so this part is all about reliability: it has to work first try, every time. Most of the job was turning a long list of rules, datasheets, and other people's parts into one system that fits together.

{% include fig.html src="hv-peripherals/hv_harness.webp" alt="CAD of the high voltage harness running from the inverter enclosure and battery pack" cap="HV harness, from the battery pack and inverter enclosure out to the four wheels." %}

#### Cables and Connectors
- **Sizing for heat, not just current.** The motor manufacturer recommends 2.5 mm² phase cable. After checking the temperature derating curves, we found it would run hotter than 60 °C at our 30 A average. That cable runs by the driver's legs, so we stepped up to 4 mm² from the inverters to the front of the car. It drops back to 2.5 mm² at an intermediate connector, since that is all the motor hubs have room for. That connector also lets us take the front hubs off quickly.
- **Connectors that can't be plugged in wrong.** I picked HV connectors rated for 600 V, at 150 A for the DC side and 40 A for the motor phases. Each one has a mechanical lock and an interlock loop that shuts the car down if it is unplugged. The DC connectors are keyed differently so positive and negative can't be swapped.
- **Knowing when to drop an idea.** I spent the first part of the semester looking into lighter motorsport connectors that would have saved about 3 lbs across the car. After meeting with the manufacturer's engineers, it was clear that the interlocked versions we needed would be custom, with months of lead time. I went with parts we could actually get, and documented the option so next year's team can start early.
- **Routing for a moving car.** Cables to the wheels have to survive full suspension travel and steering. I modeled the harness with the hubs at their extreme positions, checked every bend against the datasheet minimum radius, and pulled the final cable lengths from that worst case.

<div class="fig-row">
{% include fig.html src="hv-peripherals/bend_radius_front.webp" alt="Bend radius check on cable to motor hub, seen from the front" %}
{% include fig.html src="hv-peripherals/bend_radius_wheel.webp" alt="Bend radius check on cable to motor hub, seen from the wheel side" %}
</div>
<p class="fig-note">Checking phase cable bends at maximum hub travel. The sketched circles are the minimum bend radius.</p>

#### Control Panel
The control panel has the master switches for the high and low voltage systems and the measuring points that inspectors probe at competition. On ARG26, water got past the measuring jacks during rain testing and had to be patched before competition. To fix this at the source, I:
- Swapped the layout so the jacks sit on a vertical face, where water can't pool on them
- Moved the master switches to the more exposed face, and found IP68 rated ones to go there
- Planned a seal of O-rings, thread sealant, and RTV around each jack, to be water tested before it goes on the car
- Redesigned the enclosure that keeps high and low voltage wiring apart behind the panel
- Added the two new measuring points required by the 2027 rules

<div class="fig-row">
{% include fig.html src="hv-peripherals/arg27_panel.webp" alt="CAD of the ARG27 control panel" cap="ARG27 control panel." %}
{% include fig.html src="hv-peripherals/panel_harness.webp" alt="CAD of the control panel harness" cap="Harness and separation enclosure behind the panel." %}
</div>

#### Safety Lights
Two sets of lights at the top of the roll hoop show the state of the car: amber lights for when high voltage is present, and red and green lights for whether there is a fault. Last year these lived in a sealed enclosure. I replaced it with a simple 3D printed bracket and made every component waterproof on its own, which means fewer parts and less assembly. I also compared designing custom lights, which the rules now allow, against buying them, and off-the-shelf won on cost, weight, and time.

Inspectors have to be able to see the lights over the rear wing from 2 meters up, so I mocked up that test in CAD. The current design clears the wing by about 9 inches.

<div class="fig-row">
{% include fig.html src="hv-peripherals/lights_mounted.webp" alt="CAD of lights mounted on the roll hoop" cap="Lights mounted under the roll hoop." %}
{% include fig.html src="hv-peripherals/lights_bracket.webp" alt="CAD of the 3D printed light bracket" cap="The printed bracket." %}
</div>

#### Status
**12/7/26:** Design and CAD complete, final technical report submitted. Next up is manufacturing, waterproof testing, and assembly on the car.
