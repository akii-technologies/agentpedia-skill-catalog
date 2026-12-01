---
name: gtm-board-and-investor-communication
description: >-
  Drafts a board or investor update from figures and decisions the user
  supplies. Use when the user is preparing a board meeting, an investor note, a
  quarterly review, or a message about a missed number.
license: MIT
metadata:
  category: sales-gtm
  subshelf: discovery
  tags: gtm, board, investor, sales
  added: "2026-11-30"
  featured: false
  source: import
  author: "Smit Patel"
  authorUrl: "https://github.com/github"
  authorKind: organization
  curator: Brandon
  upstream: github/awesome-copilot
  upstreamCommit: 2824beb742e016ff49afa323849982ffadecbf67
  upstreamPath: skills/gtm-board-and-investor-communication/SKILL.md
  upstreamLicense: MIT
  copyright: "Copyright GitHub, Inc."
---

# Gtm board and investor communication

Do this one job: a gtm board and investor communication. Adapted from `github/awesome-copilot` at commit `2824beb742e0` (MIT). Copyright GitHub, Inc.

## Steps

1. Confirm the inputs the user actually supplied. Ask about a missing fact instead of inventing it.
2. List only the figures the user supplied. Leave ARR, burn, runway, and pipeline blank when the user did not give them.
3. Use a green, yellow, or red mark only when the user already labeled that figure. Do not invent a health color.
4. Write the narrative in the user's words: the market context and the strategic update. Keep it short enough to read before the meeting.
5. If a point can be read in the pre-read, do not script it as a live presentation.
6. Close with the questions the user wants the board to answer. Leave a question out when the user did not ask it.
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft a gtm board and investor communication from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short gtm board and investor communication that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
