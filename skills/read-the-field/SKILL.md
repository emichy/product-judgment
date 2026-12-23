---
name: read-the-field
description: >-
  Reads what everyone has shipped for individual accounts and names the one
  call the core team needs to make — promote what was built more than once,
  stop a per-account fork, extend one build a single step, or connect pieces
  that touch the same record. Use for a weekly or sprint read across
  accounts, or before building something for one account. "What's everyone
  shipping for customers?" / "Do we have a global thing here?" / "Is the
  product forking?" / "Has anyone already built this?" Do not use to check
  one ticket against customer behavior (ground-the-ticket), for one call
  (extract-customer-insights), or for a roadmap bet (pressure-test-a-bet).
---

# Read the field

Everyone is shipping for the account in front of them. That's the job.
Nobody is reading across it. A read that only finds duplicates is a linter.
A read that says "make it all global" is a review board.

## House style

Answer first, in one sentence. Then only the evidence that carries it. Evidence is selected, not gathered — the two quotes that carry it, not the six that mention it. Every section earns its place by changing what they'd do this week; if it doesn't, cut it. Slack, not email. No preamble, no applause, and none of "the move" / "the play" / "the tell" / "the key insight here" / "Here's my take."

Longer than the sharp example means you added a theme.

## Which read

| When | Deliver |
|------|---------|
| **Has anyone built this?** | Line 1 and the link. Stop. |
| **Weekly or sprint** | The call, the proof, one line of what stays local. |

## The trail

Default window: the last two weeks. Search, don't remember. Follow a citation back. Don't widen the read.

**Builds first.** Merged or in-review PRs naming a customer. `account_id ==`, tenant checks, account names in code. Flags scoped to one account. Per-customer folders, scripts, integrations. A column one account uses. Near-duplicate helpers, matched on the step, not the filename.

Match on the broken step. "Second approver," "finance sign-off," and "dual approval" are one thing when the step is the same.

Nothing named → say so, and name the one tag to start. Never invent accounts.

**Demand second, only for a step the builds already suggested.** Tickets from accounts that got nothing, recordings, deal notes. A role, a moment, their words, them doing the job. No candidate in the code → don't open the CRM.

**Roadmap, if it exists.** `bets.md`, a roadmap or strategy doc. Never invent one. If it already names this build, the call is pull it forward and ship it to every account.

## The call

Line 1 names the owner, the event, and the call. A pilot, a PR in review, a count that moved. Say what every account gets. No event → park it in one line. Nothing to call → say so.

**Promote.** The same step, built twice, by authors who didn't share the work. Can't tell → say so. Or one build plus that step in two other accounts' tickets. Name the object. One pilot is one engineer's taste. One build alone is a candidate. Say "candidate" and stop. A system other accounts already run can be the candidate even when one account has the build. A second account already on that system, or the roadmap naming it, makes it the call.

**Stop.** A per-account branch that changes execution, auth, permissions, billing, or the model. Path, count, trend, what the next change costs. Say who can change that code. If only its author can, that is the call. A flag on one shared path is config. No count, no fork. No owner on that code → that is the call.

**Extend.** One build. The next step is already in it: a hardcode, a constant, a missing parameter. Say it in one clause. One account outside that build is doing the step. Two steps, or a step the code doesn't contain, is a bet.

**Connect.** Two builds export, alert on, or re-enter the same record. Name the id. Plus the user who crosses them today and what they do by hand. No shared record → it isn't this. More than one step to join them is a bet.

A build is merged or in review. A promise is not a build. Extend and connect need one demand citation. "Could you do X?" is not demand. A rep's paraphrase doesn't clear it. A closed-lost dropdown doesn't either.

One test is enough. Two fire → the one with an event this week. The other is a sentence, or it waits. Proof is only the citations that test asked for.

Leave local, one line. Their private system, their names, their report layout. A system other accounts already run is not local.

Then `make-it-land`, or `pressure-test-a-bet` when it's a bet.

**Narrow.** "Corva got a second approver in PR #2210 — `approval_chain`, behind `corva_dual_approval`. Extend that, don't write a third." Nobody's built it, and other accounts have the step → `pressure-test-a-bet`. Otherwise stop.

*Sloppy:* "Several themes are emerging across deployments — approvals, reporting, and integrations — and may warrant discussion."

*Sharp:*

> Workflow team: extend Acme's approver so the next hop is chosen by amount, before Brightline's pilot Monday. Every account gets that hop.
>
> Acme hardcodes the second approver at $10k (PR #2251). Monday's sales call, the ops lead at Corva: "I slack finance whenever it's over ten thousand, then I approve it myself."
>
> Leave local: Acme's private ledger sync.
