---
layout: post
title: '3.2 GHz Trapped-Ion Qubit Controller'
description: 'A transistor-level 3.2 GHz microwave controller for trapped-ion qubits in 45 nm CMOS: LC VCO, integer-N PLL, I/Q modulator, buffer, and power amplifier.'
image: /assets/img/thumbs/quantum.jpg
context: 'Fall 2026. Final project for ECE 4530, Analog Integrated Circuit Design. Team of five.'
skills: ['Cadence Virtuoso', '45 nm CMOS', 'RFIC design', 'PLL', 'LC VCO', 'Power amplifier', 'Impedance matching']
---

#### Objective
Some quantum computers store each qubit in the energy levels of a single trapped ion. For a calcium-43 ion, you change the qubit's state by hitting it with a microwave pulse near 3.2 GHz. The phase of that pulse sets the axis the qubit rotates around, and the amplitude and length of the pulse set how far it rotates. That means the electronics need to make a very clean 3.2 GHz tone, control its phase and amplitude, and deliver enough power to an electrode next to the ion.

Our goal was to design that controller at the transistor level in a 45 nm CMOS process. It takes in a 100 MHz crystal reference and should put out 10 dBm (10 mW) into a 50 Ω line.

{% include fig.html src="quantum-controller/architecture.webp" alt="Block diagram of the controller: crystal, PLL and VCO, VGA, summer, buffer, PA, balun, SMA, trapped ion" cap="System architecture. Dashed blocks are off chip." %}

#### Solution
The design has two halves. The first is a frequency synthesizer: a phase-locked loop (PLL) locks a 6.4 GHz oscillator to the 100 MHz crystal, then divides it by two to make a pair of 3.2 GHz signals that are 90° apart, called I and Q. The second is the drive chain: two variable gain amplifiers scale I and Q separately, a summer adds them, and a buffer and power amplifier (PA) drive the result into the 50 Ω line. Any phase and amplitude can be made by picking the right mix of I and Q.

| | Target | Simulated result |
|---|---|---|
| Carrier frequency | 3.2 GHz | Within 0.2% about 0.6 µs after startup |
| Reference spur | None set | −99.9 dBc |
| Phase control | Full circle | 360°, at close to constant amplitude |
| Output power, buffer + PA | 10 dBm | 9.98 dBm |
| Output power, full drive chain | 10 dBm | 9.11 dBm |
| Output match to 50 Ω | None set | 29.97 dB return loss |

**My part:** I designed the I/Q variable gain amplifiers and the summer, which together set the phase and amplitude of the output. I also helped with other blocks, including the power amplifier, and with getting everything to work together.

All results are from schematic-level simulation in Cadence using the full process design kit (PDK) device models. The synthesizer and the drive chain were verified separately, with each one loaded by a model of the other.

{% include fig.html src="quantum-controller/chain.webp" alt="Cadence schematic of the drive chain" cap="Drive chain testbench: I and Q amplifiers, summer, buffer, and PA driving a 50 Ω load." %}

#### Technicals

##### I/Q Amplifiers and Summer (my blocks)
Each variable gain amplifier is a Gilbert cell. Two control voltages steer a fixed tail current between two oppositely connected input pairs, and the output depends on the difference between them. That lets the gain go smoothly from positive, through zero, to negative. Signed gains on both I and Q are what make the full 360° of phase reachable.

To add the two signals, both amplifiers push their currents into one shared LC load. Using an LC load instead of plain resistors does two jobs at once: it passes signals near 3.2 GHz, and it supplies DC current through the inductors with almost no voltage drop, which leaves more room for the signal to swing.

The catch is that everything connected to that node changes its resonance, including the amplifiers themselves and the buffer that follows. I dealt with that in two ways:
- A 4-bit switched capacitor bank tunes the load in 37.6 fF steps. With the buffer attached, it lands at 3.199 GHz. The tuning range is centered above 3.2 GHz on purpose, because layout parasitics will only ever pull it down.
- Resistors in parallel with the inductors limit how sharp the resonance is, so a small tuning error doesn't cost much gain.

<div class="fig-row">
{% include fig.html src="quantum-controller/vga.webp" alt="Gilbert cell variable gain amplifier schematic" cap="Gilbert cell variable gain amplifier." %}
{% include fig.html src="quantum-controller/capbank.webp" alt="Shared LC load with a 4-bit switched capacitor bank" cap="Shared LC load and 4-bit capacitor bank." %}
</div>
{% include fig.html src="quantum-controller/phase_sweep.webp" alt="Output phase versus frequency for ten I/Q settings" cap="Output phase for ten I/Q settings, spaced around the full circle at 3.2 GHz." %}

