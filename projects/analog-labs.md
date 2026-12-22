---
layout: post
title: 'Analog Amplifier IC Design'
description: 'Three amplifiers in Cadence Virtuoso with a 45 nm process: a 102 dB folded-cascode op-amp, an interference-rejecting differential amplifier, and a wideband amplifier.'
image: /assets/img/thumbs/labs.jpg
context: 'Fall 2026. ECE 4530, Analog Integrated Circuit Design. Individual and small team design labs.'
skills: ['Cadence Virtuoso', '45 nm CMOS', 'Op-amp design', 'Frequency compensation', 'Layout', 'DRC and LVS', 'Parasitic extraction']
---

These are three amplifier designs from the labs leading up to my [qubit controller final project](/projects/quantum-controller). Each one hands you a set of specs and a 45 nm process, and leaves the topology and sizing up to you. My usual flow was hand analysis to get in the right neighborhood, then parameter sweeps in Cadence to get the rest of the way.

#### Two-Stage Op-Amp
The goal was an op-amp with over 90 dB of gain that stays stable while driving a 1 pF load, on a 2.5 V supply.

We used a PMOS-input folded cascode first stage, which gets a lot of gain from one stage by stacking transistors to raise the output resistance. A common-source second stage adds more gain and drives the load, and a series RC across it (Miller compensation) keeps the amplifier stable in feedback.

| Spec | Required | Simulated |
|---|---|---|
| Open-loop gain | > 90 dB | 102.2 dB |
| Unity-gain bandwidth | > 25 MHz | 25.9 MHz |
| Phase margin | > 60° | 60.02° |
| Output swing | > 1.0 Vpp | 2.22 Vpp |
| Power | < 10 mW | 0.95 mW |
| Output resistance | < 10 kΩ | 9.45 kΩ |

It also reached 101.9 dB of common-mode rejection and 100.3 dB of supply rejection.

{% include fig.html src="analog-labs/lab4_schematic.webp" alt="Folded cascode op-amp schematic with operating points" cap="Folded cascode op-amp with DC operating points." %}
{% include fig.html src="analog-labs/lab4_bode.webp" alt="Open-loop gain and phase of the op-amp" cap="Open-loop gain and phase. The marker is the unity-gain crossing at 25.9 MHz." %}

Every spec was met, but bandwidth and phase margin only barely. Those two trade against each other through the compensation capacitor, and we could see the thin margin when we pushed it: doubling the load to 2 pF gave 29% undershoot on a step. We used less than a tenth of the power budget, so if I did it again I would spend some of it on a stronger output stage to push the second pole out and improve both.

#### Interference-Rejecting Differential Amplifier
Here the input is a 3 mV signal, between 100 kHz and 1 MHz, buried under an interferer about 100 times larger at 50 to 500 MHz. The amplifier has to bring the small signal up to 150 mV (±10%) and hold the interferer below 150 mV, using as little current and area as possible.

Most of the interferer is common to both inputs, so we split the problem in two: reject the common part with a differential amplifier, and filter out what is left with bandwidth. We worked out the gain, bandwidth, and common-mode rejection we needed and checked them with a behavioral model before drawing any transistors. The final circuit is two cascaded differential stages with common-mode feedback.

| Spec | Required | Simulated |
|---|---|---|
| Wanted signal at output | 135 to 165 mV | 139 to 148 mV |
| Interferer at output | < 150 mV | < 80 mV |
| Phase shift on wanted signal | < 30° | 14.2° worst case |
| Common-mode gain (our derived limit) | < 0.25 V/V | 0.0089 V/V |
| Supply current | as low as possible | 66 µA at 1.8 V |
| Layout area | as small as possible | 56.6 × 27.6 µm |

<div class="fig-row">
{% include fig.html src="analog-labs/lab3_schematic.webp" alt="Two-stage differential amplifier schematic" cap="Two differential stages with resistive common-mode feedback." %}
{% include fig.html src="analog-labs/lab3_gain.webp" alt="Amplifier gain versus frequency" cap="Gain to each output for a differential input: 34.5 dB at 1 MHz, then rolling off before the interferer band." %}
</div>

We took this one all the way through layout, and it passed both DRC (design rule check) and LVS (layout versus schematic). The capacitors ended up filling nearly the whole footprint, with the transistors and resistors packed into the middle.

{% include fig.html src="analog-labs/lab3_layout.webp" alt="Finished chip layout with a micron ruler" cap="Final layout, with rulers in microns." w="560" %}

#### Wideband Amplifier
I did this one on my own, from single transistors through to a finished layout. I started by sweeping an NMOS and a PMOS to extract threshold voltage, transconductance, output resistance, and parasitic capacitances, then used what I learned to design an amplifier. It has to drive a 50 Ω load from a 500 Ω source, with at least 12 dB of gain and 3 GHz of bandwidth, on under 2 V.

I began with a common-source amplifier, but couldn't get it to meet gain and bandwidth together. I moved to two cascaded complementary stages, where an NMOS and a PMOS both contribute gain from the same current.

| Spec | Required | Before layout | Extracted from layout |
|---|---|---|---|
| Gain | > 12 dB | 17 dB | 14 dB |
| Upper bandwidth limit | > 3 GHz | > 3 GHz | 1.5 GHz |
| Supply | < 2 V | 1.7 V | 1.7 V |
| Layout area | | | 42 × 35 µm |

<div class="fig-row">
{% include fig.html src="analog-labs/lab2_schematic.webp" alt="Two-stage complementary amplifier schematic" cap="Two complementary stages with resistive feedback." %}
{% include fig.html src="analog-labs/lab2_active.webp" alt="Layout of the fingered transistors" cap="Layout of the active area, with fingered transistors." %}
</div>

The schematic met every spec, but the parasitics from layout cut the bandwidth by more than half. I got some of it back by using more transistor fingers and changing the feedback resistor and bias, going from 1.15 GHz to 1.5 GHz, but not enough to reach 3 GHz. That taught me to leave much more bandwidth margin before starting layout.

The bug I learned the most from was early on, when the signal shrank at every stage even though all the component values looked right. Checking the operating points showed that the PMOS bodies weren't tied to the supply. Now I check bias and body connections before I touch any sizing.
