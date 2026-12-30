---
name: production-readiness
description: Reviews a system, feature, or design before release across security, performance, cost, business goal, maintainability, and capacity at a stated load, returning an evidence-labeled verdict with prioritized minimal fixes. Use before a release, when making a scaling or architecture decision, or when asked whether a system can handle a target number of users.
---

# Production Readiness

Decide whether a system is ready for real users by checking evidence across six axes. Turn vague targets such as "100k users" into load numbers before judging anything.

## When to Use

- Before releasing a system or a high-impact feature
- When asked whether a system can handle a target number of users
- When comparing architectures by cost, risk, and capacity
- When a working feature has no agreed business metric or operating plan

For line-by-line review of a diff, use `code-review` instead.

## Required Inputs

Collect these before reviewing. If one is missing, write an explicit assumption. Ask only when the answer would change the verdict.

- **Purpose:** What the system does, who uses it, and what one hour of downtime costs them.
- **Load:** Registered users, daily active users, requests per user per day, and peak factor.
- **Sensitive data:** What hurts if it is leaked, lost, or wrong.
- **Budget:** Monthly limit for infrastructure and AI models.

## Load Arithmetic

```text
average requests per second = daily active users × requests per user per day ÷ 86,400
peak requests per second    = average × peak factor
```

Show the arithmetic, then compare the peak with a measured number. If nothing was measured, write `not measured` and propose the smallest load test that would measure it.

## Review Workflow

1. **State inputs and assumptions:** List them before any finding.
2. **Inspect the real system:** Read the code, configuration, queries, logs, and tests in scope.
3. **Audit all six axes:**
   - **Security:** Check authentication, authorization per record, secrets, input validation, and what an AI agent can reach.
   - **Performance:** Find the slowest query or call at peak. Require p95 latency and a query plan, not an average.
   - **Cost:** Estimate monthly cost now and at the target load. Name the item that grows fastest.
   - **Business goal:** Name the metric this should move and how to check it within 30 days.
   - **Maintainability:** Confirm another engineer can deploy, debug, and roll back from the documentation alone.
   - **Capacity:** Identify what fails first at peak and the signal that appears before it fails.
4. **Label every claim:** Use `Verified` (name the file, log, query, or test), `Assumption`, or `Unknown`.
5. **Report the result:**
   - **Verdict:** `Ready`, `Ready with conditions`, or `Not ready`, with one sentence of reasoning.
   - **Findings:** A table with axis, finding, label, severity, and smallest fix.
   - **First actions:** At most three, in order, each with a check that proves it is done.
   - **Unknowns:** Only those that could change the verdict.

## Red Flags

- Accepting "100k users" as a load target without active users, request rate, and peak factor
- Recommending new infrastructure without a measured bottleneck
- Reporting laptop load-test results as production capacity
- Declaring a system ready while a security or data-integrity question is still `Unknown`
- Running a load test, deployment, or data change against production during the review

## Gotchas

- "No significant risk found" is a valid result for an axis; state what was checked instead of inventing an issue.
- A missing business metric is a finding, even when the code is excellent.
- Prefer the smallest fix that removes the risk, such as an index, limit, or timeout, before a redesign.
