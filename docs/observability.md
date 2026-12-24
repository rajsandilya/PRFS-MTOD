# Observability (O) | PRFS-MTOD

> **Key question:** Can we troubleshoot production issues effectively?

Observability evaluates whether engineers can infer what a running system is doing, detect unexpected behavior, locate the source of failures, and validate recovery using evidence from production. It is more than writing logs or installing a monitoring dashboard.

**Guiding principle:** A system is not truly observable simply because it emits telemetry. Its signals must answer meaningful operational and business questions when something goes wrong.

---
![Observability](./images/Observability-dim.png)
---

## 1. Understand the deployment and business context

Before scoring, determine:

- **Business journeys:** Which outcomes matter (e.g., order accepted, inventory allocated, payment completed)?
- **Architecture:** Monolith, microservices, asynchronous messaging, scheduled jobs, third-party APIs, databases, cloud services.
- **Ownership:** Who supports each component and receives incidents?
- **Critical failure modes:** Timeouts, retries, partial failures, dropped messages, data inconsistency, slow requests.
- **Environment:** What telemetry is available in development, staging, and production?
- **Privacy/security:** What data may be logged, retained, exported, or accessed?
- **Operational goals:** Which service-level indicators (SLIs), objectives (SLOs), and incident-response expectations apply?

**Context gate:** If production architecture, critical workflows, or telemetry ownership is unknown, mark a high score as **provisional** until evidence is available.

## 2. Evaluation areas

### 2.1 Logging

**Review question:** Do logs explain significant events, failures, and business state transitions?

Inspect:
- Structured, machine-readable events with consistent field names.
- Appropriate levels (DEBUG, INFO, WARN, ERROR) and useful exception context.
- Service name, environment, operation, result, and safe correlation identifiers.
- Meaningful business events without exposing secrets or unnecessary personal data.
- Sampling, retention, access control, and noise reduction.

**Weak example (Java):**

```java
try {
    allocationService.allocate(order);
} catch (Exception e) {
    log.error("Something failed");
}
```

**More actionable example:**

```java
try {
    allocationService.allocate(order);
    log.info("event=allocation_completed orderId={} outcome=success", order.id());
} catch (AllocationException e) {
    log.error("event=allocation_failed orderId={} reason={}",
            order.id(), e.getReasonCode(), e);
    throw e;
}
```

*Illustrative code: use approved structured logging conventions, safe identifiers, and exception handling. Do not log raw customer details, tokens, or credentials. Avoid logging the same exception repeatedly at multiple layers.*

**Evidence:** Representative production-like log entries, query results, redaction rules, and retention configuration.

### 2.2 Metrics

**Review question:** Can the team quantify system health and business outcomes?

Suggested metric categories:

| Category | Example measures | Why it matters |
| --- | --- | --- |
| Traffic | Request rate, message throughput | Detect unusual load or processing drops |
| Errors | Failed requests, rejected orders, exception rate | Detect impact and trends |
| Latency | Request duration distribution, queue processing delay | Find slow operations and bottlenecks |
| Saturation | CPU, memory, thread/connection pool utilization, queue depth | Identify capacity pressure |
| Business | Orders completed, allocation failures, reconciliation mismatches | Detect failures that technical health alone misses |

**Illustrative Micrometer/Spring-style code:**

```java
Counter allocationFailures = Counter.builder("orders.allocation.failures")
        .description("Failed order allocation attempts")
        .register(meterRegistry);

try {
    allocationService.allocate(order);
} catch (AllocationException e) {
    allocationFailures.increment();
    throw e;
}
```

Avoid high-cardinality metric labels such as raw `orderId`, `userId`, or arbitrary URLs. Put per-request identifiers in traces or protected logs instead.

**Evidence:** Metric definitions, units, dimensions, queries, and observed behavior during a controlled failure.

### 2.3 Distributed tracing

**Review question:** Can engineers follow an operation through service and dependency boundaries?

For example:

```text
Client request
  -> Order API
     -> Inventory service
        -> Database
     -> Payment service
     -> Event publisher
```

