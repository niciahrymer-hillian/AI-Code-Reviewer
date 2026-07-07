# 🔍 AI-Code-Reviewer

### A non-invasive, AI-powered code reviewer — point it at a repo and get a practical, precise report. It never changes your code without permission.

![Chain M](https://img.shields.io/badge/Chain%20M-7C3AED?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

> ⬜ **Scaffold pending.** Part of **Chain M — Prompt AI & LLMs**. Inspired by [MindUrCode](https://github.com/Nishatlabiba98/MindUrCode).

## Why I built this
I wanted a code reviewer that helps me improve *existing* code — not just write new code — and that I can trust around my repos because it's **non-invasive by design**.

## What it does
Repo-level analysis (MindUrCode-style): **test-coverage gaps, unclear logic, missing documentation, refactoring opportunities** — "practical, precise, cost-conscious."

## The non-invasive contract (safety)
- **Reads and reports** — produces a review report / inline comments. It does **not** modify your code by default.
- **Branch / PR changes only with explicit permission** — if you approve, it may open a branch or PR with suggested fixes; it **never touches `main` and never auto-merges**.

## Tech (planned)
Python/FastAPI backend + Claude (latest model, via the claude-api patterns) for analysis; a small UI for the report. Cost-conscious prompting (chunking, only what's needed).

## Why This Matters (Industry Application)
Code review is a core engineering skill and a growing space for AI tooling. Building a *safe, non-invasive* reviewer shows I understand both LLM application design and the guardrails real teams require.

---
Part of the [Post-Bootcamp Challenge](https://github.com/niciahrymer-hillian/Post-Bootcamp-Challenge). Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
