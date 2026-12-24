# Deployability (D) | PRFS-MTOD

> **Key question:** Can this change be released safely?

Deployability evaluates whether software can move into production predictably, with controlled exposure, verified compatibility, measurable health, and a practical recovery path.

**Guiding principle:** Code that works in development is not necessarily safe to release. A production-ready change must account for existing users, running versions, persistent data, external dependencies, and operational support.

---
![Functionality](./images/Deployability-dim.png)
---

## 1. Understand the release context

Before scoring, determine:

- **Business criticality:** Which transactions, customers, and contractual commitments could be affected?
- **Architecture:** Monolith, microservices, serverless, batch processing, event-driven systems, or hybrid deployment.
- **Runtime environment:** On-premises, AWS, Azure, Kubernetes, managed services, or combinations.
- **Release boundaries:** Can services deploy independently? Are old and new versions expected to coexist?
- **State:** Which databases, queues, caches, files, and external systems persist across releases?
- **Operational ownership:** Who approves, executes, observes, pauses, and reverses a release?
- **Recovery limits:** What are acceptable downtime, data loss, and recovery time for this workload?

**Context gate:** A high Deployability score requires evidence about the target environment, rollout process, compatibility, and recovery. If these are unknown, mark the assessment **provisional**.

## 2. Evaluation areas

### 2.1 Backward compatibility

**Review question:** Can existing clients and running versions continue operating during and after the change?

Inspect:

- REST API fields, endpoints, status codes, and error contracts.
- Message/event schemas and consumer expectations.
- Database schema compatibility during mixed-version deployment.
- Configuration, authentication, and permission changes.
- Behavior of older mobile apps, external integrations, and long-running workflows.

**Illustrative API example:**

```json
// Existing response
{ "orderId": "ORD-101", "status": "CONFIRMED" }
```

```json
// Proposed additive response
{ "orderId": "ORD-101", "status": "CONFIRMED", "trackingAvailable": false }
```

Adding an optional field *may* be compatible when consumers tolerate unknown fields. Compatibility must be verified against actual consumer contracts. Renaming `status` or changing its meaning can break clients.

**Evidence:** Consumer contract tests, version compatibility matrix, mixed-version tests, and migration plan.

### 2.2 Rollback and recovery strategy

**Review question:** If the release fails, can the team restore acceptable service without corrupting data?

Distinguish:

- **Application rollback:** Return traffic or deployment artifacts to a previous working version.
- **Feature rollback:** Disable new behavior using a controlled feature flag.
- **Forward fix:** Apply a corrective release when reverting is unsafe or impossible.
- **Data recovery:** Restore or reconcile persistent state, which may not be reversible merely by redeploying old code.

**Review scenarios:**

1. A new service version produces elevated error rates.
2. A schema migration has already changed production data.
3. A new event format has been consumed by downstream systems.
4. A payment or order operation has already created irreversible external side effects.

For each, define a recovery owner, trigger, steps, validation, and expected data implications.

**Critical distinction:** Rolling back application code does **not** automatically undo database migrations, emitted events, or external business transactions.

**Evidence:** Practiced rollback, immutable previous artifact, backup/recovery validation, and documented decision criteria.

### 2.3 Feature flags

**Review question:** Can deployment be separated from enabling new business behavior?

**Illustrative Java example:**

```java
public OrderResult placeOrder(OrderRequest request) {
    if (featureFlags.isEnabled("new-allocation", request.customerId())) {
        return newAllocationService.allocate(request);
    }
    return existingAllocationService.allocate(request);
}
```

*Illustrative only. Real systems must define stable targeting, flag evaluation failure behavior, consistency, and authorization.*

Inspect:

- Default-off or explicitly approved activation behavior.
- Targeted rollout by cohort, tenant, region, or percentage where appropriate.
- Kill-switch ownership and permission controls.
- Tests for enabled and disabled paths.
- Expiration/removal plans for temporary flags.
- Whether disabling a flag is safe after persistent data or external side effects have changed.

**Trade-off:** Flags reduce exposure but add branching, testing, configuration, and cleanup costs. A flag is not a substitute for backward-compatible data design.

### 2.4 Database migrations

**Review question:** Can the database evolve safely while application versions overlap?

