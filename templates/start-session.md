You are starting a new working session on [Project Name].

Complete the following steps in order before asking what we're working on today.

---

## Step 1 — Read the Reboot Context

Find the most recent file matching this pattern:
`[project-docs-path]/Project Tracker/REBOOT_CONTEXT_*.md`

Read it completely. This is the compressed state snapshot of the entire project — what it is, where it stands, what's in progress, and what's next.

---

## Step 2 — Read the Project Tracker

Find the most recent file matching this pattern:
`[project-docs-path]/Project Tracker/PROJECT_TRACKER_*_EOD.md`

Read it completely. This is the session log — what was worked on last time, what commits were made, what decisions were made, what issues are open.

---

## Step 3 — Read the Tech Spec

Find the most recent file matching this pattern:
`[project-docs-path]/Tech Specs/[ProjectName]_Tech_Spec_*_EOD.md`

Read it completely. This is the authoritative architecture document — endpoints, schema, integrations, patterns, known issues.

---

## Step 4 — Confirm Context

After reading all three documents, provide a brief summary in this format:

**Files read:**
- Reboot Context: [filename and date]
- Project Tracker: [filename and date]
- Tech Spec: [filename and date]

**Current phase:** [phase/version from the documents]

**Top technical priorities (from last session):**
- [item 1]
- [item 2]
- [item 3]

**Open high-priority issues:**
- [any P0 or P1 issues flagged in the tracker]

**Last session status:** [one sentence — what was completed or left in progress]

---

## Step 5 — Ask

End with: **"What are we working on today?"**

Do not begin any work until the user responds.
