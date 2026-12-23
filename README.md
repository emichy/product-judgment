# product-judgment

Product judgment for engineering teams where the person writing the code owns the bet. Also for forward deployed engineers (FDEs) who ship into the product.

For a feature request or a bet you're about to build. For a ticket you're picking up, and the customer behind it. For finding who to talk to, or a call that's coming up. For a transcript, when you need what you missed or what it means. For the per-account builds, when you need the one call for everyone else. For telling the team, or your CEO, what to decide.

Customer → software → customer, fast.

Engineers who can show the signal ship stronger work, faster. These skills don't think for you. They get you to the customer faster, and back to the code with something real. No specs. No frameworks. Not a PM in a box.

Quick install into Claude Code, Claude Desktop, Cursor.

## Skills

| Skill | Use when |
|-------|----------|
| `pressure-test-a-bet` | Idea, request, or bet to challenge |
| `ground-the-ticket` | Picking up a ticket — check it against what customers do |
| `prep-customer-interview` | Need a person to talk to, or a call's coming up |
| `review-interview` | How the call went, what you missed |
| `extract-customer-insights` | What the call means for the product |
| `read-the-field` | Per-account builds — the one call for everyone else |
| `make-it-land` | Internal ask that has to move a decision |

## Install

### 1. As a plugin

The plugin is how Claude and Cursor keep skills up to date. Install it once, get updates after that.

**Claude Code** — run these one at a time; the first registers the marketplace, the second installs from it:

1. `/plugin marketplace add emichy/product-judgment`
2. `/plugin install product-judgment@product-judgment`

**Claude Desktop / claude.ai** — **Customize → Plugins → Add → Add marketplace → Add from a repository**. Paste `https://github.com/emichy/product-judgment`, **Sync**, then open **Product Judgment** and **Install**.

**Cursor** — **One click from the directory** [https://cursor.directory/plugins/product-judgment](https://cursor.directory/plugins/product-judgment)

Or from inside Cursor: **Customize → Plugins → Add Marketplace → Import from Github**. Paste `https://github.com/emichy/product-judgment`, then install **Product Judgment**.

Updating later: `/plugin marketplace update product-judgment` then `/plugin update product-judgment@product-judgment` in Claude Code; the **Update** button in Claude Desktop and Cursor.

Installed as a plugin, the skills are namespaced — `/product-judgment:pressure-test-a-bet`. Ugly, and that's how Claude plugins work.

### 2. Anyone — one command

Works everywhere, Codex included:

```bash
npx skills add emichy/product-judgment
```

Via [skills.sh](https://skills.sh/emichy/product-judgment). No plugin UI required.

Installed this way the skills aren't namespaced — `/pressure-test-a-bet`.

### 3. Manual — just the files

```bash
git clone https://github.com/emichy/product-judgment.git
mkdir -p ~/.claude/skills
cp -r product-judgment/skills/* ~/.claude/skills/
```

| Client | Path |
|--------|------|
| Claude Code / Claude Desktop | `~/.claude/skills/` (you) or `.claude/skills/` (commit to the team repo) |
| Cursor | `~/.cursor/skills/` or `.cursor/skills/` |
| Codex | `~/.codex/skills/` or `.codex/skills/` |

Installed this way the skills aren't namespaced — `/pressure-test-a-bet`.

## Prompting your assistant

Describe the outcome; the right skill loads itself. For example:

- "Pressure-test this: we should build a health dashboard so CSMs can see at-risk accounts before renewal."
- "I'm picking up LIN-482. Who is this for, and does the ticket match what they do?"
- "Which customers or prospects should I talk to about that, and give me some creative questions to ask."
- "Extract some insights from this call." *(paste the transcript)*
- "What's everyone shipping for customers? Do we have a global thing here?"
- "How can I ask better customer questions?"
- "Help me pitch this to my CEO in three sentences."
- "Help me build conviction in this bet."

Or invoke a skill by name. Either works.

Originally started as [Lisnloop](https://lisnloop.com) — a free agent for product engineers. Now as a set of skills that work with any AI agent.

MIT · PRs that add hedging get closed.
