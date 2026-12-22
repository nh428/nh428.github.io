---
layout: post
title: 'RISC-V Multi-Core Processor'
description: 'A four-core pipelined RISC-V processor in Verilog with banked caches, a branch target buffer, and a ring network.'
image: /assets/img/thumbs/riscv.jpg
context: 'Coursework for ECE 4750, Computer Architecture.'
skills: ['Verilog', 'RISC-V', 'Pipelining', 'Cache design', 'On-chip networks', 'Verification', 'C']
---

This is a four-core processor that runs a subset of the RISC-V instruction set, built from the ground up in synthesizable Verilog. It started as a single five-stage pipelined core with forwarding, hazard detection and stalling, instruction and data caches, and an iterative multiplier. We then connected four of those cores with a ring network to make a multi-core system, and optimized the whole thing around a sorting benchmark.

Full details are in the [multi-core lab report](https://www.overleaf.com/read/vhjkdttttvtz#0044bd) and the [single-core lab report](https://www.overleaf.com/read/zfrfprnvpjzb#fe1304).

{% include fig.html src="proj-3/singleandmulti.webp" alt="Single-core and multi-core system diagrams" cap="From one core to four." %}

#### Optimizations
**Ring network.** The routers use distance-based routing and round robin arbitration, so messages take the short way around and no core gets starved.

{% include fig.html src="proj-3/ring.webp" alt="Ring network with four routers" %}

**Single-cycle cache hits.** Read hits are by far the most common case, so we built a pseudo-parallel cache to finish them in one cycle. It reads the data at the same time as it checks the tag, then uses control signals to confirm the data was valid before the cycle ends.

{% include fig.html src="proj-3/Cache.webp" alt="Banked cache datapath diagram" %}

**Branch target buffer.** Branches are resolved in the X stage of our F D X M W pipeline, so a wrong guess means flushing instructions. We added a small table in the F stage that remembers the last four entries of history for each branch and uses them to predict which way it will go.

**Software.** We picked quicksort for the benchmark because it splits well across cores. Our C version switches to insertion sort for small pieces of the array, which avoids the cost of recursive function calls where they aren't worth it.

#### Design and testing
The datapath is made of basic blocks like registers, muxes, and register files, with control logic deciding how data moves for each instruction. We were given a basic test suite, but it was on us to write enough tests to trust the processor. We built up an extensive set of our own alongside the design.

{% include fig.html src="proj-3/ProcessorForwarding.webp" alt="Five-stage pipelined processor datapath with forwarding" cap="Pipelined datapath with forwarding." %}

Diagrams are from the [ECE 4750 course handouts](https://www.csl.cornell.edu/courses/ece4750/handouts/ece4750-lab4-sys.pdf).
