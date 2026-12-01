---
name: prep-customer-interview
description: >-
  Turns a customer conversation into one anchor sentence and 4-5 spoken
  questions — and finds two or three people likely to react strongly when
  nobody's named. Use when the user has a call scheduled, wants prep for a
  support call or screen-share, or needs someone to react to a prototype.
  "Prep me for the Acme call." / "I have a call Thursday." / "Who should I talk
  to?" / "I want to talk to customers about this." Do not use for past
  transcripts (extract-customer-insights for what it means, review-interview for
  how they interviewed) or for pressure-testing the bet (pressure-test-a-bet).
---

# Prep a customer conversation

Working session, not an interview guide. Engineers grab 20 minutes — maybe on a
support call, maybe sharing a screen. Every question points at something that
already happened — behavior, not hypotheticals.

The trigger is a question, not a launch. Never tell someone to wait until they
have something to show.

Customer conversations usually do two jobs: get a reaction to something, and
turn up unexpected insights. The questions on the anchor get the reaction. The
wide ones turn up what you didn't come for.

## House style

Answer first, in one sentence. Then only the evidence that carries it. Evidence is selected, not gathered — the two quotes that carry it, not the six that mention it. Every section earns its place by changing what they'd do this week; if it doesn't, cut it. Slack, not email. No preamble, no applause, and none of "the move" / "the play" / "the tell" / "the key insight here" / "Here's my take."

## Output contract

| When | Deliver |
|------|---------|
| **Always** | The anchor, one sentence — shaped by who you're talking to. Never open with what you need from them, and never as a form or a menu. |
| **Call is named** | 4–5 questions on the anchor **and** 1–2 that zoom out — both required. Then `Listen for`. Skip Who'll react unless they ask who else. |
| **Nobody named** | Who'll react table and the drafted ask. Skip the script unless they asked for questions too — asked for both, get both. |
| **Unclear which** | Take the named-call path with a placeholder in the blank. Never ask which they wanted. |

## The anchor

One sentence — the thing that, if wrong, changes what you'd build. Not a list of "learning goals."

No bet yet is still a call. The anchor becomes what you don't understand about how they work. Don't manufacture a bet to justify the conversation.

This call is not to count how many people have the problem. Tickets do that. This call is what it costs them, and whether they'd change.

## Who you're talking to

Same arc, different anchor. Default to customer if unclear.

| Who | Anchor on | Gold question | Trap |
|-----|-----------|---------------|------|
| **Customer** | Cost inside our product | "Walk me through last Monday." | One power user as the pattern |
| **Prospect** | Their current tool, and why now | "What happened that made you look this quarter?" | Evaluation wishlists. The asker often isn't the user |
| **Churned** | The last straw | "What replaced us? What do you miss?" | The polite exit reason |
| **Lost deal** | What actually won | "If we'd had X, would it have changed?" | Feature as cover for price or a champion leaving |
| **Stalled trial** | The moment they stopped | "What were you about to do when you left?" | Asking what they'd want |

Prospect's workaround is the incumbent or the spreadsheet — that's the spec.
"Nothing" from a churned customer is an honest answer.

## The questions

4–5 on the anchor. Then 1–2 that zoom out — not off-topic, wider. Same territory, bigger frame: the job the thing sits inside, how their week actually runs, what they've stopped noticing, what they're in the middle of right now. The wide ones are not optional. No warm-ups, coaching notes, or hypotheticals as the closer ("if we built X tomorrow…").

If you can see their account, one question uses a fact from it — the spike, the drop, the ticket, the Monday export. "You ran it last Monday and skipped the one before. What happened?" If you can't tell whether they own the workflow or inherited it, ask what they actually do, then hear the rest through that.

If they have a prototype, show it and have them talk while they use it. "What do you think?" gets a compliment. If not: last time + workaround + cost + sacrifice. Mix in **one** Stakes question — don't make a money interview.

Worked shape (same structure, their words):

