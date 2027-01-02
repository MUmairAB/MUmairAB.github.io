---
order: 2
title: "CKAN Reader: an MCP server for government open data"
short_title: "CKAN Reader MCP server"
area: AI agents
when: "Dec 2026"
home: true
summary: "Lets an AI assistant answer questions from government open data. With it, a local model answered 31 of 36 test questions, against 17 with the portal's own API."
lead: "A Model Context Protocol (MCP) server that lets an AI assistant find, read and calculate with the open data of Toronto, the Government of Canada, or any other CKAN portal."
facts:
  Tools: "Five, and all of them only read"
  Tested with: "Qwen3.5 9B, run locally"
  Clients: "Claude Code, VS Code with Copilot"
  License: "MIT"
links:
  Code: https://github.com/MUmairAB/ckan-reader-mcp
  Demo: https://github.com/MUmairAB/ckan-reader-mcp/blob/main/docs/demo.md
  Evaluation: https://github.com/MUmairAB/ckan-reader-mcp/blob/main/docs/evaluation.md
figure:
  src: /images/projects/ckan-how.webp
  width: 1440
  height: 724
  alt: "You ask an AI assistant. Its model calls a tool of the server, which asks the open-data portal and returns a short result."
  caption: "How a question is answered. This one takes four tool calls."
---

## Problem

A language model cannot look up how many drinking water sources are open in Toronto today. The data is public, but the raw answers of the portal's API are long, and the API cannot add up or average.

## What I built

- Five tools that search for datasets, read one dataset, describe a table, read its rows, and calculate a count, sum or average.
- Every call is checked, every result is short, and the calculations are done in code and not by the model.
- It needs no key, and it runs on your own computer. The tests run on Linux, macOS and Windows.

## Results

<div class="scroll"><table class="nums">
<thead><tr><th>What the model could use</th><th>Questions answered, of 36</th></tr></thead>
<tbody><tr><td>The five tools</td><td>31</td></tr>
<tr><td>The portal’s API as one tool</td><td>17</td></tr>
<tr><td>No tools</td><td>1</td></tr></tbody></table></div>

The difference of 14 questions has a 95% interval from 6 to 21. The tools were not adjusted on these questions.

## Limits

This is one small model and a recorded copy of one portal. Language models proposed and reviewed the questions. The server reads only tables, and both versions did badly with questions that need two steps.
