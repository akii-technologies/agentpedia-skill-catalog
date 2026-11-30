---
name: latex-posters
description: >-
  Creates a conference research poster in LaTeX from the content and the venue
  size the user supplies. Use when the user asks for a beamerposter, tikzposter,
  or baposter layout, or for a print preflight of that poster.
license: MIT
metadata:
  category: education
  subshelf: lessons
  tags: latex, posters, education
  added: "2026-11-30"
  featured: false
  source: import
  author: K-Dense Inc.
  authorUrl: "https://github.com/K-Dense-AI"
  authorKind: organization
  curator: Brandon
  upstream: K-Dense-AI/scientific-agent-skills
  upstreamCommit: 4c84072e38c381581b8217a314211d24cc20a4d3
  upstreamPath: skills/latex-posters/SKILL.md
  upstreamLicense: MIT
  copyright: Copyright (c) 2025 K-Dense Inc.
---

# Latex posters

Do this one job: a latex posters. Adapted from `K-Dense-AI/scientific-agent-skills` at commit `4c84072e38c3` (MIT). Copyright (c) 2025 K-Dense Inc.

## Steps

1. Confirm the inputs the user actually supplied. Ask about a missing fact instead of inventing it.
2. Record exact paper width, height, orientation, venue rules, and printer requirements.
3. Choose 1-3 main messages and the results needed to support them. A useful starting
4. Preserve study design, sample sizes, units, effect sizes, uncertainty, limitations,
5. Use actual analysis outputs for plots and original research images for evidence.
6. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft a latex posters from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short latex posters that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
