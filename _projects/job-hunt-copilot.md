---
order: 3
title: "Job-Hunt Copilot: a private job-search assistant"
short_title: "Job-Hunt Copilot"
area: AI agents
when: "Dec 2026"
home: true
summary: "Collects job postings and ranks them against your CV with a local language model. Your CV stays on your own computer. In early development."
lead: "Collects job postings, reads their requirements with a local language model, and ranks them against evidence from your CV and projects."
facts:
  Models: "Local only, through Ollama"
  Built with: "Python, FastAPI, SQLite"
  Runs on: "macOS, Linux and Windows"
  Status: "Early development"
links:
  Demo video: https://youtu.be/jr5fqXbcS6Q
  Code: https://github.com/MUmairAB/job-hunt-open-source-package
figure:
  src: /images/projects/jobhunt-jobs.webp
  width: 1280
  height: 1350
  alt: "Jobs page of the app with a list of postings and the match for one of them"
  caption: "The demo workspace, with sample postings and a fictional candidate."
---

## Problem

Reading and comparing job postings takes a lot of time. This tool does it on your own computer, so your CV and your applications are not sent to a cloud model.

{% include figure.html src="/images/projects/jobhunt-how.webp" width="1440" height="1044" alt="Job postings and your own files go into the app on your computer. It extracts the skills, matches them with your evidence and explains the result. You apply yourself." caption="How a posting goes through the app. It never applies for you." %}

## What it does

- Collects postings from public job boards, from pasted text, or from the open page through a Chrome extension.
- Extracts the skills, seniority and location with a local model, and quotes the posting for each value.
- Scores each job against evidence that you have confirmed, and shows the missing skills.
- Tracks applications from a mailbox export, and drafts text in which every claim cites its evidence.

## Limits

The project is in early development. The assistant and the speech features are still experimental, and no command submits an application.
