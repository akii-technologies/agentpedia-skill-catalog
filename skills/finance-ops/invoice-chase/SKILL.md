---
name: invoice-chase
description: >-
  Drafts an overdue-invoice reminder from the aging and payment history the
  user supplies. A good payer gets a gentle note and a repeat late payer gets a
  firm one. Use when the user asks who owes them money or wants a follow-up on
  an unpaid invoice. It does not send the note.
license: Apache-2.0
metadata:
  category: finance-ops
  subshelf: invoices
  tags: invoice, chase, finance
  added: "2026-11-30"
  featured: false
  source: import
  author: Anthropic
  authorUrl: "https://github.com/anthropics"
  authorKind: organization
  curator: Brandon
  upstream: anthropics/knowledge-work-plugins
  upstreamCommit: 5e504ae11498f2b8daa30d86b7dab97b2ecd8092
  upstreamPath: small-business/skills/invoice-chase/SKILL.md
  upstreamLicense: Apache-2.0
  copyright: Copyright Anthropic
---

# Invoice chase

Do this one job: an invoice chase. Adapted from `anthropics/knowledge-work-plugins` at commit `5e504ae11498` (Apache-2.0). Copyright Anthropic

## Steps

1. Confirm the customer, the amount, the due date, and the payment history the user supplied. Ask when one of those is missing.
2. Score the customer from that history only: good payer, occasionally late, or repeat late. Do not look up a payment processor.
3. Draft one reminder. A good payer gets a gentle note. A repeat late payer gets a firm note. Quote only amounts and dates the user supplied.
4. Leave a pay link blank unless the user pasted one.
5. Show the draft and wait. Do not send email and do not mark the invoice paid.
6. Name the history that set the tone, and the facts that were missing.
7. Validate the draft against that list: every claim traces to the user, and the gaps stay labeled unknown.

## Example

User: Draft an invoice chase from the notes in this message. Leave any figure I did not state as unknown.

Agent: A short invoice chase that uses only those notes, names the gaps, and points at the check that would show it is done.

## Boundaries

Do not publish the result, send it, or delete anything. Show the draft and wait. Do not install packages or phone a vendor. This skill does not invent metrics, people, or files the user did not provide.
