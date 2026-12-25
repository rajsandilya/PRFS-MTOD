# PRFS-MTOD Review Tiers

> **Principle:** Comprehensive in scope, proportional in application.

The eight PRFS-MTOD dimensions remain the shared quality model. The review tier determines how deeply they are examined and which receive numerical scores. The two governing factors, **Quality Economics** and **Continuous Quality Learning**, apply to every tier but are not additional scores.

## Tier selection

| Tier | Use when | Expected review | Scorecard |
| --- | --- | --- | --- |
| **1: Lightweight** | Localized, low-risk changes with clear requirements and tests | Summarize impact; inspect relevant dimensions; confirm tests and basic release implications | Score affected dimensions only; mark others **Not assessed** |
| **2: Standard** | Routine features, integration changes, meaningful refactors | Review affected dimensions and relevant cross-cutting risks; inspect contracts, tests, and deployment context | Evidence-based scores for relevant dimensions |
| **3: Full** | Critical business logic, security-sensitive work, major architecture, data migrations, broad changes | Assess all eight dimensions, architecture, operations, testing, and release evidence | All eight scores where supported; otherwise **Incomplete** |

A low line count is **not** proof of low risk. A small change to authorization, financial calculations, transactions, schema, or deployment configuration may require Tier 3.

## Suggested selection procedure

1. Identify business impact, affected components, trust boundaries, persistent state, and operational exposure.
2. Apply the [Risk Classification and Escalation Checklist](Risk-Classification-and-Escalation.md).
3. Choose the **highest tier triggered**, documenting why.
4. Review the change and collect test or configuration evidence.
5. Escalate if unexpected risk, missing context, or a critical finding emerges.
6. Record the decision and governing-factor observations.

## Minimum checks for every tier

- [ ] Business intent and acceptance criteria are understood.
- [ ] Security and sensitive-data implications are screened.
- [ ] Tests or other verification evidence are recorded.
- [ ] Compatibility and release implications are considered.
- [ ] Unknown risks are disclosed rather than assumed safe.
- [ ] Quality Economics captures review effort and trade-offs.
- [ ] Continuous Quality Learning records reusable lessons when relevant.

## Tier 1 output

```markdown
### PRFS-MTOD Lightweight Review
- Change / PR:
- Tier rationale:
- Affected dimensions and findings:
- Other dimensions: Not assessed
- Tests and evidence:
- Risk / release decision:
- Quality Economics: review effort and likely trade-off
- Continuous Quality Learning: lesson or None identified
```

## Tier 2 output

Use the Tier 1 fields plus a score and evidence for each relevant dimension, integration impact, and unresolved risks. Avoid reporting an overall score out of 40 unless all eight dimensions have been assessed.

## Tier 3 output

Use the full PRFS-MTOD scorecard, detailed findings, test and operational evidence, rollback/recovery implications, and both governing factors. **No aggregate score can override a critical release blocker.**

## Governance

- The developer proposes a tier; the reviewer can raise it.
- Teams should agree on escalation rules before using the tiers as a release gate.
- Review tier and evidence requirements are versioned and revisited after incidents.
- These are proposed adoption guidelines, not a guarantee that a given tier is sufficient for every organization.
