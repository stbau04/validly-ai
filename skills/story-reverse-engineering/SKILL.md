---
name: story-reverse-engineering
description: Use when a result already exists (a pull request, report, analysis or refined ticket made by an AI or a person without the story-reasoning skill) and should be verified with Validly AI. Analyses the finished result, works out the ordered steps, writes thesis and argumentation per step, finds specific proof for each in the available material, and marks steps that cannot be backed. Produces the same story and step list as story-reasoning.
---

# Story reverse-engineering

A finished result needs to be verified. Nobody recorded the steps while it was made. Reconstruct them, faithfully, with proof, so a person can verify the result one step at a time in Validly AI.

Read the **story-reasoning** skill first: the story types (`text`, `code`), the format of thesis and argumentation, the proof kinds and which of them are checked are the same here.

## Procedure

1. **Read the whole result first** and choose the story type.
   - `code`: use the diff (`git diff base...head`), not your memory of the code. Note the `repository` and the `base_ref` (commit hash) the diff starts from. Binary files cannot be part of a story.
   - `text`: identify every factual claim, number, conclusion and recommendation. A sentence can hold several claims.
   - Ticket: every acceptance criterion, subtask, estimate and stated constraint, as `text`.

2. **Cut the result into steps; never drop a part.** Related changes or claims that are verified together go into one step, small enough to check in one go. Order them so each builds on earlier ones.
   - `code`: split the diff into one diff per step; the diffs applied one after the other must give exactly the original change. Every hunk belongs to exactly one step.
   - `text`: split the document into passages; joined in order by a blank line they must give the original text.
   Record `depends_on` where a step relies on an earlier one (for `code` the server derives dependencies between steps touching the same files).

3. **Write the thesis and the argumentation.** The thesis is the piece of the result, unchanged. The argumentation says why it is right, citing the proofs as `[1]`, `[2]`, … in the order of the `proofs` list.

4. **Find the proof for each step in the available material**: the sources the result cites, the repository, the data, the test suite, tickets and meeting notes. Record the exact `source` and `locator`. Prefer the checked kinds (`excerpt` and `code` with a public `url`, a permalink to a commit for code; `link`). Run the tests if you can and use their output as `test_output`. No uploads: embed the relevant text.

5. **Mark what you cannot back.** If no proof can be found, keep the step and use the proof kind `statement` for the claim; add a `note` that says what you looked for and where. Never leave the step out, never soften the claim, never invent a quote. An unbacked step is a finding in itself: it is where errors and hallucinations tend to hide.

6. **Note discrepancies as `note` proofs.** If the proof only partly supports the step (different number, narrower scope, correlation presented as cause, a test that runs against a stub), say so precisely. Do not fix the result yourself; the reviewer decides.

7. **Describe the result as it is**, not as it should have been.

## Output

The same story and step list as the **story-reasoning** skill, plus a short note listing:

- the material you searched,
- the steps without proof,
- the discrepancies you found.

Hand it to the **story-creation** skill to publish it.

## Self-check

- Is every change or claim covered by exactly one step, and do the theses together give the whole result?
- Is any step a summary that hides several unrelated claims? Split it.
- Does the argumentation cite only proofs that exist?
- Is every locator exact and every checked proof's `url` public?
- Did you keep the steps you could not back, as `statement`?
