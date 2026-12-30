---
name: dependency-decision
description: Requires a short proposal and explicit user approval before adding, replacing, or major-upgrading a package, covering purpose, impact, benefits, drawbacks, and the no-dependency alternative. Use when about to install a library, add a dev tool or plugin, run a package-manager add command, or edit a dependency manifest.
---

# Dependency Decision

Treat every new dependency as a long-term maintenance commitment. Propose it, explain the trade-off, and wait for approval before installing.

## When to Use

- Before `bun add`, `npm install <package>`, `pip install <package>`, `cargo add`, or similar
- Before adding an entry to `package.json`, `requirements.txt`, `pyproject.toml`, or `Cargo.toml`
- Before replacing a library or upgrading its major version
- Before adding a generator or component that pulls in new packages

Restoring packages already listed in the lockfile, such as `bun install --frozen-lockfile`, needs no approval.

## Decision Workflow

1. **Define the need:** State the problem in one sentence, without naming a package.
2. **Search for an existing answer, in this order:** code in this repository, packages already installed, the language or platform standard library, then a small local implementation.
3. **Check the candidate:** Read the manifest and official sources for the latest release date, license, transitive dependencies, install scripts, and bundle size when it ships to the browser. Mark anything not checked as `Unknown`.
4. **Propose, then stop:** Send the proposal below and wait. Continue only with work that does not depend on the answer.
5. **Install exactly what was approved:** Use the repository's package manager. Ask again if the package, major version, or scope changes.
6. **Verify:** Confirm the manifest and lockfile contain only the approved change.

## Proposal Format

```markdown
**Add `<package>@<version>`?** <Purpose in one sentence.>

- **Without it:** <best alternative and its approximate size or effort>
- **Benefits:** <at most 2 points>
- **Drawbacks:** <at most 2 points, including maintenance or lock-in>
- **Impact:** <runtime or dev only, bundle size, transitive packages, files affected>
- **Recommendation:** <install or do not install, with the deciding reason>
```

## When a Dependency Is Usually Right

Recommend an established library instead of custom code for cryptography, authentication protocols, time zones, spreadsheet or PDF parsing, and payment SDKs. Small mistakes there are expensive. Approval is still required.

## Red Flags

- Installing first and explaining afterward
- Adding a package for a function that fits in about 30 clear lines
- Adding a second library for a job an installed one already does
- Hiding a new package inside a larger change
- Treating approval of a feature as approval of its dependencies

## Gotchas

- Development dependencies also run code on the machine and in CI, so the same rule applies.
- Avoiding a dependency is not a goal by itself; a fragile rewrite of a proven library is also a bad decision.
- If the user already named the package to install, that is approval for that package only.
