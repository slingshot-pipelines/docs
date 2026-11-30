---
sidebar_position: 1
---

# Pipeline

Actions for the pull request and push workflows that decide what to run and report the result.

| Action | Version | What it does |
|---|---|---|
| [`components-changed`](./components-changed.md) | `v1` | Detects which components changed, so a pull request or push runs only the checks it needs. |
| [`pr-ready`](./pr-ready.md) | `v0` | A single pass/fail gate that summarises the pull request checks. |
