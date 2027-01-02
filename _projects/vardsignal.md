---
order: 7
title: "VårdSignal: early warnings for elderly home care"
short_title: "VårdSignal"
area: Healthcare
when: "Apr 2026"
summary: "Shows which elderly patients at home should be checked first. Found 83.5% of the health problems with 16.0% false alarms, on 1,000 simulated patients."
lead: "A demo that learns the normal heart rate, activity, sleep and medication of each patient, and shows which patients should be checked first."
facts:
  Data: "Simulated patients only"
  Method: "Isolation Forest per patient and six rules"
  App: "Gradio, on Hugging Face Spaces"
  Type: "Team of two, Apache 2.0 license"
links:
  Live demo: https://huggingface.co/spaces/MUmairAB/VardSignals
  Code: https://github.com/MUmairAB/VardSignal-Early-Warnings-for-Elderly-Care-Using-AI
figure:
  src: /images/projects/vard-one.webp
  width: 1280
  height: 967
  alt: "Dashboard page of one simulated patient with four signals and the warning"
  caption: "One simulated patient in the dashboard. All names and patients are invented."
---

## Problem

A heart rate of 90 can be normal for one patient and unusual for another. A fixed limit misses this, so each patient is compared with their own normal values.

## How it works

- An Isolation Forest is fitted on the first 76 days of each patient.
- Each of the last 14 days gets an anomaly score, and six rules look for patterns such as a large drop in activity.
- The scores and the rules together give High risk, Watch or Stable, with a suggested next step.

## Results

<div class="scroll"><table class="nums">
<thead><tr><th>Method</th><th>Problems found</th><th>False alarms</th></tr></thead>
<tbody><tr><td>Rules and Isolation Forest</td><td>83.5%</td><td>16.0%</td></tr>
<tr><td>Rules only</td><td>79.7%</td><td>9.2%</td></tr>
<tr><td>Isolation Forest only</td><td>37.4%</td><td>7.6%</td></tr></tbody></table></div>

## Limits

This is a demo, not a medical device. The patients and their problems come from the same simulation, so real patients would be harder.
