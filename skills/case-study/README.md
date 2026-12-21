# case-study

Turns a request, task, initiative or problem into a plain-language explainer page for a reader
who is new to the topic, then settles its open questions one at a time.

- Reads every linked source, keeps the part for the user's team, and says why it leaves the
  rest out.
- Checks each claim about a repo against the code, and flags each place where the source is
  wrong.
- Explains each term with an analogy first, then a plain sentence, then where it appears in the
  user's repos.
- Shows each step with its owner, the key decisions with their alternatives, and the gotchas.
- Asks the open questions one at a time, each with a recommendation, and updates the page after
  each answer.

See the repository root's [CONTRIBUTING.md](../../CONTRIBUTING.md#the-core-split) for
how `guide/` and `adapters/` relate to each other; this file only covers what `case-study`
itself does.

## How to install

From the repository root:

```bash
./install.sh case-study claude-code
```

## How to use it

Invoke it with a pasted request, a link, or a ticket key. It:

1. Reads and checks every source, and checks the claims against the code.
2. Publishes the explainer page and gives you its link.
3. Asks the open questions one at a time, updates the page after each answer, and drafts a
   message for the questions only another person can answer.
4. Offers one next step: an epic or ticket, or the drafted message.

## How to extend

**Add a provider adapter.** Follow the general steps in the repository root's
[CONTRIBUTING.md](../../CONTRIBUTING.md#steps-to-add-or-adopt-a-skill); map
`guide/PROCEDURE.md`'s capabilities onto whatever that provider actually has.
