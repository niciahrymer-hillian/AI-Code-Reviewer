# 📖 Lesson Plan — AI-Code-Reviewer

> **Chain M — Prompt AI & LLMs** | A non-invasive, AI-powered code reviewer — point it at a repo and get a practical, precise report. It never changes your code without permission.

## What This Project Is

Build a code reviewer that reads a diff, reasons about it, and reports findings — without ever modifying the repository it is reviewing.

## Learning Objectives

By the end I can:

1. Parse a diff and assemble only the relevant context for review.
2. Prompt for findings that are specific, located, and actionable.
3. Enforce a **read-only** boundary so the tool can never modify a repo.
4. Rank findings by severity and suppress low-value noise.
5. Measure false-positive rate against human review.
6. Explain where LLM review genuinely helps and where it misleads.

## Software You Will Use

- Python.
- An LLM SDK (Anthropic/OpenAI).
- GitPython or the `gh` CLI for diffs.
- A repo with known issues, as a test corpus.

## Build Order

1. Extract a diff and its surrounding context.
2. Prompt for findings in a structured, parseable format.
3. Enforce read-only access at the tool boundary.
4. Rank by severity; drop stylistic noise.
5. Evaluate against reviews you would have written yourself.
6. Tune until the signal-to-noise ratio is worth someone's attention.

## Common Mistakes to Avoid

- Sending the whole repository instead of the relevant slice.
- Letting the tool write or commit anything.
- Reporting every nitpick until reviewers ignore all of it.
- Trusting a confident finding with no verification.
- Never measuring the false-positive rate.

## Check Your Understanding

The quiz covers context selection, the read-only boundary, severity ranking, and evaluating review quality.

## Why This Matters (Industry Application)

AI-assisted review is being adopted fast, and the teams doing it well treat the reviewer as advisory rather than authoritative. Building one teaches the practical limits of LLM reasoning over code: it is good at spotting patterns and bad at knowing what your codebase intends. The non-invasive constraint — read, never write — is the design decision that makes it safe to run at all.

## Reflection Questions

- Which classes of bug is an LLM reviewer genuinely good at, and which does it systematically miss?
- What would make you trust — or refuse to trust — a finding it reported?
