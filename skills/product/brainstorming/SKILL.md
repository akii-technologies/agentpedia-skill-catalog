---
name: brainstorming
description: >-
  Turns a vague request into a short design note before any build starts. Use
  when the user asks to brainstorm a feature, a component, or a plan and has not
  picked an approach yet.
license: MIT
metadata:
  category: product
  subshelf: specs
  tags: brainstorming, design, product
  added: "2026-11-30"
  featured: false
  source: import
  author: Jesse Vincent
  authorUrl: "https://github.com/obra"
  authorKind: person
  curator: Brandon
  upstream: obra/superpowers
  upstreamCommit: 22f0b463e7a5e579904dd6211a520321035526f7
  upstreamPath: skills/brainstorming/SKILL.md
  upstreamLicense: MIT
  copyright: Copyright (c) 2025 Jesse Vincent
---

# Brainstorming

Do this one job: a brainstorming note before implementation. Adapted from `obra/superpowers` at commit `22f0b463e7a5` (MIT). Copyright (c) 2025 Jesse Vincent

## Steps

1. Confirm the inputs the user actually supplied. Ask about a missing fact instead of inventing it.
2. If the request already names the change and the constraint, restate that and stop. Do not open a second project.
3. When a non-trivial choice is missing, ask what outcome the user wants before listing approaches.
4. Lay out two or three approaches in the user's words. Mark any fact that is still unknown.
5. After the user picks one, write a short design note: the decision, the non-goals, and the check that would show it is done.
6. Show the note and wait. Do not start the implementation in this skill.
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: We should make onboarding feel faster. I have not picked a design. The only constraint is that we cannot add a new account field.

Agent: Asks what "faster" means in the user's words, then offers two approaches that keep the current fields. The note names the chosen approach, the non-goal of a new field, and the check that would show onboarding is faster. Nothing is built.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
