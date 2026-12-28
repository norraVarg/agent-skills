# Runbook — commit

Compose a commit message following the repo's written commit rules, or this runbook's
format when there are none, confirm it, and create a signed commit. Before composing,
check the staged changes for redundant or unnecessary comments and let the developer
decide whether to remove them. If the commit fails on a
pre-commit hook (prettier/lint), auto-fix and retry once.

**Constraints:** Subject line is always a single line, in the format from step 4. A body
is rare — add one only when step 4's why-body rule calls for it, and keep it to wrapped
prose (no bullet points). No emojis anywhere.

---

## Step 1 — Find the commit rules and the branch requirement

Before anything else, work out two things: which written rules set the commit message
format, and whether this repo commits directly on the default branch or requires a
feature branch first.

```bash
git log --oneline -15
git rev-parse --abbrev-ref HEAD
```

**Message rules:** Never take the message format from `git log`. Look for written rules
in both places:
- instructions loaded in this session that set a commit message format (organization,
  repository or user instructions);
- the repo's own files: a commitlint config, `.gitmessage`, a `commit-msg` hook,
  contributing docs, and agent instruction files such as `CLAUDE.md` or `AGENTS.md`.

- Rules found → apply them in step 4. Where two rules conflict, the session's
  instruction precedence decides. Where they say nothing, step 4's rules apply.
- No rules found → use step 4's format.

**Ticket:** take it from the current branch name (the leading `LETTERS-DIGITS` pattern,
e.g. `ABC-123-some-description` → `ABC-123`). No ticket in the branch name → no ticket in
the subject, unless a rule requires one; then ask for it.

**Branch requirement:** Check whether recent commits on the default branch look like
direct commits (varied, self-contained subjects, no merge commits) or merges from
feature branches (merge-commit subjects, PR-squash patterns).
- Evidence of direct commits on the default branch → committing directly on the current
  branch, even if it is the default branch, matches this repo's convention; do not
  create a feature branch in step 6.
- Evidence of a feature-branch/PR workflow → if currently on the default branch, create
  a feature branch before committing (step 6).
- Unclear → ask directly, once, rather than assuming either way.

Keep both answers for the rest of this run; do not re-derive them per commit group.

---

## Step 2 — Inspect the staged changes

Before inspecting, run the repo's Prettier fix command once, found as
`commit-fix-on-failure.md` step 2 describes for a prettier failure. Skip it when the
repo has no such script. Re-stage any path in this group that it reformatted. If it
reformatted files outside this group, list them to the developer instead of staging
them.

Run together:

```bash
git diff --staged --stat
git diff --staged
git status --short
```

- If the working tree is clean and nothing is staged, stop and tell the developer there
  is nothing to commit.
- **If nothing is staged but there are unstaged changes**, stage this group's paths
  (`git add <paths>`, or `git add -A` when the group is everything uncommitted), then
  re-run `git diff --staged` so the later steps see the changes. Do not ask — an
  unstaged working tree is the ordinary starting state.
- **If there are BOTH staged and unstaged changes**, present both as labeled lists
  before asking — split the paths from `git status --short` by their status-code column
  (column 1 marks staged, column 2 marks unstaged/untracked) and list each group one
  path per line, e.g.:

  ```
  Staged:
    src/pages/Profile/AvatarUpload.tsx
    src/store/actions/profileActions.ts

  Unstaged:
    src/languages/de_DE.json
    src/languages/default_EN.json
  ```

  Then ask whether to include the unstaged ones. If yes, stage them and re-run
  `git diff --staged` before composing. If no, proceed with the staged changes only.
- **Record the set of staged file paths** — they are re-staged after an auto-fix in
  step 6.

---

## Step 3 — Check for redundant or unnecessary comments

Scan the staged diff from step 2 for comments that add no value. Only consider comments
on lines this commit **adds or modifies** — never flag pre-existing comments the diff
leaves untouched. Flag a comment when it is:

- **Redundant** — restates what the code already says (e.g. `// increment i` above
  `i++`, `// return the result` above a `return`).
- **Noise** — narrates self-evident code or labels a trivial block.
- **Leftover** — commented-out code, debugging leftovers, or placeholder/TODO stubs that
  do not belong in the commit.
- **Stale** — describes behaviour the code no longer has.

If none are found, proceed to step 4.

If any are found, list each one with its file path, line number, the comment text, and a
brief reason it is redundant. Then ask the developer whether to remove or keep them:

- **Remove (all or some)** — edit the files to delete the chosen comments, re-stage the
  affected paths (`git add <paths>`), then proceed to step 4.
- **Keep** — proceed to step 4 without changes.

---

## Step 4 — Compose the message

Build a single-line title in this format, unless a rule from step 1 sets another. When
step 1 found a ticket:

```
type(TICKET): short description
```

Otherwise, drop the scope entirely:

```
type: short description
```

ASD-STE100 is the wording baseline for the description, and for the body when there
is one: every rule below — the Conventional Commit type, the ticket prefix, the
length ceiling — adds structure on top of ASD-STE100-compliant wording, not a
substitute for it. Any future rule added here follows the same order.

