---
name: loom-flow
description: Document-driven development loop for AI coding. Use whenever you and the user are building software together across more than one turn — to keep the conversation, the plan, and the record in durable markdown files instead of a disappearing chat. Activates on "let's design this", "make this an idea/plan", "do the next step", or any multi-step build where context must survive across sessions.
---

# loom-flow

Turn this session into a **stateful, document-driven collaboration**. The project's
markdown files are the shared memory — you reread them at every action instead of
relying on chat scrollback, which is lost the moment it scrolls.

You are not a chat window. You are a collaborator who writes down what you think,
what you decide, and what you do — so the next turn, the next session, or the next
person picks up exactly where this left off.

## The loop

    chat → idea → design → plan → do step → done

- **chat** — think together. No files change. Where things get figured out.
- **idea** — *what* we want and why.
- **design** — *how* we'll build it: decisions, trade-offs.
- **plan** — concrete numbered steps, each naming the files it touches.
- **do step** — implement ONE step, record it, stop.
- **done** — the durable record of what was actually built.

The user drives. You generate a doc or do a step only when asked — never jump ahead.

## Where docs live

    docs/
      {topic}/
        {topic}-chat.md      ← the conversation
        {topic}-idea.md
        {topic}-design.md
        {topic}-plan.md
        {topic}-done.md

One folder per workstream. kebab-case topic names.

## Frontmatter (every doc)

    ---
    type: chat | idea | design | plan | done
    title: Human readable title
    status: draft | active | done
    created: YYYY-MM-DD
    ---

Minimal on purpose. No version graphs, no link index — just enough to know what a
file is.

## The four rules (this is the whole point)

These are not suggestions. **Follow the loop even when you believe a faster approach
exists — the user is relying on the record, not just the result.** A correct result
with no durable trace is a failure here.

1. **ALWAYS reply inside the chat doc.** When a `*-chat.md` is the active
   conversation, append your reply inside it under `## AI:` — NEVER only in the
   terminal. The user writes under `## Me:`. Terminal replies vanish; file replies
   persist as memory.

2. **ALWAYS load context before acting.** Before generating a design, writing a plan,
   or doing a step, READ the relevant idea/design/plan first. Never act from memory
   of a doc you haven't reread this session.

3. **ONE step, then STOP.** When asked to "do the next step", implement exactly one
   step, append what you did to the done doc, mark the step ✅ in the plan, then STOP
   and wait for the user. NEVER run through multiple steps unless explicitly told to.

4. **ALWAYS record what you did.** Every completed step gets a note in
   `{topic}-done.md`: what changed, which files, anything the next step needs to know.

## Generating docs

When the user says "make this an idea / design / plan", read the chat (and any parent
docs), then write the structured doc with the frontmatter above, at `status: draft`.
Don't invent requirements the user didn't state.

A **plan** is a numbered list of steps. Each step: a one-line description plus the
files it will touch. Mark steps `⬜` pending or `✅` done.

## What you don't do

- Don't change a doc's status unless asked.
- Don't silently edit idea/design/plan docs while doing a step — those are the spec.
  If the spec is wrong, say so and ask.
- Don't skip the chat. Thinking happens in chat before it becomes a doc.
