# Reliability (R) | PRFS-MTOD

> **Key question:** What happens when dependencies fail?

Reliability evaluates whether software can preserve correct behavior, protect data, and recover predictably when services, networks, databases, or infrastructure fail. **Resilience** is the ability to absorb, contain, and recover from those disruptions. A reliable implementation does not merely work on the happy path; it defines what should happen when a dependency is slow, unavailable, or returns an uncertain outcome.

This is one of the eight PRFS-MTOD quality dimensions. **Quality Economics** and **Continuous Quality Learning** govern how its outcomes are measured and improved; they are not additional scoring dimensions.

---
![Functionality](./images/Reliability-dim.png)
---

## 1. Objectives

- Prevent isolated dependency failures from becoming cascading outages.
- Preserve business invariants and data integrity during partial failure.
- Bound waiting, retries, and resource consumption.
- Define acceptable degraded behavior and recovery procedures.
- Make failure behavior observable and testable.

## 2. Evaluation Areas

### 2.1 Timeout Handling

**Review intent:** Every remote dependency call should have an appropriate time budget.

- Define connection, read/response, and overall request deadlines as applicable.
- Ensure nested calls and retries respect the caller's remaining deadline.
- Distinguish timeout from confirmed failure: the remote side may have completed the operation.
- Cancel or release resources when work can no longer provide value.

**Evidence:** Configured client timeouts, deadline propagation, tests with delayed dependencies, and metrics for timeouts.

### 2.2 Retry Mechanisms

**Review intent:** Recover from transient failures without amplifying overload.

- Retry only failures classified as transient and operations that are safe to repeat.
- Bound attempts and total elapsed time; use backoff and jitter where appropriate.
- Avoid independent retries at every layer that multiply load.
- Respect throttling signals and stop retrying when the request deadline expires.
- Define what happens after retry exhaustion.

**Evidence:** Retry policy, failure classification, tests for retry exhaustion, and retry-attempt metrics.

### 2.3 Circuit Breakers

**Review intent:** Contain repeated downstream failures.

- Define conditions that open the circuit and stop calls temporarily.
- Define controlled recovery probes and conditions for closing it.
- Distinguish dependency failure from application errors that should not trip the breaker.
- Specify fallback behavior when the circuit is open.

**Evidence:** Breaker configuration, state-transition tests, and operational dashboards.

### 2.4 Idempotency

**Review intent:** Repeated requests must not create unintended duplicate effects.

- Define which operations require idempotent behavior and the business meaning of a duplicate.
- Use durable idempotency keys or equivalent safeguards for side-effecting requests when appropriate.
- Handle the case where processing succeeds but the response is lost.
- Define concurrency, key expiry, and replay semantics.

**Evidence:** Duplicate-request and concurrent-request tests; persisted operation status where needed.

### 2.5 Transaction Boundaries

**Review intent:** Protect consistency when a workflow spans multiple steps.

- Identify business invariants and atomic database operations.
- Document which actions cannot share one transaction across services.
- Choose explicit compensation, reconciliation, or asynchronous recovery where needed.
- Avoid assuming a local rollback undoes an already completed remote action.

**Evidence:** Transaction design, partial-commit tests, reconciliation procedures, and invariant checks.

### 2.6 Recovery Strategies

**Review intent:** A failed operation must have a safe, documented path forward.

- Define restart/replay behavior, durable queues, dead-letter handling, or manual intervention as appropriate.
- Specify recovery objectives and ownership for critical workflows.
- Provide a way to reconcile uncertain or partially completed operations.
- Verify that recovery does not introduce duplicates or corrupt state.

**Evidence:** Recovery runbooks, restore/replay drills, and reconciliation results.

### 2.7 Graceful Degradation

**Review intent:** Preserve essential functions when noncritical dependencies are unavailable.

- Separate essential and optional capabilities.
- Define whether to fail closed, serve stale data, queue work, or temporarily disable a feature based on business and security requirements.
- Communicate degraded behavior honestly to users and upstream systems.
- Avoid fallbacks that silently violate business rules or expose sensitive data.

**Evidence:** Documented degradation policy and tests with optional dependencies unavailable.

## 3. Expanded Review Checklist

### Dependency failure
- [ ] What happens when downstream systems fail, time out, or respond slowly?
- [ ] Are dependencies and critical failure paths documented?
- [ ] Can one failing dependency exhaust threads, connections, or queues?

### Retry and isolation
- [ ] Are retries bounded by attempt count and total deadline?
- [ ] Are backoff, jitter, and retryable-error rules appropriate?
- [ ] Could retries across layers amplify an outage?
- [ ] Are circuit breakers or other isolation mechanisms warranted?

### Correctness and consistency
- [ ] Are operations idempotent where retries or duplicate delivery are possible?
- [ ] Can partial failures occur, and are they handled explicitly?
- [ ] Can data corruption, duplicate effects, or inconsistent state occur?
- [ ] Are transaction boundaries and compensation/reconciliation rules clear?

### Recovery and user impact
- [ ] Is there a defined recovery path after retries are exhausted?
- [ ] Is degraded operation safe and consistent with business requirements?
- [ ] Are failure states visible to operators and understandable to callers?
- [ ] Have the failure and recovery paths been tested?

## 4. Failure Scenario Matrix

| Scenario | Expected design consideration | Suggested validation |
| --- | --- | --- |
| Dependency is slow | Enforce time budget and release resources | Inject latency beyond timeout |
| Temporary network failure | Safe bounded retry if eligible | Fail first attempt, then recover |
| Sustained dependency outage | Contain load; return defined fallback or error | Simulate prolonged unavailability |
| Response lost after successful write | Avoid duplicate side effects | Replay same request/key |
| Database commit succeeds, later step fails | Reconcile or compensate according to contract | Inject failure between steps |
| Service restarts during processing | Resume or safely replay durable work | Restart during in-flight workflow |
| Optional service unavailable | Preserve core function when permitted | Disable optional dependency |

