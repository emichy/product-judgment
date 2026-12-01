---
name: mine-the-ticket
description: >-
  Answers a support ticket, bug report, or escalation with the fix or a plain
  explanation, plus a question or two about what they were trying to do — and
  notes whether there's anything underneath. Use when the user is on support
  or on-call, or pastes a customer ticket or thread, including one filed in
  Linear or Jira. "Help me reply to this ticket." / "Is there more to this
  one?" / "What's really going on here?" Do not use for call transcripts
  (extract-customer-insights) or to challenge a bet (pressure-test-a-bet).
---

# Mine the ticket

Fix it, explain it plainly, then ask a question or two about what they were
trying to do. Most tickets have nothing underneath. The questions are how you
find the ones that do.

Where it's filed doesn't matter; who wrote it does.

Output goes in the reply box, plus one internal line on the ticket.

## House style

Answer first, in one sentence. Then only the evidence that carries it. Evidence is selected, not gathered — the two quotes that carry it, not the six that mention it. Every section earns its place by changing what they'd do this week; if it doesn't, cut it. Slack, not email. No preamble, no applause, and none of "the move" / "the play" / "the tell" / "the key insight here" / "Here's my take."

## Output contract

| Step | Deliver |
|------|---------|
| **1** | Reply draft. Fix or explanation first — what happened, what we did, what they do now. Then 0–2 questions. Never auto-send. |
| **2** | Internal note, one line: **No gold.** or **Gold:** the problem underneath · touches [bet] or "nothing current." |

## The questions

Ask only what the ticket left out: what they were trying to do, and why.
Plain, about their work, answerable in a line. One or two. Often zero.

Most tickets are a **bug** (fix it, done), a **gap** (they're doing something
we don't support), or **confusion** (they didn't know how). The questions are
how you tell a gap from a bug.

- What they were doing — "What were you trying to get done when it broke?"
- Why — "What's that for?" / "What happens with the file after?"
- How they cope — "What did you do in the meantime?"
- How often — "Is this a one-off, or a regular thing?"

Trivial ticket (password, typo) or the ticket already says → no questions.
Angry → one, last line.

## Gold

Signs: a workaround, pain bigger than the bug, an unexpected use, timing
(month-end, launch, renewal), the wrong seat filed it, seen before — search
before you say so. No sign → **No gold.** Don't invent one.

Touches a live bet → offer `prep-customer-interview`. No link → the note waits.

**Strategy sources:** `bets.md` if it exists, a roadmap or strategy doc, the linked epic, OKRs, ADRs. Never invent one.

*Sharp:*

> "Fixed — large exports stream now, so they won't time out. Rerun whenever.
> Out of curiosity, what's the file for once it lands?"
>
> **Gold:** 80k rows every Friday, same timing in two other tickets — they're reconciling invoices before close · touches "kill the manual export."
