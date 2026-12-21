---
name: story-creation
description: Use when a story with its step list from story-reasoning or story-reverse-engineering is ready to go to review. Publishes it in Validly AI through the MCP tools (create_story, add_steps, get_proof_checks, finalize_story), fixes proofs that could not be confirmed, and hands the reviewer link back to the user.
---

# Story creation

Publish a ready story in Validly AI and return the reviewer link.

Requires the Validly AI MCP server (tools `create_story`, `add_steps`, `get_proof_checks`, `finalize_story`). It logs in through the browser: the first call opens a page where the account allows the agent. If the tools are not available, tell the user that the Validly AI plugin or MCP server needs to be connected and stop.

## Steps

1. **Create the story.** Call `create_story` with:
   - `type`: `text` or `code`.
   - `title`: what the result is, in a few words ("Rate limiting for the public API").
   - `summary`: one or two sentences on what the result is and what the story covers.
   - `result_ref`: where the result lives: the PR URL, the document path, the ticket.
   - `repository` and `base_ref` (commit hash): required for `code`.

   Keep the returned `story_id`.

2. **Add the steps.** Call `add_steps` with the whole list, in order: each step has `title`, `thesis`, `argumentation`, `proofs` and `depends_on`. There are no file uploads. For long stories (more than about 30 steps or very large proofs) send batches of 10 to 20; steps are appended in order and `depends_on` keeps referring to overall positions.

   If the call fails with a validation error, read the field names in the message (for example `steps[2].proofs[0].locator` or `steps[1].argumentation`), fix exactly those fields and send the batch again. For `code`, a hunk that does not fit the earlier steps is reported with its step; fix the diff, not the order. Do not drop a step to get past an error. A rejected batch is not added at all, so resend the whole corrected batch; earlier batches that succeeded stay.

3. **Read the proof checks.** The checks run in the background after `add_steps`; they may still be pending. Call `get_proof_checks` and repeat until none is `pending` (stop after a few tries and say so). Then fix what did not come out:
   - `not_found`: the quote or lines are not at the source. Look at the source again and correct `content`, `locator` or `url`; if there is no such passage, use a `statement` and say so in the argumentation.
   - `unreachable`: the `url` could not be loaded. Check it; use a stable permalink; if it is not public, use another source.
   - `not_checkable`: the source cannot be checked (for example a format that is not supported): choose another source or accept that the proof is shown as not checked.
   - A proof that nothing cites (warning): cite it as `[n]` in the argumentation or remove it.
   `table`, `diff`, `test_output`, `note` and `statement` are never checked: that is expected, not a failure.

   Fix with `revise_steps`, one change set with the complete new content of each changed step, then read `get_proof_checks` again. Never change a proof to make a check pass when the passage is not really there.

4. **Finalize.** Call `finalize_story` with the `story_id`. It returns the `reviewer_link` and lists pending and failed checks; it is not blocked by them.

5. **Hand over.** Tell the user, plainly:
   - the reviewer link,
   - how many steps the story has,
   - the unbacked steps (no proof, or only notes), so they know where to look hardest,
   - the proofs that are still not confirmed, with the reason.

   Keep the `story_id`: the **story-results** skill needs it.

## Example

```
create_story(type="text", title="Q3 sales analysis", summary="Checks the claims of the Q3 analysis.", result_ref="docs/q3-analysis.md")
  → { "story_id": "st_3f9a1c0b2e4d", "status": "draft" }
add_steps(story_id="st_3f9a1c0b2e4d", steps=[ … ])
  → { "steps": [ { "id": "sp_…", "position": 1, … }, … ] }
get_proof_checks(story_id="st_3f9a1c0b2e4d")
  → step 2, proof 1: not_found → fix with revise_steps, then check again
finalize_story(story_id="st_3f9a1c0b2e4d")
  → { "story_id": "st_3f9a1c0b2e4d", "status": "in_review", "reviewer_link": "…/review/…" }
```

> The story for the Q3 sales analysis is ready for review: https://… It has 3 steps. Step 3 (Q4 projection) has no proof. One proof in step 2 could not be confirmed: the source was unreachable.

For a `code` story the call is the same, with `type="code"`, `repository` and `base_ref`, and a unified diff as the thesis of every step.