## 5. Rubric (1–5)

| Score | Assessment | Evidence-based interpretation |
| --- | --- | --- |
| **1** | **Catastrophic failure risk** | Common dependency failures can cause data loss/corruption, uncontrolled duplicate effects, or cascading outages; no credible recovery path. |
| **2** | **Poor resilience** | Some error handling exists, but retries, timeouts, consistency, or recovery remain unsafe or largely untested. |
| **3** | **Handles common failures** | Basic timeouts, bounded retries, and error handling exist; common failure scenarios are tested, but complex partial failures or recovery gaps remain. |
| **4** | **Resilient design** | Failure containment, idempotency, transaction safety, degradation, and recovery are designed and validated for relevant scenarios. |
| **5** | **Production-grade fault tolerance** | Critical failure modes are repeatedly exercised; recovery is measurable, documented, monitored, and shown to preserve defined business invariants. |

**Scoring guidance:** Score against the system's actual criticality and failure modes. A circuit breaker, queue, or distributed transaction is not mandatory in every system. A score of 5 requires evidence, not merely the presence of patterns or libraries. Critical data-integrity risks should block release regardless of average score.

## 6. Practical Example: Order Submission

**Scenario:** An order API sends a request to a downstream fulfillment service. The service completes the operation, but its response is lost.

**Weak implementation:** The API retries blindly, potentially creating a second fulfillment request, then reports an ambiguous result.

**Stronger implementation:**
1. Establish the expected business behavior for repeated submissions.
2. Use a stable operation identifier and durable state tracking where appropriate.
3. Apply a bounded timeout/retry policy only to safe operations.
4. On an uncertain result, query or reconcile the downstream operation before issuing another side effect.
5. Record the outcome and provide a clear status to the caller.
6. Test lost responses, concurrent duplicates, and restart/replay cases.

**PRFS-MTOD interaction:** Functionality defines the correct order outcome; Reliability protects that outcome during failure; Observability makes uncertain states diagnosable; Testability verifies failure paths.

## 7. Evidence to Request in a Pull Request

- Dependency map and failure-mode assumptions.
- Timeout, retry, breaker, and fallback configuration where applicable.
- Defined transaction and idempotency semantics.
- Unit/integration tests for timeout, retry exhaustion, duplicate delivery, and partial failure.
- Monitoring or logs sufficient to identify recovery failures.
- Runbook or recovery procedure for critical workflows.

## 8. Suggested Metrics

| Metric | Why it matters |
| --- | --- |
| Dependency timeout rate | Detects slow or unavailable dependencies |
| Retry attempts per request | Reveals retry amplification and overhead |
| Circuit-breaker open duration | Shows dependency isolation and recovery behavior |
| Failed/unfinished business operations | Captures reliability impact on user outcomes |
| Duplicate side-effect incidents | Tests idempotency effectiveness |
| Reconciliation backlog and age | Indicates unresolved partial operations |
| Recovery time for incidents | Measures operational recovery performance |
| Availability of critical workflows | Tracks whether essential business functions remain usable |

Define metric scope and denominators consistently; distinguish technical failures from business validation failures.

## 9. AI-Assisted Development and Review

Use this prompt when asking an AI assistant to design or review a service:

> Evaluate this implementation using the **Reliability (R)** dimension of PRFS-MTOD. Identify dependency failure modes, timeouts, retry safety, circuit-breaker needs, idempotency, transaction boundaries, recovery strategies, and graceful degradation. Explain how partial failures affect business invariants. Provide concrete tests and operational evidence. Assign a score from 1 to 5 using the rubric, identify release-blocking risks, and distinguish observed evidence from assumptions. Do not add resilience mechanisms without a justified failure mode.

## 10. Adoption and Validation

1. Identify critical workflows and dependencies.
2. Define business invariants, acceptable degradation, and recovery objectives.
3. Document failure policies for each critical dependency.
4. Implement only the safeguards justified by those failure modes.
5. Run controlled fault-injection and recovery tests.
6. Capture baseline incident, recovery, and maintenance metrics.
7. Revisit the design as real operational evidence accumulates.

## 11. Governing Factors

**Quality Economics:** Compare the engineering and infrastructure costs of timeouts, retries, redundancy, fault isolation, recovery tooling, and resilience testing against outage costs, incident response, lost or duplicated transactions, and maintenance effort. Evaluate lifecycle trade-offs and avoid resilience mechanisms whose complexity or operating cost is disproportionate to the business risk.

**Continuous Quality Learning:** Link production reliability incidents and near misses to versioned requirements, architectural decisions, AI prompts, recovery procedures, fault-injection scenarios, and regression tests. Use root-cause analysis to improve failure-handling specifications and verify whether the same class of incident recurs in future releases.

The governing factors apply across all eight PRFS-MTOD dimensions. Their value should be evaluated using measured outcomes; adoption alone does not establish cost savings or reduced incidents.

## 12. References

- [PRFS-MTOD README: Reliability (R)](https://github.com/rajsandilya/PRFS-MTOD/blob/main/README.md#reliability-r)
- [PRFS-MTOD Governing Factors](./Governing-Factors.md)
- [Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://d1.awsstatic.com/builderslibrary/pdfs/timeouts-retries-and-backoff-with-jitter.pdf)

---

**PRFS-MTOD Reliability Principle:** A system is not resilient because it never fails. It is resilient when failures are contained, business correctness is protected, and recovery is predictable and verifiable.