A trace should help reveal where time was spent and which dependency or operation failed. For asynchronous flows, verify that context is carried through supported message headers and that traces are linked meaningfully.

Inspect:
- Server and client spans at meaningful boundaries.
- Correct parent-child relationships and trace context propagation.
- Error status and relevant safe attributes.
- Sampling configuration and trace retention.
- Visibility across HTTP, messaging, and scheduled/background work.

**Evidence:** An end-to-end trace for a normal request and a failing request, with timing and service boundaries visible.

### 2.4 Correlation IDs

**Review question:** Can related logs, traces, and events be connected during diagnosis?

Distinguish:

- **Trace ID:** Identifies a distributed trace across instrumented components.
- **Span ID:** Identifies an operation within a trace.
- **Correlation/request ID:** Application-specific identifier useful for grouping related operations, including workflows that may span multiple traces.
- **Business ID:** Order, shipment, or transaction identifier; use only when safe and appropriately access-controlled.

**Illustrative log context:**

```text
service=order-api traceId=abc123 correlationId=req-456 event=order_accepted
service=inventory traceId=abc123 correlationId=req-456 event=allocation_failed
```

*Identifiers are synthetic and abbreviated for illustration.*

Prefer standard propagation mechanisms for tracing. Do not blindly trust externally supplied IDs; validate them and avoid using sensitive identifiers as public correlation tokens.

**Evidence:** A single correlation or trace lookup returns related activity across relevant services.

### 2.5 Alerting

**Review question:** Will meaningful failures reach the right responder promptly?

Inspect:
- Alerts based on customer impact, service-level objectives, or actionable failure conditions.
- Thresholds, evaluation windows, severity, routing, and escalation ownership.
- Noise control, deduplication, suppression, and runbook links.
- Detection of silent failures (e.g., a queue consumer stops processing while HTTP endpoints remain healthy).
- Testing of notification delivery and incident response.

**Weak alert:** Any single error log triggers a page.

**Better design:** An alert reflects sustained critical transaction failures or SLO impact, has a named owner, and links to diagnosis steps. Thresholds must be calibrated to the actual workload; no universal threshold is assumed.

**Evidence:** Alert rules, test notifications, routing configuration, and incident review results.

### 2.6 Dashboards

**Review question:** Can a responder quickly determine what is affected, where, and since when?

A useful service dashboard may include:

- Request volume, errors, latency, and saturation.
- Dependency health and queue backlog.
- Critical business-process completion and failure rates.
- Deployment/version annotations.
- Links from metrics to traces, logs, runbooks, and relevant ownership details.

**Review concern:** A visually impressive dashboard is not useful if it cannot answer a real troubleshooting question or its data is stale/misleading.

**Evidence:** Dashboard walkthrough using a known failure scenario and verification of data freshness.

## 3. Telemetry design across services

A practical diagnostic workflow is:

1. **Detect** abnormal customer or system behavior using metrics and alerts.
2. **Scope** the affected service, business operation, environment, and time window.
3. **Trace** the request or workflow across boundaries.
4. **Investigate** structured logs and dependency evidence.
5. **Recover** using an approved runbook and verify restored behavior with metrics.
6. **Learn** by updating instrumentation, alerts, requirements, or architecture guidance.

