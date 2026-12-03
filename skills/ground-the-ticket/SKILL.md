---
name: ground-the-ticket
description: >-
  Checks a ticket against what customers actually do before the build — who
  it's for, whether the ticket matches their behavior, and the decision it
  leaves open. Use when the user picks up a ticket, starts a branch, or writes
  a PR. "I'm picking up LIN-482." / "Who is this for?" / "Does this ticket
  match what customers do?" / "Write the why for this PR." Do not use to
  decide whether to build (pressure-test-a-bet) or for interview prep
  (prep-customer-interview).
---

# Ground the ticket

The decision's made. Before the code, give whoever's building it — the
engineer and their agent — the customer and strategy context the ticket left
out, so the calls it doesn't spell out go the right way. Optional on small
tickets.

Output goes in the ticket as a comment, or the PR as a `## Context` section.

## House style

Answer first, in one sentence. Then only the evidence that carries it. Evidence is selected, not gathered — the two quotes that carry it, not the six that mention it. Every section earns its place by changing what they'd do this week; if it doesn't, cut it. Slack, not email. No preamble, no applause, and none of "the move" / "the play" / "the tell" / "the key insight here" / "Here's my take."

## Find it first

Search before you write: the ticket's links and comments, linked issues,
support or CRM if connected, the repo (git log, TODO/FIXME naming a customer).
**Strategy sources:** `bets.md` if it exists, a roadmap or strategy doc, the
linked epic, OKRs, ADRs. Never invent one.

## Deliver

1. **Line 1:** does the ticket match what customers do? "Matches." / "Ticket
   asks for a chart; all three accounts export to Sheets."
2. **Evidence, three max:** who, what they do instead, one quote or ticket link
   each. Behavior, not a feature request.
3. **The open decision**, if the ticket leaves one — the unknown that would
   change the code. Ask it first, or build so it's cheap to change.
4. **Serves**, one line, only if a bet or strategy doc turns up. Strategy only
   (tech debt, platform) → the evidence is the engineering cost: "Every new
   integration copies 400 lines of auth glue."

Every line has a source. No source → say so. Unknown is useful; a guess isn't.
Fill gaps only — what the ticket already says, skip.

## When the search comes back thin

- **Nothing in the ticket, repo, or tools** → don't write blanks. One line: "Who asked for this?" Stop.
- **Can't say who it's for or what they do instead** → not ready. Offer `pressure-test-a-bet`.
- **Customer and strategy pull different ways** → that's line 1.

**Big, or a fork in the ticket** (two ways to build it, hard to undo, or the
open decision is one a customer could answer) → offer `prep-customer-interview`
for who'll react, seeded with the accounts you found. Small ticket → skip it.

*Sharp:*

> Ticket asks for a chart; all three accounts export to Sheets.
>
> Ops leads at Acme, Brightline, and Corva pull Monday tasks into Sheets to build a status report (ZD-881, ZD-902, Acme call notes). "I pull the CSV Monday mornings."
>
> Open: do they edit the sheet after export? If yes, we're replacing a doc, not a view.
>
> Serves the Q1 bet to kill the Monday export.