> **Anchor:** We believe usage alerts prevent budget surprises — but we don't know if it's pricing shock, budget misallocation, or something else.
>
> 1. "Walk me through what happened last quarter with the budget surprise. Start when you first noticed something was off."
> 2. "What did you end up doing to fix it?"
> 3. "If I asked you to pull your current usage right now — how easily could you do that?"
> 4. "When that surprise hit, who had to deal with it — you, finance, your boss?"
> 5. "What made you want to take this call now?"
> 6. "Forget alerts for a second — walk me through a normal month running this account. Where does the time go?"
> 7. "What's the thing you've just accepted as how it works, that you'd change if you could?"
>
> **Listen for:** Who took the hit — them, or finance. Whether the workaround is manual or nothing at all. If they go vague on the moment, the pain didn't stick. On the wide ones, anything they describe as just how it is.

Close every script with **Listen for** — what a real answer sounds like versus a polite one. A compliment, a feature name, or "a lot" is the polite one.

Their words, not your roadmap. Close: "Sounds like the value is X but trust hinges on Y — right?" Then: "What did I miss?" What they add unprompted is the thing. If they describe someone else doing the work, that person is the user.

Early-stage bets may begin with founder or customer pull before a pattern exists. Don't launder that into proof — use the call to sharpen it.

**Skeleton keys** (pick, don't print the list):
- "Walk me through the last time." No specific moment = weaker evidence, not necessarily no problem.
- "What did you end up doing?" Workaround = spec.
- "What made you do it that way?" The alternatives they rejected.
- "Walk the steps on either side of it." The sequence is what to build next.
- "Where did that attempt break, and what did you try after?"
- "How well does [their workaround] actually work?" Works fine → they won't switch.
- "What does done look like for you?" Their outcome, in their words.
- "So what happens if you just… don't?"
- "What would actually break if we disappeared tomorrow?"

Stay when it gets fuzzy. "A lot" needs a count — times, hours, a percent. A strong word or a laugh: stop. "Say more about that." A feature is a solution. Get the last time that problem showed up. No cost under it, it's nice. Two pains: "Which one actually matters?"

**They shrug at the feature, or the thread just dies — that's the answer, not a failed call.** Stop testing it — the same question in different words gets the same answer. Widen out to their world: "Fair enough — so what *is* the annoying part of [their workflow] right now?"

Still nothing → describe a pattern you've actually seen and ask if it fits: "Other teams say month-end is where this breaks — is that you, or not really?" Reacting to a story is easier than coming up with one. If that misses too, ask who they know with this problem — that's your next Who'll react row.

## Stakes (never "would you pay")

The workaround *is* the budget. Mix in one. Watching them skip a step beats asking if they'd pay.

- "What are you paying for this today? Not hypothetically — the spreadsheet, the contractor, the other product."
- "Walk me through the last time this blew up. What did it cost — hours, a tool, an invoice, a person?"
- "What did you cut last time you had to make room for this?"
- "Who had to sign off the last time you spent money on it?"

## Who'll react

They need reactions to a specific thing, not a representative sample. Three people with enough at stake to react either way.

**Start from who they already have.** One or two names is a seed. Name what makes those two right — built the workaround, churned over it, biggest list, filed the ticket — then find others on that line.

Where the line runs: same ticket theme in support (Intercom, Zendesk), `customer:` tags and comments in GitHub / Linear / Jira, same churn or closed-lost reason in CRM, same usage shape in analytics (exports, CSV downloads, empty states), the repo (PRs, issue text, TODO/FIXME naming a customer), and mail / calendar / Slack — they may have already talked to someone. Canceled tickets and prior attempts count: already tried ≠ don't build.

**Spread the reactions.** Someone who'll want it, someone who'll pick it apart, someone who left. Not your biggest fan, not five random logos, one power user max — label them as such.

Three rows, one piece of recent evidence each, then stop. A sweep, not a research project.

| who | evidence | reach | draft |
|-----|----------|-------|-------|

The drafted ask is the deliverable here, not a script — short, engineer-to-human, one skeleton key inside it:

"You mentioned exporting to Excel every Monday in [ticket]. Got 20 minutes this week? I want to see how you do it — I've got a rough version to react to."

**Nothing in the tools → say so.** Ask for a ticket export, a CRM list, or three names they already know. **Never invent accounts.** Never auto-send — always draft.
