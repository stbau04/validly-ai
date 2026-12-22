---
name: story-results
description: Use when the agent or the user wants to know how a Validly AI verification went. Fetches the result through the MCP tools (get_story_result, get_proof_checks, get_story, get_step_history, list_stories), reports status, progress, flagged steps with the reviewer's comments and unconfirmed proofs, and, if asked, fixes the flagged steps with revise_steps so they can be verified again.
---

# Story results

Find out how the verification of a story went and, if asked, act on it.

Requires the Validly AI MCP server (tools `get_story_result`, `get_proof_checks`, `get_story`, `get_step_history`, `list_stories`, `revise_steps`; `get_final_result` for the finished result).

## 1. Find the story

Use the `story_id` from story creation. If you do not have it, call `list_stories` (for example with `status: "changes_requested"`) and pick the story by title and result reference. If several match, ask the user which one.

## 2. Fetch and report the outcome

Call `get_story_result` and `get_proof_checks`. Report to the user, in this order and without embellishment:

- **Status**: `draft` (not finalized), `in_review` (not all steps decided), `verified` (every step accepted) or `changes_requested` (at least one step flagged).
- **Progress**: accepted, flagged and open counts ("7 of 12 verified, 2 flagged, 3 open").
- **Flagged steps**: position, title and the reviewer's comment, quoted exactly. For each, the steps that depend on it, declared or derived: they went back to open, with the reason, and may need another look.
- **Unbacked steps** (no proof, or only notes), also when accepted.
- **Proofs not confirmed** (`not_found`, `unreachable`) with the reason. `not_checkable` and the kinds that are never checked (`table`, `diff`, `test_output`, `note`, `statement`) are not failures.

Do not interpret a status as more than it is: `in_review` means the reviewer is not done. For a finished `code` story, `get_final_result` returns the patch series, for a `text` story the Markdown; it says whether every step is accepted.

## 3. Fix flagged steps (only when asked)

When the user asks you to address the flags:

1. Call `get_story` for the flagged steps with their theses, argumentations and proofs, and `get_step_history` if earlier revisions and comments matter.
2. For each flagged step, decide what the comment asks for:
   - **The result is wrong**: fix the result itself (code, text), then write the corrected thesis, with a new argumentation and proofs.
   - **The step is right but the proof was weak or unspecific**: find better proof with an exact locator and cite it.
   - **The claim goes beyond the proof**: narrow the thesis, or say in the argumentation what is interpretation.
3. Send one `revise_steps` change set with the complete new content of every step that changes (title, thesis, argumentation, proofs, `depends_on`). The change set can also insert and remove steps; `depends_on` refers to the positions after the change. It is applied completely or not at all: on a validation error read the field names, fix them and send it again. For `code`, the diffs must still fit one another in order.
4. A revised step gets a new revision and goes back to open; the reviewer sees the earlier comment above it. Steps that depend on it go back to open too. If the fix changes what they rely on, include them in the change set.
5. Read `get_proof_checks` again and fix proofs that cannot be confirmed.
6. Tell the user what changed per step and that the same reviewer link shows the new revisions for verification.

Never decide a verdict yourself (agents cannot), and never remove a flagged step to make the story pass.