For long-lived systems, consider an **expand, migrate, contract** approach when appropriate:

1. **Expand:** Add compatible schema elements without immediately removing old ones.
2. **Migrate:** Deploy code supporting both representations; backfill and validate data safely.
3. **Contract:** Remove obsolete fields only after consumers have migrated and recovery windows are addressed.

**Risky migration:**

```sql
-- Potentially breaks older application versions immediately
ALTER TABLE orders DROP COLUMN customer_name;
```

**Safer staged approach (illustrative):**

```sql
-- Phase 1: introduce a new nullable field
ALTER TABLE orders ADD COLUMN customer_display_name VARCHAR(255);

-- Phase 2: deploy compatible application logic and perform a controlled backfill
-- Phase 3: verify readers, writers, and downstream consumers have migrated
-- Phase 4: remove the old column in a later release, if approved
```

Inspect:

- Migration ordering, idempotency where appropriate, and version tracking.
- Table size, lock duration, performance impact, and backfill rate.
- Mixed-version read/write compatibility.
- Backup, reconciliation, and recovery procedures.
- Data retention and regulatory obligations.

**Evidence:** Migration rehearsal on representative data, query/performance observations, rollback/forward-fix plan, and data validation results.

### 2.5 Release strategy

**Review question:** Does the deployment method limit blast radius and provide decision points?

| Strategy | Typical use | Key trade-off |
| --- | --- | --- |
| All-at-once | Low-risk or isolated environments | Broad exposure if defects escape |
| Rolling | Gradual replacement of instances | Mixed versions must remain compatible |
| Blue/green | Switch between old and new environments | Extra capacity and state consistency considerations |
| Canary | Expose a small cohort first, then expand | Requires trustworthy health signals and traffic control |
| Feature-flag rollout | Activate behavior independently of deployment | Adds flag lifecycle and state-management complexity |

A proposed staged rollout:

1. Validate the exact artifact and configuration in a representative environment.
2. Run automated checks and predeployment readiness review.
3. Release to a limited stage or cohort where feasible.
4. Observe technical **and business** health during a defined evaluation period.
5. Promote only when acceptance gates pass.
6. Pause, disable, roll back, or forward-fix when stop conditions trigger.
7. Verify the final production state and close the release record.

**Evidence:** Pipeline definitions, release stages, health gates, promotion criteria, and a completed rehearsal.

### 2.6 Operational readiness

**Review question:** Can the support team detect, understand, and respond to release problems?

Inspect:

- Health/readiness checks and meaningful postdeployment smoke tests.
- Metrics, traces, logs, dashboards, and business outcome indicators.
- Alert routing, on-call ownership, escalation, and runbooks.
- Configuration/secrets management and infrastructure-as-code review.
- Capacity, scaling, resource limits, and dependency availability.
- Release notes, support communications, and change approvals where needed.
- Supply-chain integrity and artifact provenance.

**Example:** A service may return HTTP 200 while order allocation is stalled. Deployment acceptance should check a critical business transaction, not only process health.

**Evidence:** Operational checklist, alert test, dashboard, runbook, smoke-test results, and owner acknowledgment.

## 3. Deployment context: AWS, Azure, and shared responsibility

Cloud providers supply deployment and monitoring capabilities, but they do not know every application-specific business contract, database side effect, or recovery requirement.

**AWS examples to evaluate:**

- ECS/EKS, Lambda, EC2, or other runtime deployment behavior.
- CodeDeploy/pipeline stages and traffic shifting when applicable.
- CloudWatch alarms or equivalent health signals.
- IAM permissions, secrets, network configuration, and infrastructure changes.

**Azure examples to evaluate:**

- App Service deployment slots, Azure Container Apps revisions, AKS rollout patterns, or other relevant service mechanisms.
- Azure Monitor or equivalent health gates.
- Identity, configuration, networking, and database dependencies.

For each selected service, identify what the platform automates, what the platform team configures, and what application engineers must verify. Do not assume that a platform's rollback feature can reverse persistent data changes.

## 4. Release safety checklist

### Compatibility and state
- [ ] Is the change backward compatible with existing clients and consumers?
- [ ] Have mixed-version scenarios been evaluated?
- [ ] Are database migrations staged, rehearsed, and safe for production data?
- [ ] Are external side effects and message schema changes accounted for?

