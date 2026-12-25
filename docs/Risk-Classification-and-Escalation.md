# PRFS-MTOD Risk Classification and Escalation Checklist

> Choose review depth based on potential business and technical consequences, not diff size.

## Step 1: Screen the change

Mark each applicable risk. A **Yes** to a high-impact trigger should normally escalate to **Full** review or a specialist assessment, even for a one-line change.

| Question | Yes / No / Unknown | Suggested response |
| --- | --- | --- |
| Does the change alter authentication, authorization, secrets, or PII handling? | | Full security-focused review |
| Does it change financial results, critical business rules, or data integrity? | | Full functionality/reliability review |
| Does it change database schemas, backfills, retention, or irreversible state? | | Full migration and recovery review |
| Does it break or change API/event contracts or external integrations? | | Standard or Full based on consumers and impact |
| Does it introduce concurrency, retries, idempotency, or distributed transactions? | | Standard or Full based on criticality |
| Does it change cloud permissions, infrastructure, rollout, or recovery? | | Full deployment/security review when high impact |
| Does it affect high-volume, customer-critical, or regulated workflows? | | Full review |
| Are requirements, tests, dependencies, or production context unknown? | | Escalate until the unknowns are resolved |

## Step 2: Classify remaining changes

- **Lightweight:** Isolated, well-understood, reversible change; no high-impact trigger; relevant tests exist.
- **Standard:** Multiple components or meaningful behavior change with manageable risk and clear verification.
- **Full:** Any high-impact trigger, broad architecture change, critical business exposure, or unresolved major uncertainty.

## Step 3: Record the decision

```markdown
### PRFS-MTOD Risk Classification
Change / PR:
Business impact:
Affected services and data:
High-impact triggers:
Unknowns:
Proposed tier:
Reviewer-approved tier:
Rationale:
Required evidence:
Escalation owner:
```

## Step 4: Reclassify when needed

Escalate if review uncovers an undocumented dependency, failed contract test, missing recovery plan, high-severity defect, or uncertain production impact. A tier is a starting decision, **not permission to ignore newly discovered risks**.

## Governing factors

- **Quality Economics:** Record time spent on classification/review and later rework or incidents; test whether tiers reduce overhead without increasing unacceptable failures.
- **Continuous Quality Learning:** After a missed defect, revise the trigger that would have caught it, version the checklist, and validate the new rule on subsequent changes.
