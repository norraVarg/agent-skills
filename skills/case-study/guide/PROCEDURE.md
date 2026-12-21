# case-study procedure

Turns a request, task, initiative or problem into a plain-language explainer page. The reader
is the user. The user is new to the domain and must act on the page. Every section answers
what, why or how for the user, and ties it to the user's own repos.

## Step 0 — Detect capabilities

- **Publish a page.** A way to publish an HTML page that the user opens by a link. Without it,
  write the page to a local HTML file and give the user its path.
- **Edit the page in place.** A way to change part of a published page. Without it, rewrite the
  file and publish it again.
- **Ask and wait.** A way to ask the user and wait for the answer, used in Steps 1 and 3.
  Without it, put each question in the page with its recommendation, and stop after Step 2.
- **Interview.** A tool that asks one question at a time, each with a recommendation. Without
  it, ask the questions yourself, one at a time, with ask and wait.
- **Source access.** A way to read the linked spreadsheets and documents. Without it, ask the
  user to paste or export each source.
- **Code host access.** A way to clone a repo that is not checked out locally. Without it, check
  only local checkouts, and mark the other claims "Not checked".
- **Ticket creation.** A way to create a ticket or epic in the issue tracker. Without it, offer
  only the drafted message in Step 3.
- **Clipboard.** A way to copy text for the user. Without it, show the text in a code block.

## Step 1 — Read and verify

- Read every source and every tab, even when the user names one. Keep the id of each tab and
  the row number of each item you use.
- Find the user's team from the user's instructions. Filter the items to that team. Ask the
  user to confirm this scope as the first question in Step 3.
- Sort the sources into two groups: used and not used. Give a reason for each source.
- Check each claim about a repo against its default branch: the local checkout first, else a
  shallow clone in a temporary folder. Names can mislead. For example, a variable named
  LEGACY_API_URL can point at the new gateway. Follow each value to the file that sets it.
  Record each place where the source and the code disagree.
- Never read the value of a secret. Stop at the key name.

## Step 2 — Write the page

Sections, in order:

1. Hero: the conclusion as the title, two or three key figures, what the user must do, and one
   before-and-after diagram. Each label in the diagram says what each arrow allows.
2. The request: each step with its owner. Highlight the user's own steps.
3. Who is who: each role word that also has an everyday meaning (for example, service or
   client). Say which everyday meaning it does not have here.
4. How it works: three to five steps. Mark where the change lands and where failures show up.
5. Terms: an everyday analogy first, then one plain sentence, then where the term appears in
   the user's repos (a value, a file or a key name).
6. Key decisions: each decision in the request, why it was made, and the alternative.
7. Gotchas: what can cause problems for the user, such as misleading names, delays, or gaps in
   the source.
8. Items: one row for each item, with links to its source row and its code. Flag each
   disagreement.
9. Plan: the steps with their owners. Then the open questions, each with a recommendation.
10. Sources: used sources as linked cards, sources not used with their reason, and the date you
    read them.

Explain one level deep. Never write "simply" or "just". Link a spreadsheet tab and row
directly when the tool allows it. Pin each code link to a commit.

## Step 3 — Settle the questions

- Use the interview capability for the open questions, one question at a time. When the code
  can answer a question, answer it from the code and do not ask.
- After each answer, edit the page: mark the question Decided or Answered, and fix the rows it
  changes.
- Some questions only another person can answer. Put them into one short message that you
  draft for the user, and into a reminder for each item.
- End with one next step to offer: an epic or a ticket, or the drafted message.
