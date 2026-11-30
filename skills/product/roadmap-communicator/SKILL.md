---
name: roadmap-communicator
description: >-
  Write roadmap narratives, release notes, changelogs, stakeholder updates. Use
  whenever the user explains plans to execs, engineers or customers.
license: MIT
metadata:
  category: product
  subshelf: roadmaps
  tags: roadmap, communicator, product
  added: "2026-11-30"
  featured: false
  source: import
  author: Alireza Rezvani
  authorUrl: "https://github.com/alirezarezvani"
  authorKind: person
  curator: Brandon
  upstream: alirezarezvani/claude-skills
  upstreamCommit: b0f2dfc1c27038155a910f7bc045d68b6e583a93
  upstreamPath: product-team/skills/roadmap-communicator/SKILL.md
  upstreamLicense: MIT
  copyright: Copyright (c) 2025 Alireza Rezvani
---

# Roadmap communicator

Do this one job: a roadmap communicator. Adapted from `alirezarezvani/claude-skills` at commit `b0f2dfc1c270` (MIT). Copyright (c) 2025 Alireza Rezvani

## Steps

1. Confirm the inputs the user actually supplied. Ask about a missing fact instead of inventing it.
2. Now / Next / Later fits uncertain dates. State direction and leave a date blank when the user did not supply one.
3. A timeline roadmap fits a fixed date the user named. List only the risks and dependencies the user supplied.
4. A theme-based roadmap groups work by the problem or objective the user named.
5. Match the note to the reader the user named: board, engineering, or customers.
6. For a release note, lead with the user-facing change. Leave internal implementation detail out unless the reader is engineering.
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft a roadmap communicator from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short roadmap communicator that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