### Release and recovery
- [ ] Can the change be rolled back or safely forward-fixed?
- [ ] Has recovery been tested rather than merely documented?
- [ ] Does the change support progressive rollout where appropriate?
- [ ] Are feature flags tested, controlled, and removable?
- [ ] Are promotion and abort conditions explicit?

### Operational readiness
- [ ] Are smoke tests and critical business health checks defined?
- [ ] Are metrics, alerts, dashboards, and logs available during rollout?
- [ ] Are owners, runbooks, and escalation paths identified?
- [ ] Are deployment artifacts, configuration, and infrastructure changes traceable?
- [ ] Are data backup, recovery, and reconciliation plans adequate?
- [ ] Are deployment and support teams prepared for the change?

## 5. Rubric (1–5)

| Score | Assessment | Evidence-oriented interpretation |
| --- | --- | --- |
| **1** | **High deployment risk** | Release can cause severe disruption or data loss with no credible containment or recovery plan. |
| **2** | **Difficult to release** | Significant manual steps, incompatibilities, or untested recovery paths create substantial risk. |
| **3** | **Deployable with caution** | A workable release plan exists, but important compatibility, automation, monitoring, or recovery gaps remain. |
| **4** | **Safe deployment** | Compatibility, staged release, monitoring, and recovery are well defined and verified for important scenarios. |
| **5** | **Production-ready deployment** | Automated quality gates, controlled exposure, proven recovery, data-safe evolution, operational ownership, and continuous improvement are demonstrated. |

### Scoring guidance

- Score **demonstrated release safety**, not simply the presence of a CI/CD pipeline.
- An untested rollback plan should not be treated as proven recovery.
- A high score requires a credible data and external-side-effect strategy.
- Adapt progressive rollout expectations to the system's scale and risk; not every change requires blue/green infrastructure.
- Mark scores provisional when production configuration, migration evidence, or recovery results are missing.
- Critical failures in Security, Reliability, Functionality, or Observability should remain visible in those dimensions, even if the deployment process itself is mature.

## 6. Governing Factor I: Quality Economics

> **Key question:** What does safe release engineering cost, and what downstream incident or rework costs might it reduce?

Safe deployment has upfront and recurring costs: automation, parallel capacity, test environments, monitoring, migration rehearsals, and operational training. The economic question is whether these investments improve lifecycle outcomes compared with their alternatives.

### Suggested measurements

| Metric | Meaning |
| --- | --- |
| Pipeline engineering and maintenance hours | Automation effort |
| Release execution effort | Engineering/operator time per deployment |
| Parallel environment cost | Blue/green or staging infrastructure cost |
| Migration rehearsal effort | Preparation and validation cost |
| Change failure rate | Proportion of deployments requiring remediation, under a consistent definition |
| Deployment rework rate | Unplanned corrective deployments |
| Failed deployment recovery time | Time to recover from a failed change |
| Customer impact | Duration and scope of release-related disruption |
| Rollback/forward-fix effort | Labor and operational cost of recovery |
| PRFS-MTOD adoption overhead | Extra reviews, training, and governance |

### Hypothetical comparison, not observed results

- **Project A:** An all-at-once release removes a database field still used by an older consumer. Recovery requires urgent coordination and a corrective migration.
- **Project B:** A compatible schema expansion, consumer migration, staged rollout, and health gates identify issues before field removal.
- Measure actual implementation overhead, environment costs, failures, and recovery effort before concluding that Project B delivers net savings.

**Suggested accounting:**

`Deployment lifecycle cost = Release engineering + Pipeline/platform operations + Migration preparation + Recovery/rework + Non-overlapping realized incident costs`

Avoid double-counting labor and incident expenses. Compare similar workloads, observation periods, and release frequency. PRFS-MTOD's hypothesized lifecycle savings remain unvalidated until measured.

**Economic principle:** Use the least complex release controls that adequately reduce the workload's real business and operational risk.

## 7. Governing Factor II: Continuous Quality Learning

> **Key question:** What did failed or difficult releases teach us, and how do we improve the next release?

### Closed-loop workflow

