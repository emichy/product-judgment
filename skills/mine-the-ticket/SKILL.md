---
name: mine-the-ticket
description: >-
  Answers a support ticket, bug report, or escalation with the fix or a plain
  explanation, plus one or two questions that get under it — and notes whether
  there's anything underneath. Use when the user is on support or on-call, or
  pastes a ticket or thread. "Help me reply to this ticket." / "Is there more
  to this one?" / "What's really going on here?" Do not use for call
  transcripts (extract-customer-insights) or to challenge a bet
  (pressure-test-a-bet).
---

# Mine the ticket

Fix it, explain it plainly, then ask one or two questions that get under the
ticket. Most tickets have nothing underneath. The questions are how you find
the ones that do.

Output goes in the reply box, plus one internal line on the ticket.

## House style

Answer first, in one sentence. Then only the evidence that carries it. Evidence is selected, not gathered — the two quotes that carry it, not the six that mention it. Every section earns its place by changing what they'd do this week; if it doesn't, cut it. Slack, not email. No preamble, no applause, and none of "the move" / "the play" / "the tell" / "the key insight here" / "Here's my take."

## Output contract

| Step | Deliver |
|------|---------|
| **1** | Reply draft. Fix or explanation first — what happened, what we did, what they do now. Then 1–2 questions. Never auto-send. |
| **2** | Internal note, one line: **No gold.** or **Gold:** the problem underneath · touches [bet] or "nothing current." |

## The questions

Provocative, not a survey. About their work, not our feature. Answerable in a
line. Aim at what the ticket hints:

- The moment — "What were you in the middle of when it broke?"
- The workaround — "What did you do while it was down?"
- The stakes — "Who was waiting on this?"
- The bigger job — "What happens to the file after it lands?"
- The null — "If this feature vanished, what would you do on Fridays?"

Trivial ticket (password, typo) → no questions. Angry → one, last line.

## Gold

Signs: a workaround, pain bigger than the bug, an unexpected use, timing
(month-end, launch, renewal), the wrong seat filed it, seen before — search
before you say so. No sign → **No gold.** Don't invent one.

Touches a live bet → offer `prep-customer-interview`. No link → the note waits.

**Strategy sources:** `bets.md` if it exists, a roadmap or strategy doc, the linked epic, OKRs, ADRs. Never invent one.

*Sharp:*

> "Fixed — large exports stream now, so they won't time out. Rerun whenever.
> Two things I'm curious about: what do you do with the file once it lands?
> And who's waiting on it Friday when it doesn't?"
>
> **Gold:** 80k rows every Friday, same timing in two other tickets — they're reconciling invoices before close · touches "kill the manual export."
