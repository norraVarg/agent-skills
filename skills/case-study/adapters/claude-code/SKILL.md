---
name: case-study
description: "Turns a request, task, initiative or problem the user is new to into a plain-language explainer page (a Claude artifact), grounded in the user's own repos and sources, then settles its open questions one at a time. Use when asked to \"help me understand this\", \"case study\", \"explain this request / task / initiative / problem\", or \"break down this message\", or when a pasted request links documents and the user says they are new to the topic."
argument-hint: "[pasted request, link, or ticket key]"
allowed-tools: Read, Write, Bash, AskUserQuestion, Skill, ToolSearch
---

# case-study

The guide lives at `${CLAUDE_SKILL_DIR}/guide/`. Read
`${CLAUDE_SKILL_DIR}/guide/PROCEDURE.md` and follow it exactly, step by step.

On this platform, step 0's capabilities map to these tools. Load any deferred one with
`ToolSearch` first.

- **Publish a page** — the artifacts tools: write the page to a file in the scratchpad, then
  `publish_files`. Read the artifacts `guide` first, once per session, as its server asks.
- **Edit the page in place** — `edit_version` on the artifact.
- **Ask and wait** — the `AskUserQuestion` tool.
- **Interview** — a `grill-me` skill through the Skill tool, when one is listed.
- **Source access** — the connected spreadsheet and document readers.
- **Code host access** — `gh repo clone <owner>/<repo> -- --depth 1` into the scratchpad.
- **Ticket creation** — a ticket-creation skill through the Skill tool, when one is listed.
- **Clipboard** — `pbcopy` on macOS, with `LANG=en_US.UTF-8`.

**Input:** `$ARGUMENTS` is the request: pasted text, a link, or a ticket key.