1. Record the release, affected versions, impact, deployment stage, and recovery timeline.
2. Identify whether the failure originated in requirements, compatibility assumptions, architecture, migration, pipeline, configuration, testing, or monitoring.
3. Correct the implementation and safely restore service.
4. Update versioned requirements, design guidance, developer specifications, AI prompts, release checklists, and tests.
5. Add a regression or deployment rehearsal that reproduces the failure mode safely.
6. Measure recurrence, recovery time, and release effort in later changes.

### Example: Breaking schema change

**Incident:** A new service version deploys successfully, but an older background worker fails because a column was removed.

**Immediate correction:** Restore compatible behavior using an approved recovery or forward-fix plan.

**Root cause:** The design and deployment review omitted mixed-version database consumers.

**Learning update:**

- Require a consumer inventory for schema changes.
- Require staged expand/migrate/contract planning for relevant persistent data.
- Add mixed-version integration tests.
- Update AI prompts to flag destructive schema changes and request compatibility evidence.
- Record the migration plan, approvals, and verification evidence alongside the change.

**Principle:** The next release should benefit from improved development inputs, not merely a patch to the failed release.

## 8. AI-generated code: Deployability review

Before code generation, provide non-secret context:

- Target runtime and deployment platform.
- Existing API, event, database, and client compatibility requirements.
- CI/CD, configuration, secrets, and infrastructure conventions.
- Rollout and rollback/forward-fix expectations.
- Critical business transactions, health gates, and operational ownership.

After generation, verify:

- No unapproved breaking API or event changes.
- No destructive migration without a staged data-safe plan.
- No hidden assumptions about environment variables, secrets, ports, or platform defaults.
- Readiness checks and shutdown behavior match the runtime.
- Feature flags and old/new behavior are tested.
- The proposed recovery path is feasible for persistent state and external effects.
- Evidence of pipeline execution, deployment tests, and rollback is real rather than asserted by the assistant.

### Copy-ready PRFS-MTOD review prompt

> Review this implementation using PRFS-MTOD Deployability (D). Determine whether the change can be released safely in its actual target environment. Evaluate backward compatibility, rollback and forward-fix strategy, feature flags, database migrations, release strategy, and operational readiness. Identify mixed-version risks, persistent-data implications, external side effects, and dependencies. For each finding, provide code/configuration evidence, business impact, recommended mitigation, accountable owner, and a verification or rehearsal scenario. Assign a provisional 1–5 score using the PRFS-MTOD rubric, explain missing evidence, and define release promotion/abort criteria. Include Quality Economics measures and Continuous Quality Learning updates to requirements, architecture, AI prompts, tests, and runbooks. Do not claim deployment or rollback was tested unless execution evidence is available.

## 9. Review record template

| Field | Record |
| --- | --- |
| Change / PR | Identifier and artifact version |
| Business impact | Critical workflows and affected users |
| Deployment target | Cloud/on-prem platform, runtime, environment |
| Compatibility | APIs, events, consumers, mixed-version behavior |
| State changes | Database migration, data backfill, external effects |
| Release strategy | Rolling, blue/green, canary, flags, or other |
| Health gates | Technical and business metrics, stop criteria |
| Recovery | Rollback/forward-fix owner, steps, rehearsal evidence |
| Operational readiness | Alerts, runbooks, approvals, support coverage |
| Deployability score | 1–5, provisional/final, rationale |
| Quality Economics | Pipeline, platform, migration, incident, and rework costs |
| Continuous Quality Learning | Updated specifications, prompts, tests, incident links |
| Decision | Approve, block, or accept documented residual risk |

## 10. References

- [PRFS-MTOD README: Deployability (D)](https://github.com/rajsandilya/PRFS-MTOD/blob/main/README.md#deployability-d)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)
- [AWS Well-Architected: Safe deployment strategies](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops04-bp01.html)
- [Azure Well-Architected: Safe deployments](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments)
- [Azure Container Apps: Blue-green deployment](https://learn.microsoft.com/en-us/azure/container-apps/blue-green-deployment)

*This is a proposed expansion of the PRFS-MTOD Deployability dimension. Examples are illustrative and do not represent a completed production readiness assessment.*
