---
name: work-report
description: Writes one short outcome-first report for a finished module, feature, or fix instead of fragmented checkpoints, numbered sub-steps, and extra Markdown files. Use when reporting progress, finishing a task, writing a checkpoint or summary, or when about to create a status, plan, or notes file.
---

# Work Report

Report what changed for the user of the system, not every step taken to get there. One module gets one report, and the length matches the risk, not the effort.

## When to Use

- Finishing a module, feature, refactor, or bug fix
- Reporting progress on work that spans several steps
- Before creating any checkpoint, status, plan, or notes file

## Report Rules

1. **One module, one report:** Combine validation, field mapping, error handling, and similar parts into the module they belong to. Never number sub-steps such as `1.1a` or `1.1b`.
2. **Report in chat by default:** Create a Markdown file only when the user asks, or when the repository already requires one. Update the existing file instead of adding another.
3. **Lead with the outcome:** The first sentence says whether the module works and what it now does.
4. **Match length to risk:** Routine work gets at most 8 lines and about 120 words, with one fact per line. Go longer only for data loss, security, money, a breaking change, or a decision the user must make.
5. **Keep routine problems out:** Omit an error that was found and fixed during the work unless it changes how the user should use, deploy, or maintain the module.
6. **Never hide what matters:** Always state failed or skipped checks, known limits, and unfinished scope, even when that makes the report longer.
7. **Report at milestones:** Do not post a checkpoint per file or sub-step. Interrupt only for a blocker or a decision.

## Format

```markdown
**<Module>: <done | partly done | blocked>.** <What it does now, in one sentence.>

- **Changed:** <behavior, grouped, at most 3 points>
- **Checked:** <what was run and the result>
- **Needs attention:** <limit, risk, or decision; omit this line if there is none>
```

Example:

```markdown
**Product import: done.** Users can upload a CSV of up to 5,000 rows and fix rejected rows before saving.

- **Changed:** upload, column mapping, and per-row validation with a downloadable error list
- **Checked:** 12 import tests pass; a 5,000-row file finished in 8 seconds locally
- **Needs attention:** files above 5,000 rows are rejected; background import is not built
```

## Red Flags

- Creating `checkpoint-1.md`, `import-validation-notes.md`, or a file per sub-step
- Splitting one module into numbered parts that the user never asked to track
- Describing a small fix with words such as "critical" or "comprehensive"
- Packing several results into one long bullet to stay under the line limit
- Listing every edited file when the diff already shows it
- Writing a short report that leaves out a failed test

## Gotchas

- Detailed notes suggest a serious problem. Use detail only when the problem is serious.
- Internal task tracking is fine; it does not belong in the report.
- An architectural decision belongs in one `engineering-decision` record, not in the report.
