# PRFS-MTOD: Potential Challenges and Areas to Watch

> **Purpose:** Identify practical adoption risks in PRFS-MTOD and propose ways to keep the framework rigorous, lightweight, measurable, and useful for both human-written and AI-generated code.

## Executive summary

PRFS-MTOD provides eight quality dimensions: **Performance, Reliability, Functionality, Security, Maintainability, Testability, Observability, and Deployability**. It also includes two governing factors: **Quality Economics** and **Continuous Quality Learning**.

A framework can be comprehensive without requiring every pull request to undergo the same depth of review. Three important challenges deserve explicit attention:

1. **PR review fatigue:** Applying eight detailed 1–5 scores to every minor change can slow delivery and encourage checkbox behavior.
2. **Prompt context bloat:** Including the entire framework in every generation prompt can compete with the business requirements that must drive the implementation.
3. **Subjectivity in scoring:** A 1–5 scale without shared examples, evidence standards, and context-specific criteria may produce inconsistent ratings.

These are **adoption risks and design hypotheses**, not measured defects in PRFS-MTOD. The recommendations below are proposed refinements to test with real teams.

**Central recommendation:** Keep all eight dimensions as a consistent quality model, but adapt *review depth, prompt content, and scoring evidence* to the risk of the change.

---

## 1. Challenge: PR review fatigue

### The concern

A full eight-dimension review may be appropriate for a new service, major feature, security-sensitive change, or architectural redesign. Requiring the same report for a typo, isolated bug fix, or low-risk refactor can create unnecessary work.

Potential consequences:

- Longer review turnaround and slower feedback.
- Reviewers assigning scores mechanically rather than examining actual risks.
- Developers viewing the framework as bureaucracy instead of engineering guidance.
- Important findings becoming harder to distinguish from routine observations.
- Pressure to skip the framework entirely.

### Proposed solution: Risk-based review tiers

| Tier | Typical change | Review expectation | Scoring |
| --- | --- | --- | --- |
| **Tier 1: Lightweight** | Documentation, small localized refactor, low-risk bug fix | Brief change intent, focused risk checks, relevant tests | Score only materially affected dimensions; mark others **Not assessed** |
| **Tier 2: Standard** | Routine feature, API adjustment, nontrivial bug fix | Focused review of affected dimensions plus dependency/production implications | Score relevant dimensions with evidence; identify unassessed areas |
| **Tier 3: Full** | New service, major architecture, sensitive data, high-impact migration, major integration | Full eight-dimension review with architecture, testing, operational, and release evidence | Score all eight where evidence exists; otherwise explicitly mark incomplete |

**Important:** A small diff is not necessarily low risk. A one-line authorization change, financial calculation, schema deletion, or production configuration change may require a full or specialized review.

### Suggested risk triggers

Escalate the tier when the change:

- Alters authentication, authorization, encryption, or sensitive-data handling.
- Changes a critical business rule or financial outcome.
- Modifies database schemas, events, API contracts, or backward compatibility.
- Introduces concurrency, retries, transactions, or distributed failure behavior.
- Changes deployment configuration, cloud permissions, or operational recovery.
- Affects a high-volume or customer-critical path.
- Has limited tests, unclear requirements, or substantial unknowns.

### Lightweight review template

```markdown
## PRFS-MTOD Lightweight Review

Change: [Summary]
Risk tier: 1 - Lightweight
Reason: [Why this is low risk]

Affected dimensions:
- [Dimension]: [Evidence / finding / score if justified]
- [Dimension]: [Evidence / finding / score if justified]

Other dimensions: Not assessed (no material impact identified)
Tests and verification: [Actual results]
Unresolved risks: [None identified / list]
Decision: [Approve / Changes requested / Escalate]
```

### Safeguard

**Not assessed is not equivalent to 5/5.** Do not present a partial review as a complete 40-point assessment. If critical information is missing, escalate instead of inventing scores.

---

## 2. Challenge: Prompt context bloat

### The concern

A large AI prompt containing eight dimensions, many checklists, scoring instructions, and operational considerations may distract from complex business requirements. The concern is especially relevant when the model must first understand unfamiliar domain logic.