##### Buffer and Power Amplifier
The PA is a differential cascode with an LC balun that combines both sides into a single 50 Ω output. A series LC trap shorts out the second harmonic at 6.4 GHz while leaving the 3.2 GHz carrier alone.

Before tuning any of it, we characterized three of the PDK's spiral inductors at 3.2 GHz to see how lossy they really were. That decided where each one went: the inductor with the lowest series resistance went in the drain feeds, where the current is highest.

The buffer exists because the PA's input would otherwise load down the summer and detune it. It costs 5.5 dB of signal and 47 mW, but it lets each stage be tuned without disturbing the one before it. We chose to spend power on hitting the output level and match, so efficiency is low: the buffer and PA draw 117.6 mW together, for a power-added efficiency of about 8.5%.

<div class="fig-row">
{% include fig.html src="quantum-controller/pa.webp" alt="Cascode power amplifier with LC balun schematic" cap="Cascode PA, LC balun, and second harmonic trap." %}
{% include fig.html src="quantum-controller/pa_match.webp" alt="PA output reflection versus frequency with a sharp null at 3.2 GHz" cap="Output reflection, with the null placed at the carrier." %}
</div>

##### LC Oscillator and Phase-Locked Loop
The 6.4 GHz tone comes from an inductor and capacitor resonating together, with a cross-coupled pair of transistors adding back the energy the tank loses. Most of the capacitance is fixed, and a small part is voltage-controlled, which is what lets the PLL tune the frequency.

The PLL is a type-II, integer-N charge-pump design that multiplies the reference by 64. The divide-by-two that creates I and Q uses latches on opposite clock edges, so the 90° spacing comes from the structure itself. The charge pump uses a scaled-down replica and an op-amp to keep its up and down currents matched to within 0.74%, since any mismatch shows up as spurs on the output.

<div class="fig-row">
{% include fig.html src="quantum-controller/vco.webp" alt="LC VCO schematic" cap="Differential LC oscillator with output followers." %}
{% include fig.html src="quantum-controller/vco_wave.webp" alt="VCO differential output waveform" cap="Steady-state 6.4 GHz differential output." %}
</div>

#### Integrating the Oscillator and PLL
Putting the oscillator and the PLL together was where a lot of the real debugging happened.

**Not waiting on each other.** The PLL can't be tested without an oscillator, and ours wasn't ready yet. We closed the loop around a Verilog-A model of it first, so the PLL was already designed and debugged by the time the real one was dropped in.

**The oscillator died with real parts.** Our first version worked with ideal inductors, then stopped oscillating once we swapped in the real inductor model. The resistance in the winding was using up more energy than the transistors could supply. We fixed it by doubling the width of the cross-coupled pair and raising the bias current.

**The two blocks didn't want to be connected.** The divider's input would load the oscillator and pull it off frequency, and the two needed different DC bias points. Source followers now isolate the resonant tank from the divider, and coupling capacitors pass the 6.4 GHz signal while blocking DC, so the divider can set its own bias.

**The real loop behaved differently.** With the transistor-level oscillator in place, the loop still locked, but at a control voltage of 0.37 V instead of 0.50 V, and with more ringing. That points to the real oscillator having a higher tuning gain than our model, which makes the loop faster but less damped. It also leaks about 4 mV of ripple back onto the control voltage through the tuning capacitors. Even so, it settles within 0.2% of 3.2 GHz in about 0.6 µs, and the reference spur stays at −99.9 dBc.

{% include fig.html src="quantum-controller/pll_lock.webp" alt="PLL lock transient: output frequency and control voltage versus time" cap="Locking from startup with the transistor-level oscillator." %}
{% include fig.html src="quantum-controller/iq_lock.webp" alt="Reference and divider aligned at lock, and I and Q waveforms at 3.2 GHz" cap="At lock, the divided output lines up with the reference, and Q trails I by a quarter period." %}

#### What I took away
Almost every problem in this project lived at a boundary: ideal parts versus real ones, or one block versus the block it was driving. The PA alone gets within 0.02 dB of the target, and the full chain gives up another 0.87 dB once everything is loading everything else. Co-designing the interfaces mattered as much as the blocks themselves.

The clear next step is layout. The design is schematic-level, so routing parasitics would pull the oscillator down in frequency and could skew the 90° between I and Q. A layout-ready version would need more tuning range and symmetric, carefully matched routing on the differential paths.
