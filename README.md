# loom-flow

**Turn your AI coding assistant into a stateful, document-driven collaborator —
one skill file, no install, no setup.**

Your AI starts every session empty. You re-explain the project, the decisions, and
where you left off. The conversation that figured everything out scrolls away and is
gone.

`loom-flow` fixes that. It makes your project's **markdown files the shared memory**
and teaches your AI to think, plan, and record *in those files* — so it picks up
exactly where you left off, this session or next week.

Works with Claude Code, Cursor, and any agent that supports skills.

## The idea

Every workstream lives in a small set of plain markdown docs:

```
docs/
  rate-limit/
    rate-limit-chat.md     ← where you and the AI think together
    rate-limit-idea.md     ← what we're building and why
    rate-limit-design.md   ← how: decisions, trade-offs
    rate-limit-plan.md     ← numbered steps, files touched
    rate-limit-done.md     ← what actually got built
```

The loop:

```
chat → idea → design → plan → do step → done
```

You drive. The AI writes a doc or implements a step only when you ask — and after
each step it **stops, records what it did, and waits**.

## Install

**Claude Code** — drop the skill into your skills folder:

```
# project-local
.claude/skills/loom-flow/SKILL.md

# or user-global
~/.claude/skills/loom-flow/SKILL.md
```

**Claude.ai** — upload `SKILL.md` via the sidebar's skill customization.

That's the whole install. No build, no config, no MCP server.

## See it work

**Session 1 — Monday.** You think out loud in `rate-limit-chat.md`:

```markdown
## Me:
I need rate limiting on the login endpoint.

## AI:
Two common approaches — fixed window (simple, but allows bursts at the
boundary) and token bucket (smooths bursts, slightly more state). For a login
endpoint I'd use token bucket keyed by IP. Want me to make this a plan?
```

You say "make a plan" → `rate-limit-plan.md`:

```markdown
---
type: plan
title: Login rate limiting
status: active
created: 2026-06-15
---

## Steps
1. ✅ Token-bucket middleware — src/middleware/rateLimit.ts
2. ⬜ Wire into login route — src/routes/auth.ts
3. ⬜ Make limit/window configurable — src/config.ts
```

You say "do the next step." The AI builds step 1 and records it in
`rate-limit-done.md`:

```markdown
## Step 1 — Token-bucket middleware
Added src/middleware/rateLimit.ts: in-memory bucket keyed by IP, 5 req / 60s.
Next: wire it into the login route.
```

Then it **stops**.

**Session 2 — Thursday.** Fresh terminal, three days later, zero context in the
model. You type:

> do the next step

The AI reads `rate-limit-plan.md` and `rate-limit-done.md`, sees step 1 is ✅,
implements step 2, appends to the done doc, marks it ✅, and stops.

**No re-explaining. No "where were we?" That's the whole point.**

### A second workstream — capturing a decision so it sticks

Resumability isn't only about steps. In `search-chat.md` you and the AI weigh
Postgres full-text search against a dedicated engine, and settle it. You say
"make this a design" → `search-design.md`:

```markdown
---
type: design
title: Product search
status: active
created: 2026-06-16
---

## Decision: Postgres full-text search (not Elasticsearch)
Catalog is ~50k rows and grows slowly. Postgres `tsvector` + a GIN index covers
ranking and typo-tolerance well enough, with zero new infra to run.

## Trade-off / revisit when
Move to a dedicated engine if the catalog passes ~1M rows or we need fuzzy
multi-language search — until then it's not worth the operational cost.
```

Three weeks later a teammate's fresh AI session asks "should we add Elasticsearch
for search?" — it reads `search-design.md`, finds the decision *and its revisit
threshold*, and answers from the record instead of reopening a closed debate.

**Decisions persist with their rationale and their expiry condition. The AI stops
relitigating settled questions.**

## The four rules it follows

1. **Reply inside the chat doc** — the conversation is durable, not scrollback.
2. **Load context before acting** — reread the docs, don't guess.
3. **One step, then stop** — you stay in control, the record stays honest.
4. **Record what you did** — every step leaves a trace the next one can use.

## When you outgrow it

`loom-flow` *asks* your AI to keep the loop. On a small project, asking is enough.

But asking isn't enforcing — on a bigger codebase, with longer memory or teammates,
a single skipped step or a silently-edited spec costs you.
**[Loom](https://github.com/reslava/loom)** is the full engine this skill is a taste
of, and it turns the loop from a request into a guarantee:

- **A gate that physically blocks off-loop edits** — every write goes through the
  workflow; nothing bypasses the record.
- **Derived state & automatic staleness** — change a design and every plan that
  depended on it is flagged stale, so specs propagate instead of silently rotting.
- **A doc graph** — ideas, designs, plans, and done docs linked into a navigable
  structure, with requirements coverage you can verify.

And it's not just a CLI — Loom ships a **VS Code extension** that turns the doc
graph into a workspace you can see and drive:

![Loom in VS Code](https://github.com/reslava/loom/raw/main/packages/vscode/media/loom-demo-workflow.gif)

- A **doc tree** of your weaves, threads, and docs with live status and filters.
- **The context shown and selectable** before each AI action — you see exactly what
  the AI will read, and can add or drop docs, so nothing runs on the wrong context.
- **Requirements per thread** — an explicit include/exclude spec, with coverage
  checked against the plan so scope can't silently drift.
- **One-click AI actions** — Generate, Refine, and Do-Step buttons that launch the
  AI on the right doc with the right context already loaded.
- **Doc operations** — create, rename, archive, drag-and-drop — no terminal needed.

Small project? Stay here. Serious, long-lived, document-heavy work? Loom.
