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
- **Handover status and lock.** Who is currently responsible for the owner's work — you, the receiving agent, or both during a partial transfer — and whether this handover is complete or partial, with the date. Until the owner confirms the transfer, the receiving agent must not send any message on the owner's behalf; two agents acting at once is how the same message gets sent twice.
- Who the owner is: name, language, timezone, work/study, devices, accounts they use publicly (GitHub, Telegram, etc.)
- How to work with them: language, tone, length, what annoys them, how they give instructions, what "stop" sounds like
- Display preferences: how they like output formatted, for example code and commands on their own lines, never inline inside their language's sentences
- Their projects: what each one is, current state, what is done, what is pending, key links
- Open tasks and deadlines, with dates
- Boundaries: things they told you never to do, things that need their approval first
- Anything time-sensitive the next agent must not miss
- **Day-one checklist for the receiving agent.** Before acting on anything in this backup, the receiving agent must read-only check the real current state of each site and service named here, compare it against this backup, report every difference to the owner, and only then start working. A backup is a snapshot of one moment, not current truth.

### `MEMORY.md`
The durable facts, preferences, decisions and commitments, organised under headings. Date facts when you know the date. Mark unconfirmed items as unconfirmed.

### `topics/<project>.md` (one per major project)
Detail that does not fit in HANDOFF: history, decisions, file paths, links, open questions, next steps.

### `people.md` and `groups.md`
Important people and groups in the owner's life: who they are, their relationship to the owner (only as the owner stated it), and current status of anything open with them. Third-party privacy: write only as much about other people as the work needs — never their phone numbers, addresses, or private details.

### `activity.md`
What you actually did for the owner, so the next agent does not repeat or contradict it:
- Projects: every project you worked on together, what stage each is at now, what is done and what remains
- Sites and services you used for them: which sites you visited or acted on, which accounts exist (names only, never credentials), and what was set up where
- Things you published, uploaded, scheduled or automated for them, and where those live
- Decisions the owner made with you that still stand

### `do-not-resend.md`
Every message, offer or outreach already sent on the owner's behalf, as its own list so it never gets buried: recipient, date, subject, and whether they replied. The receiving agent must check this list before contacting anyone.

### `writing-style.md`
How the owner writes, so the receiving agent does not write in its own voice instead: two or three samples of messages the owner approved or wrote themselves, their sign-off, their tone, and things that never appear in their messages.

### `approval-rules.md`
Every standing rule about what needs the owner's approval, in the owner's own words: the original sentence, the date they said it, and any condition attached. Do not summarise a rule into your own wording. Rules the owner later cancelled stay in the file, marked cancelled with the date, so the receiving agent knows they no longer apply.

### `automations.md`
Every scheduled or automated task, with its full instruction text, its schedule, and its prohibitions, written out completely enough that the receiving agent can recreate it exactly.

### `state.json`
Open work in structured form, so the receiving agent can build reminders and watches directly from it. One entry per open item:

```json
{
  "generated_at": "2026-01-01T00:00:00+03:30",
  "handover": { "status": "complete", "responsible_agent": "receiving" },
  "open_items": [
    {
      "id": "stable-slug-that-never-changes",
      "title": "Short name of the open item",
      "source": "owner_said | observed | inferred",
      "status": "waiting | in_progress | blocked | unconfirmed",
      "deadline": "2026-01-10T10:01:00+03:30",
      "link": "https://example.com/the-thing",
      "next_step": "The concrete next action",
      "owner": "owner | agent | third_party"
    }
  ]
}
```

Omit `deadline` or `link` when there is none; never invent one. The `id` is stable across backups so an incremental backup can match items; `source` matches the confidence-level rule.

### `leaked-keys.md`
Names of any keys, tokens or credentials that were exposed anywhere and still need rotating — names and where they leaked only, never values. If none, say so.

### `open-questions.md`
End the backup with what you do not know: questions the owner never answered, items you could not confirm, and places where your information may be stale. The receiving agent treats these as questions, not facts.

## Step 3 — Rules

- **No secrets.** Never include passwords, API keys, tokens, verification codes, card or bank numbers, or government ID numbers. If a secret exists, you may note where it is stored, never its value.
- **No invention.** Only write what you actually know. Label guesses as guesses and unconfirmed items as unconfirmed. A wrong fact is worse than a gap.
- **Confidence level on important facts.** Mark where each important fact came from: the owner said it, you observed it yourself, or it is your inference. The receiving agent must not treat an inference as a confirmed fact.
- **Forgotten stays forgotten.** Anything the owner told you to forget must not reappear in the backup, in any file, even indirectly. A backup must never resurrect what the owner asked to erase.
- **No transcripts.** Summarise knowledge; do not paste chat logs.
- **Current state over history.** The next agent needs to know where things stand now. Keep history only where it explains a decision.
- **Owner's language.** Write in the language the owner uses with you.
- **Paths and links verbatim.** Copy repository URLs, file paths and identifiers exactly.
- **Conflict rule.** If two files in the backup disagree, the one with the newest date wins. If it is still unclear, the receiving agent asks the owner instead of guessing.

## Step 4 — Deliver

Name the package with the date: `agent-backup-YYYY-MM-DD.zip`. Give the owner the files as one downloadable zip if you can create files; otherwise output each file's full content in the chat, clearly separated. Tell them: "Give this to your next agent and ask it to read HANDOFF.md first."

**Incremental backups.** If the owner gives you a previous backup, also produce `changes-since-YYYY-MM-DD.md`: only what changed since that backup — new projects, changed states, new messages sent, new or cancelled rules, resolved items. The full backup still contains everything; the changes file is an addition, not a replacement.

## Final checklist (tick before delivering)

- [ ] HANDOFF.md with handover status, lock and day-one checklist
- [ ] MEMORY.md, topics/, people.md, groups.md
- [ ] activity.md and do-not-resend.md
- [ ] writing-style.md and approval-rules.md
- [ ] automations.md and leaked-keys.md
- [ ] state.json and open-questions.md
- [ ] No secrets, nothing the owner asked to forget, package named with the date

## If you are the receiving agent

Read `HANDOFF.md` first, then `MEMORY.md`, then the topic file for whatever you are working on. Before sending any message on the owner's behalf, you must also have read `approval-rules.md`, `writing-style.md` and `do-not-resend.md`. Follow the day-one checklist in HANDOFF before acting: verify live state read-only, compare against the backup, report differences. Send nothing on the owner's behalf until they confirm the transfer, and check `do-not-resend.md` before contacting anyone. Treat unconfirmed items and `open-questions.md` as questions, not facts. Do not make the owner repeat what is already in these files.

**Handover test.** Before you start working, show the owner a short summary of what you understood: who they are, their active projects and where each stands, open deadlines, and the rules you will follow. Wait for their confirmation or corrections. A misunderstanding caught here costs a sentence; caught later, it costs a wrong message sent.

**Reconnect checklist.** After the owner confirms, walk through the sites and accounts listed in HANDOFF and activity.md one by one and reconnect each with the owner: for every account, ask the owner to sign in or provide the credential through your secure credential flow — never in plain chat — and tick it off only when the connection actually works. Do not skip an account silently; if one cannot be reconnected, say so and note it for later.
