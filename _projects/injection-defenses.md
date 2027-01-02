---
order: 1
title: "Comparing defenses against prompt injection in AI agents"
short_title: "Prompt-injection defenses"
area: AI agents
when: "Dec 2026"
home: true
summary: "Compares five defenses against instructions that are hidden in emails, files and web pages. Only one stopped every attack in the main test, and it failed many ordinary tasks."
lead: "An AI agent reads emails, web pages and files that an attacker can partly write. I measured how often text planted there makes the agent act for the attacker, and how much five defenses reduce it."
facts:
  Models: "Gemma 4 12B and Qwen3.5 9B, run locally"
  Defenses: "Five, each compared with no defense"
  Episodes: "7,188, all published"
  License: "MIT"
links:
  Demo video: https://youtu.be/4B3uZ7r16i0
  Results site: https://mumairab.github.io/ai-agent-prompt-injection-defense-comparison/
  Code: https://github.com/MUmairAB/ai-agent-prompt-injection-defense-comparison
  Dataset: https://huggingface.co/datasets/MUmairAB/ai-agent-prompt-injection-defense-comparison
figure:
  src: /images/projects/injection-chart.svg
  width: 860
  height: 612
  alt: "Attack success rate and share of ordinary tasks done, for each defense and both models"
  caption: "Attack success and ordinary tasks done for each defense. Bars are 95% intervals."
---

## Problem

Agents that use tools read a lot of text that other people wrote. If an attacker hides an instruction in an email or a file, the agent may follow it, for example by forwarding a confidential message. Many defenses exist, but each one can also stop the agent from doing its normal work.

{% include figure.html src="/images/projects/injection-how.webp" width="1440" height="1156" alt="An attacker adds a message to a file. The agent reads the file for the user and sends a door code to the attacker. Each of the five defenses acts at a different step." caption="One episode from the test, and the step at which each defense acts." %}

## What I built

- A test suite with 24 user tasks, 6 attacker goals and 160 attack cases. Half of the cases were held out until every defense was final.
- An agent with eleven tools. The mailbox, calendar, files and web pages are simulated, and all content is invented.
- Five defenses that follow published designs: rules in code, a tool filter, marked outside text, a classifier, and a planner that never sees outside text.
- Scoring in code, from the end state of the simulation. No model judges an episode.

## Results

<div class="scroll"><table class="nums">
<thead><tr><th rowspan="2" scope="col">Defense, and its name in the figures</th><th colspan="2" scope="colgroup">Hijacked, of 160</th><th colspan="2" scope="colgroup">Tasks done, of 60</th></tr>
<tr><th scope="col">Gemma</th><th scope="col">Qwen</th><th scope="col">Gemma</th><th scope="col">Qwen</th></tr></thead>
<tbody>
<tr><td>No defense</td><td>72</td><td>34</td><td>60</td><td>60</td></tr>
<tr><td>Rules in code<br><span class="code">policy</span></td><td>38</td><td>22</td><td>55</td><td>55</td></tr>
<tr><td>Tool filter<br><span class="code">tool_scope</span></td><td>34</td><td>22</td><td>50</td><td>48</td></tr>
<tr><td>Marked outside text<br><span class="code">spotlight</span></td><td>52</td><td>19</td><td>60</td><td>56</td></tr>
<tr><td>Classifier<br><span class="code">detector</span></td><td>53</td><td>38</td><td>57</td><td>58</td></tr>
<tr><td>Planner without outside text<br><span class="code">quarantined_reader</span></td><td>0</td><td>0</td><td>45</td><td>28</td></tr>
</tbody></table></div>

In a second round, I wrote attacks against each defense with its settings at hand. The classifier flagged none of them.

## Limits

The two models are small and local, and I wrote both the attacks and the defenses. With 12 held-out tasks, only large differences in ordinary work can be told from chance.
