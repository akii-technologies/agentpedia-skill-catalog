---
name: improve-animations
description: >-
  Surveys animation and motion code and writes a prioritized audit with
  implementation plans. It does not edit the source. Use when the user asks to
  improve the animations, audit the motion, or plan animation fixes.
license: MIT
metadata:
  category: product
  subshelf: roadmaps
  tags: improve, animations, product
  added: "2026-11-30"
  featured: false
  source: import
  author: Emil Kowalski
  authorUrl: "https://github.com/emilkowalski"
  authorKind: person
  curator: Brandon
  upstream: emilkowalski/skills
  upstreamCommit: cdc447ac47ade70daa931b5134a56f9ba0b26e95
  upstreamPath: skills/improve-animations/SKILL.md
  upstreamLicense: MIT
  copyright: Copyright (c) 2026 Emil Kowalski
---

# Improve animations

Do this one job: an improve animations. Adapted from `emilkowalski/skills` at commit `cdc447ac47ad` (MIT). Copyright (c) 2026 Emil Kowalski

## Steps

1. Confirm the inputs the user actually supplied. Ask about a missing fact instead of inventing it.
2. Stack: framework, motion libraries (Framer Motion / Motion, React Spring, GSAP, plain CSS, WAAPI), component libraries (Radix, Base UI, shadcn/ui).
3. Where motion lives: global CSS/tokens (--ease-, --duration-), Tailwind config, keyframe definitions, transition/animate props, gesture handlers.
4. Conventions: existing easing tokens, duration scales, spring configs — plans must extend these, not invent parallel ones.
5. Personality: is this a playful consumer app or a crisp dashboard? Cohesion findings depend on it.
6. Frequency map: which animated elements are hit 100+ times/day (command palette, keyboard shortcuts, list hover) vs. occasionally (modals, toasts) vs. rarely (onboarding). This drives severity.
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft an improve animations from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short improve animations that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
