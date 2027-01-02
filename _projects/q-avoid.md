---
order: 5
title: "Q-Avoid: satellite collision risk with quantum amplitude estimation"
short_title: "Q-Avoid"
area: Quantum computing
when: "Oct 2026"
home: true
summary: "Estimates the risk of a satellite collision with a quantum algorithm. 1st place out of 26 projects in Atlantic Canada at the Qollab x IonQ Hackathon 2026."
lead: "A satellite operator needs the probability of a collision before spending fuel on a maneuver. <span class=\"nb\">Q-Avoid</span> compares Monte Carlo sampling with a quantum algorithm on real data from the European Space Agency."
facts:
  Award: "1st place, ACENET (Atlantic Canada)"
  Data: "365 real events from ESA"
  Method: "Amplitude estimation, 7 qubits, Qiskit"
  Type: "Team project, MIT license"
links:
  Code: https://github.com/MUmairAB/q-avoid
  Hackathon results: https://qollab.xyz/explore/hackathon-2026/acenet
  NB Tech News: https://nbtechnews.ca/articles/unb-qollab-ionq-acenet-q-avoid-2026
figure:
  src: /images/projects/qavoid-error.webp
  width: 770
  height: 495
  alt: "Relative error against number of calls: the quantum method falls faster than Monte Carlo"
  caption: "Error against cost on one real event. The quantum error falls close to 1/N, Monte Carlo close to 1/√N."
---

## Problem

A typical rule is to move the satellite when the probability of collision is at least 1 in 10,000. Monte Carlo needs about one million samples to estimate such a rare event with 10% error.

## Method

- The relative position and its uncertainty are projected onto a plane, and a circuit with 7 qubits encodes the collision probability.
- Maximum-likelihood amplitude estimation reads the probability from the measured counts.
- Both methods are compared at equal cost, in calls to the uncertainty model.

## Results

<div class="scroll"><table class="nums">
<thead><tr><th></th><th>Monte Carlo</th><th>Quantum</th></tr></thead>
<tbody>
<tr><td>Calls for 10% error at 1 in 10,000</td><td>about 1 million</td><td>26,200</td></tr>
<tr><td>Correct maneuver decisions, 286 events</td><td>87.6%</td><td>97.7%</td></tr>
<tr><td>Correct decisions, 103 hard events</td><td>72.3%</td><td>93.7%</td></tr>
</tbody></table></div>

{% include figure.html src="/images/projects/qavoid-cost.webp" width="770" height="495" alt="Calls needed for 10% error as collisions get rarer" caption="The advantage grows as collisions get rarer." %}

## Limits

The advantage is in the number of calls, not in running time. All results come from simulation without noise, and the deepest circuit is too long for current devices.
