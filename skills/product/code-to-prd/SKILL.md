---
name: code-to-prd
description: >-
  Writes a product requirements document by reading a codebase the user already
  has: pages, fields, routes, and endpoints. Use when the user asks to
  reverse-engineer requirements from that code.
license: MIT
metadata:
  category: product
  subshelf: specs
  tags: code, to, prd, product
  added: "2026-11-30"
  featured: false
  source: import
  author: Alireza Rezvani
  authorUrl: "https://github.com/alirezarezvani"
  authorKind: person
  curator: Brandon
  upstream: alirezarezvani/claude-skills
  upstreamCommit: b0f2dfc1c27038155a910f7bc045d68b6e583a93
  upstreamPath: product-team/code-to-prd/skills/code-to-prd/SKILL.md
  upstreamLicense: MIT
  copyright: Copyright (c) 2025 Alireza Rezvani
---

# Code to prd

Do this one job: a code to prd. Adapted from `alirezarezvani/claude-skills` at commit `b0f2dfc1c270` (MIT). Copyright (c) 2025 Alireza Rezvani

## Steps

1. Confirm the inputs the user actually supplied. Ask about a missing fact instead of inventing it.
2. Global state — user info, permissions, feature flags, config
3. Shared components — layout, nav, auth guards, error boundaries
4. Enums & constants — status codes, type mappings, role definitions
5. API base config — base URL, interceptors, auth headers, error handling
6. Database models (backend) — entity relationships, field types, constraints
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft a code to prd from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short code to prd that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