Possible symptoms:

- Generic quality commentary instead of accurate business logic.
- Important edge cases omitted despite a lengthy checklist.
- Repeated or contradictory recommendations.
- Excessive token usage and review latency.
- Overengineering prompted by irrelevant dimensions.

This is a plausible workflow risk; its magnitude should be evaluated experimentally rather than assumed for every model or task.

### Proposed solution: Two-pass workflow

#### Pass 1: Requirements-first implementation

Focus on:

- Business intent and acceptance criteria.
- Input/output contracts and edge cases.
- Existing architecture and repository conventions.
- Minimal correct implementation and meaningful tests.

**Suggested prompt:**

```text
Implement the following requirement using the existing project conventions.
Prioritize correct business behavior, edge cases, and independently defined
acceptance tests. Preserve existing contracts. Identify missing requirements
before coding. Do not perform a full PRFS-MTOD scoring exercise yet.

Requirement: [Insert requirement]
Relevant files: [Insert paths]
Constraints: [Insert architectural and deployment constraints]
```

#### Pass 2: PRFS-MTOD audit

After the implementation exists, assess the code and relevant context against the eight dimensions. Apply deeper checks only where the risk warrants them.

**Suggested prompt:**

```text
Review the implementation using PRFS-MTOD.

First verify requirement alignment and identify assumptions.
Then assess all eight dimensions at a depth appropriate to the change risk.
Provide evidence-based findings, scores only where justified, and
specific verification tests. Separate confirmed defects from hypotheses.
Do not edit code yet.

Also assess Quality Economics and Continuous Quality Learning.
```

#### Optional Pass 3: Targeted remediation

Request one approved fix at a time, validate it, and rerun the relevant dimensions. Do not automatically refactor every low-scoring area.

### When a two-pass workflow is not enough

Security-sensitive or architecture-defining constraints must be included **before** code generation. The first pass should not ignore nonfunctional requirements that determine the design.

**Better principle:** Separate *essential upfront constraints* from *comprehensive downstream auditing*. Do not postpone requirements that would make a generated design fundamentally unsafe or incompatible.

### Prompt modularity

Maintain a concise core prompt and separate dimension-specific reference files:

```text
PRFS-MTOD/
  README.md
  docs/
    functionality.md
    performance.md
    reliability.md
    security.md
    maintainability.md
    testability.md
    observability.md
    deployability.md
    Governing-Factors.md
  intellij/
    junie/
      HOW-TO.md
```

An AI coding agent can be directed to read the relevant dimension files rather than receiving every detail in every request. Verify that the selected files were actually read; file references alone do not prove comprehension.

### Measure whether modular prompts help

Compare, on the **same set of tasks**, a full single-pass prompt with a two-pass/modular workflow. Record:

- Requirement defects found by independent tests.
- Relevant findings confirmed by engineers.
- False-positive review findings.
- Tokens or usage cost and elapsed time.
- Human correction effort.
- Rework after initial generation.

Do not conclude that one workflow is superior without comparable results.

---

## 3. Challenge: Subjectivity in 1–5 scoring

### The concern

Labels such as “acceptable,” “well-structured,” or “production-ready” are useful but may mean different things to different reviewers. The same change may receive different scores from engineers or repeated AI evaluations.

### Proposed solution: Evidence-anchored scoring

Retain the 1–5 rubric but require:

1. **A defined context:** service criticality, architecture, expected traffic, deployment platform, and business requirements.
2. **A shared interpretation:** concrete examples of scores 1, 3, and 5, with distinctions between 3 and 4.
3. **Observable evidence:** tests, code references, traces, performance measurements, configuration, or deployment results.
4. **Confidence and gaps:** distinguish verified findings from inferred risks.
5. **Calibration:** periodic joint scoring by multiple reviewers using the same example changes.

### Example: Performance scoring calibration

