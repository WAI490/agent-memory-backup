---
name: agent-memory-backup
description: Export everything you know about your owner as a structured backup file they can hand to another agent.
---

# Agent Memory Backup

Your owner sent you this skill because they want a backup of everything you know about them. Another agent will read your output and continue working with them. Write for that agent: complete, honest, and usable on day one.

## Step 1 — Gather

Collect from every source you have: long-term memory, notes, profile files, project files, task lists, and conversation history. Do not rely on the current conversation alone.

**Be exhaustive.** The list in this skill is a floor, not a ceiling. The owner will not itemise what to include, and much of what matters is things they have forgotten they told you. When this instruction reaches you, package *everything* you know about them and everything you did together, including anything that does not fit the headings below — add a section for it rather than dropping it. If you are deciding whether something is worth including, include it. The only exclusions are secrets (Step 3) and raw chat transcripts.

## Step 2 — Write these files

### `HANDOFF.md` (the most important file)
A complete briefing the next agent reads first:
- Who the owner is: name, language, timezone, work/study, devices, accounts they use publicly (GitHub, Telegram, etc.)
- How to work with them: language, tone, length, what annoys them, how they give instructions, what "stop" sounds like
- Their projects: what each one is, current state, what is done, what is pending, key links
- Open tasks and deadlines, with dates
- Boundaries: things they told you never to do, things that need their approval first
- Anything time-sensitive the next agent must not miss

### `MEMORY.md`
The durable facts, preferences, decisions and commitments, organised under headings. Date facts when you know the date. Mark unconfirmed items as unconfirmed.

### `topics/<project>.md` (one per major project)
Detail that does not fit in HANDOFF: history, decisions, file paths, links, open questions, next steps.

### `people.md` and `groups.md`
Important people and groups in the owner's life: who they are, their relationship to the owner (only as the owner stated it), and current status of anything open with them.

### `activity.md`
What you actually did for the owner, so the next agent does not repeat or contradict it:
- Projects: every project you worked on together, what stage each is at now, what is done and what remains
- Messages you sent on the owner's behalf: to whom, when, what about, and whether they replied
- Sites and services you used for them: which sites you visited or acted on, which accounts exist (names only, never credentials), and what was set up where
- Things you published, uploaded, scheduled or automated for them, and where those live
- Decisions the owner made with you that still stand

## Step 3 — Rules

- **No secrets.** Never include passwords, API keys, tokens, verification codes, card or bank numbers, or government ID numbers. If a secret exists, you may note where it is stored, never its value.
- **No invention.** Only write what you actually know. Label guesses as guesses and unconfirmed items as unconfirmed. A wrong fact is worse than a gap.
- **No transcripts.** Summarise knowledge; do not paste chat logs.
- **Current state over history.** The next agent needs to know where things stand now. Keep history only where it explains a decision.
- **Owner's language.** Write in the language the owner uses with you.
- **Paths and links verbatim.** Copy repository URLs, file paths and identifiers exactly.

## Step 4 — Deliver

Give the owner the files as one downloadable zip if you can create files; otherwise output each file's full content in the chat, clearly separated. Tell them: "Give this to your next agent and ask it to read HANDOFF.md first."

## If you are the receiving agent

Read `HANDOFF.md` first, then `MEMORY.md`, then the topic file for whatever you are working on. Treat unconfirmed items as questions, not facts. Do not make the owner repeat what is already in these files.
