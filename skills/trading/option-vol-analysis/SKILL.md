---
name: option-vol-analysis
description: >-
  Compares implied volatility with realized volatility from a surface, option
  prices, and a price history the user already has. Use when the user asks
  whether an option looks expensive or wants a volatility briefing from those
  figures. It does not place an order.
license: Apache-2.0
metadata:
  category: trading
  subshelf: research
  tags: option, vol, analysis, trading
  added: "2026-11-30"
  featured: false
  source: import
  author: Anthropic
  authorUrl: "https://github.com/anthropics"
  authorKind: organization
  curator: Brandon
  upstream: anthropics/financial-services
  upstreamCommit: 3e32c2287dcb637c184c01cc0ad82d6af7e9bb0f
  upstreamPath: plugins/partner-built/lseg/skills/option-vol-analysis/SKILL.md
  upstreamLicense: Apache-2.0
  copyright: Copyright Anthropic
---

# Option vol analysis

Do this one job: an option vol analysis. Adapted from `anthropics/financial-services` at commit `3e32c2287dcb` (Apache-2.0). Copyright Anthropic

## Steps

1. Confirm the underlying, the expiry, and which series the user supplied: an implied-vol surface, option prices, or daily closes. Ask for a missing series instead of fetching one.
2. From the surface the user supplied, report at-the-money vol by expiry and the skew already in that file. Leave a tenor blank when that point is missing.
3. From the option prices the user supplied, report premium, delta, gamma, vega, theta, and implied vol only when those numbers are present.
4. From daily closes the user supplied, compute close-to-close realized vol for a window the user named. If no window was named, use 20 trading days and say so.
5. Compare that realized vol with the implied vol of the same tenor. Leave the comparison blank when either series is missing.
6. State whether implied vol sits above or below realized vol. Do not recommend a trade and do not send an order.
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft an option vol analysis from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short option vol analysis that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