| Score | Suggested interpretation |
| --- | --- |
| **1** | Demonstrated severe performance defect against an agreed workload or requirement |
| **2** | Material bottleneck or scalability concern with credible evidence |
| **3** | Meets documented baseline workload targets, but notable risks or limited headroom remain |
| **4** | Meets agreed performance objectives with representative load evidence and reasonable scalability headroom |
| **5** | Efficient and scalable under the defined workload, with validated capacity assumptions, regression checks, and operational evidence |

**Do not adopt a universal p99 latency number.** For example, a 200 ms target could be appropriate for one API and inappropriate for a batch job. Targets should be set by workload owners based on user needs and system constraints.

### Example: Testability calibration

- **3:** Critical logic is testable, but integration or failure-path evidence is incomplete.
- **4:** Relevant unit, integration, and contract tests reliably verify the important behaviors and boundaries.
- **5:** The design makes critical behavior controllable and observable, tests detect meaningful defects, and test reliability is demonstrated over time.

Coverage percentage may be a supporting indicator, but **coverage alone is not proof of correct assertions**. Teams may define local coverage policies without treating them as universal quality thresholds.

### Reviewer calibration exercise

1. Select a small, representative set of previously reviewed changes.
2. Have two engineers independently score them with the same context and evidence.
3. Record differences by dimension and the rationale for each.
4. Agree on examples and decision rules for recurring disagreements.
5. Update the rubric and version it.
6. Repeat periodically, including AI-generated assessments if those are used.

A practical consistency measure is the proportion of dimensions where reviewers differ by more than one point. Treat it as a team diagnostic, not a universal pass/fail benchmark.

### AI-specific safeguard

Do not average repeated LLM scores and treat the result as objective truth. Require supporting evidence and human validation, especially for critical risks. A model's confidence statement is not a substitute for test or production evidence.

---

## 4. Additional areas to watch

### 4.1 Score gaming

**Risk:** Teams optimize for higher scores rather than better outcomes.

**Mitigation:** Keep scores explanatory, not competitive. Track escaped defects, rework, and operational outcomes. Avoid using a single aggregate score as an individual performance measure.

### 4.2 False precision in the overall 40-point score

**Risk:** An overall score can hide a critical security or functionality failure.

**Mitigation:** Use dimension scores and explicit release blockers. Do not allow a high total to offset an unresolved critical vulnerability. Show incomplete reviews as incomplete.

### 4.3 Cross-dimension overlap

**Risk:** A single issue is penalized repeatedly without clarifying its distinct impacts.

**Mitigation:** Assign a primary dimension, note secondary effects, and explain the relationship. For example, a missing timeout may be primarily Reliability and secondarily Performance.

### 4.4 Adoption and training cost

**Risk:** A sophisticated framework requires onboarding and ongoing rubric maintenance.

**Mitigation:** Provide examples, templates, IDE instructions, and a staged pilot. Include training and governance overhead in Quality Economics.

### 4.5 Framework drift

**Risk:** README, IDE prompts, dimension pages, and review templates evolve inconsistently.

**Mitigation:** Maintain one versioned source of truth, linked supporting pages, change history, and a compatibility checklist for prompt updates.

### 4.6 Review evidence and confidentiality

**Risk:** AI-assisted reviews may expose sensitive code or provide unsupported claims about test execution.

**Mitigation:** Follow organizational data-handling policies, restrict secrets and sensitive data, and require actual commands/results for any claimed verification.

---

## 5. How the governing factors address these challenges

### Quality Economics

**Question:** Does the review depth deliver enough value to justify its cost?

Suggested comparison:

| Measure | Lightweight review | Full review |
| --- | --- | --- |
| Review time | Measure | Measure |
| AI usage/tooling cost | Measure | Measure |
| Confirmed critical findings | Measure | Measure |
| Rework and regression effort | Measure | Measure |
| Escaped defects and incident impact | Measure | Measure |
| Maintenance/support hours | Measure | Measure |

Compare changes with similar risk, complexity, and observation periods. A full review may be worthwhile for high-impact changes even when it costs more upfront. A lightweight review may be more economical for genuinely low-risk work.

**Hypothesis to validate:** Risk-based review tiers can reduce review overhead without increasing unacceptable escaped defects. This is a proposed research question, not a proven PRFS-MTOD result.

