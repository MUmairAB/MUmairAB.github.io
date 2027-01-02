---
order: 4
title: "Testing NVIDIA's Ising decoders for quantum error correction"
short_title: "NVIDIA Ising decoding"
area: Quantum computing
when: "Dec 2026"
summary: "Tests two neural networks from NVIDIA that correct errors in quantum computers. They helped in NVIDIA's own setup, but made 5 to 15 times as many errors in two others."
lead: "NVIDIA released two neural networks that remove simple errors before a standard decoder corrects the rest. This project tests them in simulation and checks when their advantage holds."
facts:
  Models: "Ising Fast and Ising Accurate"
  Compared with: "PyMatching and correlated PyMatching"
  Type: "Individual project"
  Compute: "504 core-hours on the Fir cluster"
links:
  Code and results: https://github.com/MUmairAB/nvidia-ising-quantum-decoding
figure:
  src: /images/projects/ising-distance.webp
  width: 1261
  height: 562
  alt: "Logical error rate per round against code distance for four decoders at two error rates"
  caption: "Error rate of each decoder against code distance. Lower is better."
---

## Problem

Quantum computers need a decoder that finds and corrects errors. NVIDIA reported that its networks improve the standard decoder, while an independent study found no advantage at small code distances. I wanted to know what explains the difference.

## Method

- I first repeated NVIDIA's own simulated setup, then changed only the orientation of the code or only the noise.
- All decoders decode the same samples, and the tests and decision rules were fixed before each set of runs.

## Results

- In NVIDIA's setup, both networks made fewer errors than PyMatching alone at distances 5 and 7.
- In two of the three other orientations, the advantage turned into a large loss. After I swapped two input labels, it came back.
- Correlated PyMatching, a stronger classical decoder, made fewer errors than both networks at distances 7 to 13.

## Limits

All results come from simulated noise at distances up to 13. They say nothing about real hardware or decoding speed.
