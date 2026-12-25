# PRFS-MTOD Adoption Evidence Tracker

> Track whether risk-based reviews and AI workflows improve engineering outcomes. This is a measurement template, **not** evidence that PRFS-MTOD has already produced savings.

## Measurement rules

- Use comparable projects or a consistent before/after baseline.
- Record change risk tier, complexity, team context, and observation period.
- Distinguish observed costs from estimates; do not count hypothetical avoided incidents as realized savings.
- Do not double-count incident-response labor already included in maintenance hours.
- Record missing values as **Not available**, never as zero.
- Use consistent definitions across teams and periods.

## Per-change record

| Field | Value |
| --- | --- |
| Change / PR ID | |
| Date and project | |
| Risk tier and rationale | |
| Dimensions assessed / Not assessed | |
| Human review minutes | |
| AI review usage cost / time | |
| Tests executed and results | |
| Confirmed findings by severity | |
| False-positive findings | |
| Rework hours | |
| Escaped defects (later observation) | |
| Production incidents / impact | |
| Prompt or rubric version | |
| Learning update / issue link | |
| Owner and follow-up date | |

## Quality Economics

Suggested non-overlapping cost model:

`Total observed quality-related cost = Review + Testing + Tooling + Rework + Incident costs not already counted + Ongoing maintenance`

Include training, framework governance, and extra infrastructure costs when comparing adoption. Use actual hourly labor rates only when authorized and available. Report net benefits or ROI only when a defensible baseline exists.

## Continuous Quality Learning

For each confirmed escaped defect or repeated review gap:

1. Record incident/finding ID, impact, and reproduction evidence.
2. Identify the earliest preventable stage: requirement, architecture, prompt, implementation, test, review, or deployment.
3. Propose a versioned update to the appropriate input.
4. Obtain accountable approval and link the commit.
5. Add regression or validation evidence.
6. Track recurrence in subsequent releases.

## Pilot evaluation

Compare Lightweight, Standard, and Full review outcomes for **comparable risk groups**, not by mixing unrelated changes. Assess review time, verified findings, false positives, rework, escaped defects, incident severity, and total observed cost. A lower review time is not a success if critical defects increase.

### Monthly summary template

```markdown
Period:
Projects and change counts by tier:
Baseline / comparison group:
Review and AI costs:
Confirmed findings:
Escaped defects and incidents:
Rework and maintenance effort:
Scoring disagreements:
Prompt/rubric changes approved:
Evidence limitations:
Decision for next iteration:
```
