# PRFS-MTOD Scoring Calibration Guide

> **Goal:** Make 1–5 scores more consistent across engineers, codebases, and AI-assisted reviews.

## Calibration rules

1. Define the system context: language, framework, workload, business criticality, deployment model, and known constraints.
2. Use the original dimension rubrics as the baseline; add **local evidence anchors**, not universal numerical thresholds.
3. For every score, cite code, tests, measurements, configurations, or verified operational outcomes.
4. Mark **Not assessed** when evidence is missing. Do not assign 3 merely because a dimension was not reviewed.
5. Separate a confirmed defect from a plausible risk and record confidence.
6. Do not let a high total score cancel a critical Functionality, Security, Reliability, or Deployability blocker.

## Generic evidence anchors

| Score | Interpretation |
| --- | --- |
| **1** | Severe demonstrated failure or fundamental inability to meet the dimension |
| **2** | Material deficiency, high risk, or substantial work needed |
| **3** | Basic expectations met for the defined context, with meaningful gaps or limited evidence |
| **4** | Requirements met with strong verification and manageable residual risks |
| **5** | Context-aware, well-evidenced design with sustained verification and improvement practices |

**Note:** The exact assessment labels in each PRFS-MTOD dimension take precedence over this generic explanation.

## Stack-specific examples (illustrative, not universal thresholds)

### Java / Spring Boot REST API

| Dimension | Example score 3 | Example score 4 | Example score 5 |
| --- | --- | --- | --- |
| Functionality | Common paths work; some boundaries unverified | Business rules and edge cases validated against acceptance criteria | Critical rules independently verified, including failure and regression scenarios |
| Performance | Baseline workload works; limited load evidence | Agreed latency and throughput objectives met under representative load | Capacity headroom, bottlenecks, and regression controls validated for the workload |
| Reliability | Common downstream failures handled | Timeouts, bounded retries, idempotency and recovery validated where needed | Failure scenarios and operational recovery repeatedly exercised |
| Security | Basic controls present; evidence gaps | Authentication, object authorization, input handling and secrets verified | Threat-informed controls and detection validated across actual deployment boundaries |
| Maintainability | Understandable but some coupling or duplication | Clear responsibilities and change boundaries | Realistic change scenarios remain localized and easy to validate |
| Testability | Unit tests for main rules | Meaningful unit, integration and contract evidence | Strong deterministic tests detect realistic behavioral regressions |
| Observability | Useful logs but incomplete signals | Relevant logs, metrics, traces and alerts verified | Critical business journeys diagnosable end-to-end with response learning |
| Deployability | Can release with manual precautions | Compatibility, staged rollout and recovery verified | Automated gates, data-safe evolution and rehearsed recovery demonstrated |

### Event-driven order processing

- **Functionality 3 vs. 4:** Score 4 requires verified business outcomes for duplicate, reordered, or invalid events where the contract demands them.
- **Reliability 3 vs. 4:** Score 4 needs evidence for retry bounds, poison-message handling, idempotency, and recovery appropriate to the message broker.
- **Observability 3 vs. 4:** Score 4 requires trace/correlation evidence across producer, broker, consumer, and business outcome, not just consumer logs.
- **Deployability 3 vs. 4:** Score 4 needs compatibility tests for old/new event consumers and a data-safe recovery path.

### Cloud-hosted service (AWS / Azure)

- **Security 3 vs. 4:** Verify actual IAM/identity, network, secret, encryption, and application authorization controls, not simply the provider's availability of services.
- **Deployability 3 vs. 4:** Verify the chosen service's rollout and recovery process, including persistent state. A cloud deployment feature alone is not proof of safe rollback.
- **Observability 3 vs. 4:** Verify that platform telemetry includes application-specific business failures and actionable alerts.

## Metrics: define locally, never invent thresholds

A p99 latency target, test coverage threshold, or error budget should be tied to actual workload requirements and team policy. For example, a service may define a p99 objective in an SLO, while a batch job may instead define completion deadlines. Do not apply one arbitrary threshold to both.

## Calibration exercise

1. Select representative PRs and freeze the available evidence.
2. Have two engineers score independently.
3. Compare scores and explain differences greater than one point.
4. Agree on concrete examples and update this guide.
5. Re-score the same examples with the revised guide.
6. Include AI-generated reviews as an additional comparison, not as the authority.

### Record template

```markdown
Dimension:
Workload / stack:
Requirement or objective:
Score:
Evidence:
Known gaps:
Reviewer confidence:
Disagreement and resolution:
Calibration example version:
```

## Governing factors

- **Quality Economics:** Track calibration time, review rework, false positives, and defect outcomes. Avoid precision that costs more than it helps.
- **Continuous Quality Learning:** Version score anchors when real incidents or review disagreements expose missing criteria.
