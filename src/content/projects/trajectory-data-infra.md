---
title: Real-User Trajectory Training Data Infrastructure
description: Designing a trajectory tagging schema to analyse ~50K daily user–agent traces and matching them with curated GitHub repositories to synthesise tasks for mid- and post-training.
slug: trajectory-data-infra
role: Schema design and pipeline development
scope: Engineering · Huawei · Oct 2026–present
featured: true
order: 1
lang: en
draft: false
evidenceLinks: []
---

Many coding-agent data pipelines rely on benchmark-specific setups or heuristic task-generation rules (such as mining pull requests or constructing synthetic problems from repository heuristics) that can drift from how developers actually use agents. My current work focuses on building general-purpose training data infrastructure that turns everyday real user–agent usage into continuously refreshed signal for both mid-training and post-training.

## Trajectory tagging schema and daily pipeline

I designed a multi-dimensional **trajectory tagging schema** covering **domain**, **action type**, **interaction type**, **query value**, and **trajectory quality**, and built an analysis and tagging pipeline that processes **~50K real user–agent trajectories daily**.

Structured tags make it possible to filter out low-signal or noisy sessions, track which engineering capabilities users rely on in practice, and route high-value traces to downstream training stages without tuning everything around one benchmark.

## Repository profiling and trace–repo matching

Alongside trace analysis, I built a **GitHub repository profiling pipeline** that tags **domain**, **complexity**, and related repository signals across curated open-source repositories.

Each day, annotated user trajectories are matched against relevant repositories so downstream pipelines can synthesise domain-specific tasks and executable environments tailored to targets such as **DeepSWE** and **Terminal-Bench**. This extends our earlier [trajectory-driven post-training synthesis workflow](/projects/post-training/) into a general-purpose daily data engine.
