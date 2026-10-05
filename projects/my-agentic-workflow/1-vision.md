---
title: "My agentic workflow: guarded subagents, focused context, and local-model offloading"
tags: ["agentic", "subagents", "context-engineering", "local-model", "workflow", "development"]
slug: "my-agentic-workflow"
summary: "Personal development workflow using guarded/autonomous subagents with focused context and local-model offloading."
status: "planned"
---

# My agentic workflow: guarded subagents, focused context, and local-model offloading

## Problem

Complex, multi-step development tasks are hard to keep coherent. A single long-running conversation accumulates context, drifts from the task at hand, and burns a large amount of tokens on irrelevant history. There is no clean way to give each subtask exactly the context it needs without also dragging in everything else the session has seen.

## Intended future post

A post describing my personal agentic development workflow and the concepts behind it:

- **Context engineering** - structuring exactly what information each subagent receives before it starts.
- **Focused context** - keeping each subagent's scope narrow and relevant so it does not wander.
- **Local-model offloading** - delegating lower-complexity subtasks to local models while reserving subscription models for the complex reasoning steps.
- **The workflow** - the concrete cycle of creating a PRD, then creating Tasks, then working the Tasks.
- **Guarded vs autonomous modes** - when to keep a subagent in a guarded (supervised) loop versus letting it run autonomously.

The post will tie these concepts together into the day-to-day process I use for planning and executing feature work.