For cross-service telemetry, consider vendor-neutral instrumentation such as [OpenTelemetry](https://opentelemetry.io/docs/), which supports traces, metrics, and logs. Context propagation is fundamental to distributed tracing; see [OpenTelemetry context propagation](https://opentelemetry.io/docs/concepts/context-propagation/).

### Cloud/platform context

AWS, Azure, Kubernetes, and managed application platforms may offer telemetry collection, storage, dashboards, or alerting services. The developer and reviewer should still verify:

- What application signals must be instrumented versus what infrastructure metrics are supplied automatically?
- Are traces and correlation context preserved through gateways, functions, queues, and downstream services?
- Are collection, export, retention, and access controls configured for the actual environment?
- Can responders diagnose a business failure even when infrastructure health appears normal?

**Principle:** Platform monitoring does not automatically explain application-specific business failures.

## 4. Review checklist

### Logging and diagnostics
- [ ] Can failures be identified quickly from meaningful logs?
- [ ] Are logs structured, searchable, and consistent?
- [ ] Are exceptions and state transitions recorded at appropriate boundaries?
- [ ] Are secrets and sensitive personal data excluded or appropriately protected?
- [ ] Is log retention and access ownership documented?

### Metrics and tracing
- [ ] Are technical and critical business metrics available?
- [ ] Are metric names, units, and dimensions well defined?
- [ ] Are requests traceable across relevant services and dependencies?
- [ ] Is context propagated through asynchronous boundaries where needed?
- [ ] Can logs and traces be correlated without unsafe high-cardinality metrics?

### Alerting and response
- [ ] Is actionable alerting possible for important failures?
- [ ] Do alerts have owners, severity, and response instructions?
- [ ] Are dashboards useful during an actual troubleshooting scenario?
- [ ] Can a team validate recovery from telemetry?
- [ ] Have representative failure scenarios been exercised?

## 5. Rubric (1–5)

| Score | Assessment | Evidence-oriented interpretation |
| --- | --- | --- |
| **1** | **Black box** | Failures cannot be reliably detected or diagnosed; meaningful telemetry is absent. |
| **2** | **Limited visibility** | Sparse or inconsistent signals; diagnosis depends heavily on guesswork or manual reproduction. |
| **3** | **Logs only** | Basic log-based investigation is possible, but metrics, tracing, alerts, or operational correlation are insufficient. |
| **4** | **Well-observed** | Useful logs, metrics, traces, and actionable alerts cover important workflows and support routine diagnosis. |
| **5** | **Fully observable** | Context-aware, end-to-end telemetry supports detection, root-cause investigation, business impact assessment, recovery validation, and continuous improvement. |

### Scoring guidance

- Score **diagnostic capability demonstrated by evidence**, not the number of monitoring products installed.
- A high score requires coverage of critical business journeys, not only infrastructure dashboards.
- If cross-service tracing is irrelevant to a simple single-process system, assess the equivalent diagnostic need rather than forcing unnecessary tooling.
- Missing production configuration or ownership evidence makes the score provisional.
- Avoid implying that a score of 5 guarantees every unknown failure will be diagnosable.

## 6. Governing Factor I: Quality Economics

> **Key question:** What does observability cost to implement and operate, and what diagnosis or incident costs might it reduce?

Observability requires investment in instrumentation, storage, query processing, alert maintenance, training, and incident response. More telemetry is not automatically better: noisy, duplicated, or high-cardinality signals may raise costs without improving diagnosis.

### Suggested measurements

| Measure | Interpretation |
| --- | --- |
| Instrumentation and review hours | Initial implementation and validation effort |
| Telemetry ingestion/storage cost | Logs, metrics, traces, retention, and queries |
| Alert investigation effort | Time spent triaging actionable and false-positive alerts |
| Time to detect | Time from incident onset to detection |
| Time to diagnose | Time from detection to identifying the likely cause |
| Time to recover | Time to restore acceptable service behavior |
| Incident engineering hours | Response, investigation, remediation, and follow-up effort |
| Recurring incident rate | Repeated failure patterns over comparable periods |
| Business impact | Customer-visible disruption and non-overlapping realized losses |

### Hypothetical comparison, not measured results

- **Project A:** An order allocation issue has only generic error logs. Engineers manually inspect multiple services and struggle to identify the failing dependency.
- **Project B:** Structured events, correlated traces, allocation-failure metrics, and an actionable alert help identify the failing dependency.
- Measure actual time and cost before concluding that Project B delivers net savings. Its telemetry platform and review overhead must be included.

**Suggested accounting:**

`Observability lifecycle cost = Instrumentation + Telemetry operations + Alert maintenance + Incident investigation + Other non-overlapping realized costs`

Avoid double-counting incident labor. Compare comparable workloads, observation periods, and incident severity. The hypothesis that PRFS-MTOD lowers lifecycle costs remains unvalidated without project evidence.

**Economic principle:** Retain the signals that answer important operational questions at a justified cost; tune sampling, cardinality, and retention based on risk and diagnostic value.

## 7. Governing Factor II: Continuous Quality Learning

> **Key question:** What did production telemetry and incidents teach us, and how do we improve future implementations?

### Closed-loop workflow

1. Record the incident, customer impact, timeline, and telemetry available at detection.
2. Identify where diagnosis was slowed by missing logs, metrics, traces, alerts, or business context.
3. Correct the implementation and instrumentation, then verify recovery.
4. Update versioned requirements, architectural guidance, developer specifications, AI prompts, and review checklists.
5. Add an appropriate failure-injection or integration test that verifies the expected telemetry.
6. Track whether similar incidents recur and whether detection/diagnosis effort improves.

### Example: Order allocation delay

**Observation:** Orders remain pending, but service health checks stay green.

**Root-cause learning:** Technical uptime does not prove business-process completion. The system lacked a metric for aged pending orders and a trace link between the order and warehouse allocation steps.

**Suggested improvements:**

- Define a business metric for pending-order age or allocation completion latency.
- Add structured allocation state-transition events and trace context through the relevant workflow.
- Create an actionable alert with an owner and runbook.
- Update requirements and AI generation instructions to include operational acceptance criteria for critical workflows.
- Validate that a controlled delay produces the expected signal and alert.

**Learning principle:** A production incident should improve not only the code but also the specifications and review criteria that shape future code.

## 8. AI-generated code: Observability review

Before code generation, supply non-sensitive context:

- Critical business events and operational failure scenarios.
- Service boundaries, messaging flows, and correlation conventions.
- Approved logging, metrics, tracing, and alerting libraries/platforms.
- Data classification, redaction, retention, and telemetry access rules.
- Expected diagnostic evidence for success, failure, retry, and recovery paths.

After generation, verify that:

- Log statements carry actionable context rather than generic messages.
- Errors are not silently swallowed or logged repeatedly.
- Metrics use bounded dimensions and meaningful units.
- Trace context survives relevant synchronous and asynchronous boundaries.
- Sensitive values are not emitted to telemetry.
- Tests or controlled exercises prove important signals are actually emitted.

### Copy-ready PRFS-MTOD review prompt

> Review this implementation using PRFS-MTOD Observability (O). Determine whether production issues can be detected, traced, diagnosed, and recovery verified. Inspect logging, metrics, distributed tracing, correlation IDs, alerting, and dashboards in the actual business and deployment context. Identify critical workflows and failure modes. For each finding, cite code or configuration evidence, explain the diagnostic gap, recommend the smallest useful improvement, identify an owner, and propose a validation scenario. Assess telemetry privacy, cardinality, retention, and cost. Assign a provisional 1–5 score using the PRFS-MTOD rubric and state missing evidence. Include Quality Economics measures and Continuous Quality Learning updates to requirements, architecture, AI prompts, tests, and runbooks. Do not assume tools are configured or claim telemetry was verified without evidence.

## 9. Review record template

| Field | Record |
| --- | --- |
| Change / PR | Identifier and revision |
| Critical business workflows | Transactions and outcomes requiring visibility |
| Deployment and dependencies | Services, queues, databases, cloud platform |
| Signals | Logs, metrics, traces, correlation conventions |
| Alerting and dashboards | Rules, ownership, runbooks, links |
| Diagnostic evidence | Queries, example traces, controlled-failure results |
| Privacy and retention | Redaction, access, sampling, storage policy |
| Observability score | 1–5, provisional/final, rationale |
| Quality Economics | Instrumentation, platform cost, diagnosis and incident effort |
| Continuous Quality Learning | Incident ID, updated specs/prompts/tests, version |
| Decision | Approve, improve, or track gap with owner |

## 10. References

- [PRFS-MTOD README: Observability (O)](https://github.com/rajsandilya/PRFS-MTOD/blob/main/README.md#observability-o)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)
- [OpenTelemetry context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)

*This document is a proposed expansion of the PRFS-MTOD Observability dimension. Code and scenarios are illustrative and are not claims of an audited production implementation.*
