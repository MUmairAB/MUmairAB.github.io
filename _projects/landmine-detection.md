---
order: 9
title: "Detecting buried landmines from a UAV with thermal imaging"
short_title: "Landmine detection"
area: Computer vision
when: "2024"
summary: "Finds a buried landmine from a UAV with a small thermal camera, in 44 of 50 trials. Accepted in the International Journal of Computational Vision and Robotics."
lead: "A low-cost UAV with a small thermal camera, and an image-processing pipeline that makes a buried test landmine visible from the air."
facts:
  Role: "First and corresponding author"
  Hardware: "Custom UAV, FLIR camera, Raspberry Pi"
  Software: "MATLAB"
  Status: "Accepted, forthcoming"
links:
  Paper (arXiv): https://arxiv.org/abs/2410.23998
  Journal record: https://doi.org/10.1504/IJCVR.2024.10066473
figure:
  src: /images/projects/landmine.webp
  width: 826
  height: 417
  alt: "An operator at a computer communicates with a UAV above a minefield with a buried landmine"
  caption: "The UAV images the minefield while the operator stays at a safe distance. Figure from the paper."
---

## Problem

Buried landmines are dangerous and expensive to locate on foot. Soil above a buried object heats and cools at a different rate from the ground around it, so a thermal camera can sometimes reveal it.

## What we built

- A custom UAV of about 1.2 kg that carries an 80×60 pixel thermal camera on a Raspberry Pi.
- A test minefield with a wax-filled landmine, imaged four times an hour in the morning and evening.
- A MATLAB pipeline that filters and enlarges the frames, and combines 44 images into one with the Karhunen–Loève transform. This brings out how the object heats and cools over time.

## Results

<div class="scroll"><table>
<thead><tr><th>Condition</th><th>Result</th></tr></thead>
<tbody><tr><td>Landmine present, 50 trials</td><td>44 detected (88%), 6 missed</td></tr>
<tr><td>Best flight altitude of 1, 1.5 and 2 m</td><td>1.5 m</td></tr></tbody></table></div>

## Limits

The tests use one object in one field. The final decision comes from looking at the segmented image, not from an automatic classifier.