Rules:
- **Conventional Commit type** from the actual changes: `feat` (new behaviour), `fix`
  (bug fix), `chore` (maintenance, deps, config), `refactor`, `docs`, `test`, `style`,
  `build`, `ci`, `perf`.
  - `fix` means correcting a bug in already-merged/released behaviour. It does not mean
    "makes the branch build/typecheck again." If this commit completes or continues
    work split across commits on the same unmerged branch — e.g. wiring in a prop that
    an earlier commit on this branch made required — use that earlier commit's type
    instead, even though the intermediate state between the two commits was transiently
    broken and never shipped.
- **Description convention:**
  - **Lowercase start** — no leading capital (`rename lottie icons`, not `Rename lottie
    icons`). Acronyms and identifiers keep their natural case (e.g. `fi_FI`, `TOC`,
    `DE`).
  - **Imperative present tense** — `add`, `fix`, `rename`; not past tense or
    gerund. Reads as "if applied, this commit will <description>".
  - **No trailing period.**
- Cover all the important points of the staged changes while staying short and simple —
  one clear line.
- **Name the behaviour, not the code.** Say what the software now checks, refuses, allows,
  shows or fixes, in words a teammate understands without opening the diff. Name a file,
  function, variable or error code only when it is the thing being changed.
  - Good: `refuse orders from another store` — Poor: `add storeId check to orderHandler`
  - Good: `test that expired coupons are refused` — Poor: `add more unit tests`
- Describe the change itself, not where it came from or how it was produced — the
  origin of a change (a source it was ported from, a prior investigation) belongs in
  a body if anywhere, never the subject.
- Avoid a generic verb that could describe almost any change (`broaden`, `improve`,
  `enhance`, `update`) when a more specific one names what actually happened
  (`close gaps in`, `add`, `fix`, `tighten`).
- Ground the verb in the exact operation the diff performs, not an approximate or
  euphemistic description of the outcome. A vague-but-plausible verb misrepresents what
  the code does. Check the diff's own vocabulary first: an explicit `.remove()` call is
  `remove`, not `hide`.
- **Length** — target 6–10 words for the description, 12 as a hard ceiling. Name the
  core change, not an inventory of every changed aspect. Let the diff carry the rest
  only when the rest is tests, fixtures, docs, types or formatting that the core
  change required. If several unrelated changes push the subject past the ceiling,
  the group holds more than one topic. Run the coverage check below.
- **Never** add a `[FE]` / `[BE]` prefix, or any other bracketed tag — the subject
  format above is the whole format, and the repository itself already says which
  codebase a commit is in.

### When to add a body

**Default to no body.** Almost every commit is subject-only. The subject says what
changed and the diff shows how; prose restating either earns nothing.

The test: without a body, would a future reader reasonably think this commit was a
mistake, or undo it? Only then write one. A non-obvious tradeoff, a workaround for a
specific bug, or a constraint that makes an otherwise arbitrary-looking decision
necessary can clear that bar. "It adds useful context" does not — nor do renames,
dependency bumps, formatting, config changes, or a feature or fix the subject already
covers.

When a body genuinely is warranted:
- Blank line after the subject, then one sentence — two at most — wrapped at roughly 72
  characters per line.
- **Length** — target 15–25 words, 35 as a hard ceiling. State the single reason that
  matters most; do not list every one.
- Explain why, not what or how — the diff already shows those.
- Write it to ASD-STE100 conventions: active voice with a stated actor, one idea per
  sentence, no idioms or phrasal verbs, no jargon left unglossed.
- No bullet points, no restating the subject, no emojis.

### Check that the subject covers the whole group

Before step 5, map each staged path to the change the subject names. A path maps when
it is that change, or a test, fixture, doc, type or formatting change that the change
required. A path that maps to nothing means the group holds another topic. A body that
has to list other changes ("also ...") is the same signal.

- If the agent formed the group (step 1a found one topic), stop. Return to
  `PROCEDURE.md` step 1a with the unmapped paths as a second topic.
- If the developer set the grouping, do not regroup. In step 5, name the unmapped
  paths and let the developer choose: widen the subject, or split.

---

## Step 5 — Confirm the message (always)

Show the message (subject, and body if one was added) and ask the developer to confirm
before committing. If they request changes, revise it (re-applying step 4's rules) and
show it again until they confirm. Only commit once confirmed.

---

## Step 6 — Commit, with prettier/lint auto-fix

Commit, signed. If step 1 found this repo requires a feature branch and the current
branch is the default branch, create one first: take the name from the format the
repo's recent branches already use (`git branch -a --sort=-committerdate | head`), and
ask for it when that format needs something you do not have, such as a ticket key. Do
not invent a name — `push.md` step 5 forbids renaming the branch if the push is later
rejected for its format.

Subject only, in step 1's detected format:

```bash
# ticket-prefixed
git commit -S -m "type(TICKET): short description"

# no ticket
git commit -S -m "type: short description"
```

Subject plus body — use a heredoc so the blank line and wrapping are preserved exactly
as confirmed in step 5 (the subject line still follows step 1's convention):

```bash
git commit -S -m "$(cat <<'EOF'
type(TICKET): short description

Why line one, wrapped at ~72 chars.
EOF
)"
```

**If the commit fails** (e.g. a pre-commit prettier/lint check), read
`commit-fix-on-failure.md` (in this same `runbooks/` directory) and follow it — it
covers classifying the failure, resolving a fix command, and retrying once. It expects
the staged paths recorded in step 2.

---

## Output

Report the final commit message (subject, and body if one was added), plus the commit
result (hash/branch) or the reason it stopped.

When invoked as the first half of a commit-and-push flow, hand back to the push
runbook.
