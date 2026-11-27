---
title: "Detection Engineering Lifecycle"
date: 2026-11-27 12:00:00 +0200
categories: [Projects, Detection Engineering]
tags: [detection-engineering, sigma, wazuh]
pin: true
toc: false
description: A growing collection of Sigma and Wazuh detections from my lab projects, with rule revisions, tuning decisions, and a record of what I verified.
---

**[View the detection rules on GitHub](https://github.com/Leshan3D/Detection-Engineering-Lifecyle)**

I use Git to preserve each project's initial detection baseline and record later revisions as commits. That history lets me follow rule changes, tuning decisions, and verification evidence from one lab project to the next.

## First entry: Volt Typhoon

The first entry collects Sigma and Wazuh rules for behaviors associated with published Volt Typhoon reporting. Browse the [project rules and validation record](https://github.com/Leshan3D/Detection-Engineering-Lifecyle/tree/main/projects/volt-typhoon), or read the [original Volt Typhoon lab write-up]({{ '/posts/volt-typhoon-lolbin-detection-engineering/' | relative_url }}). The lab write-up remains a separate project.

Wazuh rule **100204** remains as published, but whether it fired in the original NTDSutil test is unverified: I retired the lab before confirming it and no longer have access to that run's telemetry. See the [project validation record](https://github.com/Leshan3D/Detection-Engineering-Lifecyle/blob/main/projects/volt-typhoon/validation.md) for the evidence and limitations for all three rules.