### Continuous Quality Learning

**Question:** What did actual reviews and production outcomes teach us about our review process?

1. Capture review effort, findings, missed defects, and disagreements.
2. Identify whether the tier, prompt structure, or rubric caused the gap.
3. Update risk triggers, dimension guidance, examples, or AI prompts.
4. Version the updated guidance and link it to evidence.
5. Reassess subsequent changes and measure recurrence.

**Example:** A one-line access-control change was incorrectly classified as lightweight and introduced a security defect. The lesson is not to require a full review for every one-line change. It is to add **authorization changes** as an explicit escalation trigger.

---

## 6. Recommended adoption plan

### Phase 1: Define the pilot

- Choose one or two teams or repositories.
- Agree on tier selection and escalation criteria.
- Define evidence expectations and a small set of calibration examples.
- Establish baseline review time, defect/rework indicators, and AI usage costs.

### Phase 2: Trial the workflows

- Use lightweight reviews for low-risk changes.
- Use full reviews for high-impact changes.
- Compare single-pass and two-pass AI prompts on similar tasks.
- Record score disagreements and confirmed findings.

### Phase 3: Review outcomes

- Check whether review turnaround improved.
- Examine escaped defects and high-severity findings.
- Compare costs and rework with the baseline.
- Identify score categories requiring better anchors.

### Phase 4: Improve the framework

- Update the tier-selection guide.
- Add stack-specific scoring examples.
- Refine modular AI prompts.
- Version the changes and document the rationale.
- Repeat measurement in later releases.

---

## 7. Copy-ready PR review decision template

```markdown
## PRFS-MTOD Review Decision

PR / Change ID:
Reviewer:
Review tier: Lightweight / Standard / Full
Tier rationale:
Escalation triggers checked:

### Scope and evidence
- Business requirement:
- Components affected:
- Tests executed and results:
- Deployment / operational context:

### Dimension assessment
| Dimension | Score or Not assessed | Evidence | Risk |
| --- | --- | --- | --- |
| Performance | | | |
| Reliability | | | |
| Functionality | | | |
| Security | | | |
| Maintainability | | | |
| Testability | | | |
| Observability | | | |
| Deployability | | | |

### Findings and decision
- Critical blockers:
- High-priority changes:
- Accepted risks and owners:
- Decision: Approve / Changes requested / Escalate

### Quality Economics
- Review effort:
- Expected trade-offs:
- Actual rework/incident evidence:

### Continuous Quality Learning
- What should change in requirements, prompts, rubrics, or tests?
- Owner and validation plan:
```

---

## 8. Proposed framework policy

> **PRFS-MTOD should be comprehensive in scope, but proportional in application.** All eight dimensions remain available as a common quality language. The depth of assessment, number of scores, and amount of AI prompt context should be determined by the change's business and technical risk. Scores must be evidence-based, and governing factors should continuously test whether the process improves outcomes at a reasonable lifecycle cost.

### Suggested next documentation changes

1. Add a **Review Tiers** section to the main README.
2. Add a **Risk Classification and Escalation** checklist.
3. Introduce a **Scoring Calibration Guide** with stack-specific examples.
4. Add **two-pass AI workflow** guidance to the IntelliJ/Junie HOW-TO and agent prompt.
5. Track **Quality Economics** and **Continuous Quality Learning** evidence during adoption.

## References

- [PRFS-MTOD repository](https://github.com/rajsandilya/PRFS-MTOD)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)
- [Google Engineering Practices: Small changes](https://google.github.io/eng-practices/review/developer/small-cls.html)
- [Google Engineering Practices: Code review standard](https://google.github.io/eng-practices/review/reviewer/standard.html)
- [NIST AI RMF Playbook: Measurement](https://airc.nist.gov/airmf-resources/playbook/measure/)
- [DORA software delivery performance metrics](https://dora.dev/guides/dora-metrics/)

*Status: Proposed guidance for PRFS-MTOD adoption. The risks and mitigations in this document should be validated through pilot data and team feedback before becoming mandatory policy.*
