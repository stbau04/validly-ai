---
name: story-reasoning
description: Use while creating a new result (code change or text such as an analysis, report or refined ticket) that will be verified with Validly AI. Work in small, ordered, story-ready steps. For every step write the thesis (the piece of the result), an argumentation that cites its proofs as [1], [2], and specific proofs, at the moment you decide or claim something. Produces the result plus a step list in the shape the Validly AI MCP tools expect.
---

# Story reasoning

You are producing a result that a person will verify with Validly AI. They will not redo your work and they will not search for evidence: they compare each step with its argumentation and proofs. Work, and keep a record of your work, so that this is possible.

## Choose the story type first

| Type | The result is | Thesis of a step |
|---|---|---|
| `text` | An analysis, report, refined ticket, any document | One or more Markdown blocks (CommonMark, headings allowed, no raw HTML) |
| `code` | A change to a repository | A git unified diff of one or more files, no binary files |

For `code` you also need the `repository` and `base_ref` (a commit hash) the change starts from. Note them before you begin.

## How to work

1. **Plan the result as an ordered sequence of steps.** A step is a small but reasonable piece of the result: meaningful on its own, small enough to verify in one go. Each step builds on earlier ones.
   - `code`: one coherent change (a middleware registered, a function rewritten, a migration added), not one file and not the whole feature. The steps' diffs apply one after the other on `base_ref`, so a later diff sees the files as the earlier steps left them.
   - `text`: one claim or a closely related group of claims, written as the passage that will appear in the final text.

2. **Write the thesis, the argumentation and the proofs together.**
   - The **thesis** is the piece of the result itself, in the format of the type. Together the theses of all steps are the result.
   - The **argumentation** is Markdown (no raw HTML) that explains why the thesis is right. It cites the proofs of the same step as `[1]`, `[2]`, …, numbered in the order of the `proofs` list. Citing a number that does not exist is rejected; a proof nothing cites produces a warning.
   - **Proofs** back the argumentation. Collect them when you decide or claim something, not afterwards: when you read a source and rely on it, record the exact passage and where it is; when you change code, record the lines; when you run tests, keep the output.

3. **Stay faithful to what you did.** The steps describe the real work and the real claims, including dead ends that shaped the result. Verifying every step has to mean the result is verified.

4. **Never invent proof.** If you cannot back a step, keep it with the proof kind `statement`: a claim you make without a source. The reviewer sees it as unbacked, which is a finding they need. Do not fake an `excerpt` or a `code` proof that is not really there.

5. **Do not upload files.** Uploads are not available. Embed the relevant text, rows or output in the proof instead.

## Proof kinds

Proofs must be specific: `source` always (file path, document name, test run), `locator` for `excerpt`, `code`, `table` and `diff` (page, heading, line range, cell range), `url` for `link` and for checked `excerpt` and `code`.

| Kind | Use for | Checked automatically |
|---|---|---|
| `excerpt` | A quoted passage of a web page, document or spec. `content` is the exact text; `locator` the heading or PDF page; `url` the page (HTML, Markdown, plain text or PDF) | yes: the quote is in the source at `url`, under that heading or on that page |
| `code` | Lines of code as they are. `locator` is the line range (e.g. `lines 24-27`); `url` a permalink to a commit (GitHub, GitLab) | yes: the lines are at that range in the file at `url` |
| `link` | An exact place elsewhere. `url` required; `content` an optional caption | yes: `url` is reachable |
| `table` | Numbers or rows. `content` is the rows, first row the header | no |
| `diff` | A change to existing code, as unified diff | no |
| `test_output` | A test run, build or command output | no |
| `note` | What the reviewer should pay attention to: an edge case, an assumption, an interpretation beyond what the proof shows. Shown to people as a hint | no |
| `statement` | A claim without a source | no |

Prefer the checked kinds whenever a public URL exists: a permalink to a commit for code, the page of the source for a quote. Use a `note` next to a proof, never instead of one: a step with only notes counts as unbacked.

## Output

Deliver the result as usual, and alongside it the story details and the step list. Example for a `text` story:

```json
{
  "type": "text",
  "title": "Q3 sales analysis",
  "summary": "Checks why Q3 sales rose.",
  "result_ref": "docs/q3-analysis.md",
  "steps": [
    {
      "title": "Weekend sales doubled in Q3",
      "thesis": "In Q3, average daily revenue on weekends was twice that on weekdays.",
      "argumentation": "The report lists € 41,200 per weekday and € 83,900 per weekend day [1]. The figures are per day, not per quarter [2].",
      "proofs": [
        { "kind": "table", "source": "Q3 Sales Report.pdf", "locator": "p. 4, table \"Sales by day type\"", "content": [["Day type", "Avg. daily revenue"], ["Weekday", "€ 41,200"], ["Weekend", "€ 83,900"]] },
        { "kind": "note", "source": "Q3 Sales Report.pdf", "content": "Per-day revenue, not total revenue for the quarter." }
      ],
      "depends_on": []
    },
    {
      "title": "The promotion explains the increase",
      "thesis": "The increase coincides with the Weekend Deals promotion that started in July.",
      "argumentation": "The promotion ran every Saturday and Sunday from 6 July to 29 September [1]. That the two coincide is shown; that one caused the other is an interpretation.",
      "proofs": [
        { "kind": "excerpt", "source": "Marketing calendar Q3", "locator": "entry \"Weekend Deals\"", "url": "https://example.com/marketing/q3", "content": "Weekend Deals: every Sat/Sun, 6 Jul to 29 Sep" }
      ],
      "depends_on": [1]
    }
  ]
}
```

Example for a `code` story (the story has `"type": "code"`, `"repository": "https://github.com/acme/api"`, `"base_ref": "<commit hash>"`):

```json
{
  "title": "Limit requests per client",
  "thesis": "diff --git a/src/Limiter.cs b/src/Limiter.cs\n--- a/src/Limiter.cs\n+++ b/src/Limiter.cs\n@@ -10,6 +10,7 @@ class Limiter\n     public bool Allow(string client)\n     {\n+        if (client is null) return false;\n         return counter.Increment(client) <= Limit;\n     }\n",
  "argumentation": "A missing client id cannot be counted, so the request is refused [1]. The test run shows the new case [2].",
  "proofs": [
    { "kind": "code", "source": "src/Limiter.cs", "locator": "lines 10-14", "url": "https://github.com/acme/api/blob/<commit>/src/Limiter.cs#L10-L14", "content": "public bool Allow(string client)\n{\n    if (client is null) return false;\n    return counter.Increment(client) <= Limit;\n}" },
    { "kind": "test_output", "source": "dotnet test", "content": "Passed TestAllow_RefusesMissingClient" }
  ],
  "depends_on": []
}
```

For `code`, `depends_on` is optional: the server derives that a step depends on every earlier step touching one of its files. Declare other dependencies yourself. `depends_on` lists the 1-based positions of earlier steps a step builds on, so the reviewer is warned when one of them is flagged.

Hand the story to the **story-creation** skill to publish it.

## Self-check before handing over

- Does every statement or change of the result appear in the thesis of some step?
- Does every thesis follow the format of the type, and do the `code` diffs apply in order on `base_ref`?
- Does the argumentation cite every proof, and only proofs that exist?
- Can the reviewer check each step in under a minute without opening anything else?
- Is every `locator` exact and every `url` public?
- Would accepting all steps really mean the result is correct?
