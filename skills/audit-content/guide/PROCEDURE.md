# Audit content procedure

This is the whole procedure for auditing a piece of content for a human reader. It is
written for any agent to follow, on any platform: it names no specific tool, because no
specific tool exists on every platform. Each provider's entry point
(`adapters/<provider>/`) tells you what concretely fulfils the capabilities named in
step 0, on that platform. Everything else below is identical everywhere.

## Step 0 — Detect capabilities

Before anything else, establish what you actually have to work with:

- **A way to ask and wait.** Something that can put a question to the user and get their
  answer back before continuing — needed to disambiguate the target (step 1) and to
  confirm before applying any fix (step 5).
- **A structured reporting mechanism.** A way to present findings as discrete, itemised
  results rather than only prose. Optional — falls back to a clearly labelled plain list.
- **A diff or preview mechanism.** A way to show a proposed edit against the original
  before it is applied. Optional — falls back to showing the before and after text
  inline.

If one of the optional capabilities is unclear or unavailable, use its stated fallback
and say so in the report; do not silently skip the step it enables.

Ask and wait is not optional. Without it, steps 1 and 5 cannot be honoured: never guess
a target and never apply a fix. Report the findings, say what you would have asked, and
stop there.

Every question this procedure asks stays open until it is answered. A reply that asks
something back gets an answer first, then the question is asked again. A vague reply gets
a follow-up, not an interpretation. Several questions asked together are numbered and
grouped, and each one must be resolved before the procedure moves on.

## Step 1 — Identify the target

- If the user's own words already name, paste, or link the content, that is the target.
- A target may be one document or a set of related documents read as one body of work —
  a directory, a skill, a guide. When the user names the set, the set is the target; do
  not silently narrow it to the one file that looks most relevant.
- When the target is a single document, check whether it belongs to a set before
  auditing it alone: the other files its parent document loads alongside it, a summary
  or index that covers it, a template it was copied from, the siblings a single reader
  reads as a unit. If any exist, name them and ask whether to widen the target. Widen
  only on a yes, and propose the smallest set that genuinely shares the purpose.
- Otherwise, look at what the session has just produced or referenced — a draft message,
  a file just written, a ticket being discussed, an artifact just published. If exactly
  one such candidate exists, use it.
- If more than one plausible candidate exists — several unrelated candidates, not the
  several files of one named set — or none is obvious, ask the user which content to
  audit. Never guess silently.

## Step 2 — Resolve the source

Fetch the target's raw text using `SOURCES.md`. If the fetch needs a capability that is
not available (no ticket-system access, a broken link, a file that does not exist), say
so and stop. Do not fabricate content to audit.

## Step 3 — Run the checklist

Run the checklist in two separate passes over each document, rather than one
unified read — a single read tends to under-apply the wording-focused categories,
since attention gravitates toward the more consequential structural ones.

- **Structural pass**: check only for categories 1 (unused, irrelevant,
  unnecessary), 3 (conflicting), and 4 (misleading, wrong).
- **Wording pass**: check only for categories 2 (redundant, repeated) and 5
  (unclear, poorly worded) — sentence by sentence. Test each individual sentence
  against "could this be deleted or shortened without losing information the
  reader needs," not the comment or paragraph as a whole. A comment can pass as a
  whole (it contains a real, non-obvious reason) while still having one
  sentence — often a lead-in restating what's already inferable from context —
  that fails this test on its own.

Judge both passes against the content itself and its own stated purpose —
internal consistency only, not against outside facts (see `CHECKLIST.md`,
"Misleading, wrong").

When the target is a set, run the two passes above within each document on its
own, then run a separate, unsplit pass across the set as a whole — comparing
claims and sections between documents is not a sentence-level exercise, so the
wording pass's technique does not transfer to it. For the set-level pass the set
is "itself" — a claim in one document and a duplicate or contradicting claim in
another are both in scope. Anything outside the set still is not.

When one document is long enough for its sections to repeat each other (a
procedure, guide, or skill), run the same unsplit pass across its sections: list
each rule, threshold, and limit once with every place that states it (a table
cell, a heading, an intro, a note), then check each rule stated in more than one
place for needless repetition and for copies that disagree. A sentence-by-sentence
read cannot find these, because the copies sit far apart.

When the target is a proposed edit or diff, audit the text as it will read after
the edit, not only the added lines.

When the target is an instruction, a rule, or a procedure, also walk one realistic case
through it from start to end. Flag each step that needs a value that neither an earlier
step nor the content provides.

If there is nothing to audit — the content is empty, or genuinely has no issues — say so
and stop. Do not manufacture findings to have something to report.

## Step 4 — Report

Present every finding, most severe first. Use a structured, itemised mechanism if one
exists; otherwise a clearly labelled list. Each finding states: the category from
`CHECKLIST.md`, the exact location or a short quoted excerpt, and — when there is an
obvious one — a proposed fix.

Word every part of the finding to ASD-STE100 standard first — the same standard
`CHECKLIST.md`'s own "unclear, poorly worded" category asks of the audited content
itself: front-load the point, keep one idea per sentence, prefer active voice, and
gloss any technical or domain term the first time it appears, e.g. "prop drilling
(passing a value through several components that don't use it themselves)". The
category label, the quoted excerpt, and the proposed fix are structure added on top
of that wording, not a substitute for it.

An empty list is a valid outcome; report it plainly.

## Step 5 — React

Ask once how to proceed, with these options in order: fix all at once, fix everything
found one at a time, fix specific ones, or discuss first. Never apply a fix without
being told to.

Before you show any fix, walk the same case from step 3 through the content as it will
read after all chosen fixes, and re-read each sentence that uses a term a fix changes.
Revise each fix that creates a new defect, so the user approves only final fixes.

When more than one finding is being fixed, work through them one at a time: show that
finding's diff or before/after (per step 0's diff capability), wait for explicit
confirmation, apply it, then move to the next — rather than presenting every diff at
once for a single round of approval. Each confirmation approves one exact edit; the
choice of which findings to fix was already made in one question above.

Fix all at once: show every finding's diff or before/after together, wait for one
explicit confirmation, then apply them all.

If a new issue turns up while fixing one (not part of the reported findings, and a
different defect from the one being fixed), surface it separately and ask before adding
it to the queue, rather than folding it in silently.

Skip a finding instead of forcing a fix if applying it would change the content's
intended meaning, reach outside the content under audit, or turns out on closer
inspection to be a false positive — note the skip plainly rather than arguing for the
original finding.

After fixing a finding that could exist elsewhere in the set, search the whole set for
other instances of the same defect before moving to the next finding, and fold what you
find into that same fix. Other instances of the same defect belong to the finding, so
they need no separate question. Fixing only the instance leaves the copies disagreeing,
where before they were at least consistently wrong.

After acting, state the outcome of each finding that was addressed: fixed, skipped, or
no change needed.

When any fixes were applied, also report an approximate token-cost reduction for the
content, e.g. `💰 ~150 tokens saved per use (~12% shorter)`. Estimate from before/after
content length (not an exact tokenizer count) and label it clearly as approximate.
