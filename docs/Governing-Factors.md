# PRFS-MTOD: Governing Factors for Quality Economics and Continuous Quality Learning

> **From code quality evaluation to measurable business value and continuous engineering improvement.**

## 1. Purpose and Positioning

PRFS-MTOD evaluates software across eight dimensions, in this order:

1. **Functionality**
2. **Performance**
3. **Reliability**
4. **Security**
5. **Maintainability**
6. **Testability**
7. **Observability**
8. **Deployability**

Two **governing factors** operate across *all eight dimensions* rather than becoming additional dimensions:

- **Quality Economics:** Evaluate the cost and business value of software quality across the development and operational lifecycle.
- **Continuous Quality Learning:** Use reviews, production findings, and measurable outcomes to improve requirements, design guidance, AI prompts, and developer specifications over time.

These factors guide how quality is **measured, learned from, and improved**. They do not replace engineering judgment or guarantee defect-free, production-ready software.

---
![Functionality](./images/Governors.png)
---
## 2. Research Hypothesis

> **My hypothesis is that systematically evaluating code quality across the eight PRFS-MTOD dimensions can reduce downstream maintenance costs, recurring defects, production incidents, and technical debt. The next step is to validate that hypothesis through measurable project data.**

The goal is not only to compare the cost of writing code. It is to understand the **total cost of developing, maintaining, enhancing, and operating** software.

The hypothesis remains **unvalidated** until supported by comparable project data. Additional upfront review costs must be counted alongside any downstream savings.

---

# Governing Factor I: Quality Economics

## 3. Comparing Projects With and Without PRFS-MTOD

A proposed evaluation compares:

- **Project A (Control):** A project that does not adopt PRFS-MTOD.
- **Project B (Adoption):** A comparable project that consistently applies PRFS-MTOD during implementation and review.

| Measurement | Project A: Without PRFS-MTOD | Project B: With PRFS-MTOD |
|---|---|---|
| Initial development cost | Measure | Measure |
| Recurring defects | Measure | Measure |
| Production incidents | Measure | Measure |
| Maintenance engineering hours | Measure | Measure |
| Bug-fix and regression effort | Measure | Measure |
| Enhancement effort | Measure | Measure |
| Technical debt indicators | Measure | Measure |
| Production support cost | Measure | Measure |
| Framework training and review overhead | Not applicable or baseline | Measure |
| Total lifecycle cost | Calculate | Calculate |

### 3.1 Fair Comparison Design

Prefer projects or teams with similar:

- Functional scope and complexity
- Technology stack and architecture
- Team size, skills, and experience
- Delivery frequency and operational load
- Support obligations and observation period

Record the baseline *before* adoption. Where possible, complement project-to-project comparisons with a **before-and-after** comparison on the same project. Account for differences in staffing, incident severity, feature volume, and other changes. A comparison alone does not prove causation.

### 3.2 Cost and Quality Indicators

| Metric | What It Measures |
|---|---|
| Recurring defects per release | Previously addressed defects that reappear |
| Maintenance hours per release | Engineering effort on support and fixes |
| Production incidents per release | Operational disruptions |
| Average bug-fix hours | Effort needed to resolve defects |
| Regression defects | Defects introduced by later changes |
| Enhancement lead time | Time required to deliver new functionality |
| Rework effort | Effort correcting previously delivered work |
| PRFS-MTOD assessment results | Quality findings and scores by dimension |
| Deployment change fail rate | Deployments requiring immediate remediation |
| Deployment rework rate | Unplanned deployments arising from production incidents |
| Failed deployment recovery time | Time to recover from failed deployments |

The last three indicators align with DORA software delivery measurement concepts. Use consistent definitions across both groups. See [DORA software delivery performance metrics](https://dora.dev/guides/dora-metrics/).

## 4. Maintenance and Lifecycle Cost Equations

### Equation 1: Basic Maintenance Cost

$$
\boxed{MC = MH \times EHC}
$$

Where:

- **MC:** Maintenance cost
- **MH:** Engineering hours spent on maintenance
- **EHC:** Average hourly engineering cost

### Equation 2: Total Maintenance Cost

$$
\boxed{TMC = (MH \times EHC) + IC + OC}
$$

Where:

- **TMC:** Total maintenance cost
- **IC:** Incident-related costs **not already included** in engineering labor
- **OC:** Other operational maintenance costs

Avoid double-counting incident response labor already included in `MH`.

### Equation 3: Total Lifecycle Cost

$$
\boxed{TLC = DC + TMC + EC + AC}
$$

Where:

- **TLC:** Total lifecycle cost
- **DC:** Initial development cost
- **EC:** Enhancement cost
- **AC:** Additional adoption or governance cost, including PRFS-MTOD training and review overhead

Use the **same observation period**, accounting rules, and scope for each project. Keep costs mutually exclusive. For longer studies, a discounted cash-flow analysis may be appropriate.

## 5. PRFS-MTOD Quality ROI

### Equation 4: Maintenance-Focused ROI

```math
\boxed{\text{Quality ROI} = \frac{\text{Avoided Maintenance Costs} - \text{Framework Adoption Costs}}{\text{Framework Adoption Costs}} \times 100\%}
```

### Equation 5: Lifecycle-Focused ROI

```math
\boxed{\text{Quality ROI} = \frac{\text{Avoided Lifecycle Costs} - \text{Incremental Adoption Costs}}{\text{Incremental Adoption Costs}} \times 100\%}
```


**Definitions and precautions:**

- **Avoided lifecycle costs** are estimated savings from reduced defects, support, rework, and enhancement effort **before subtracting adoption costs**.
- **Incremental adoption costs** include training, governance, tools, additional reviews, and implementation overhead not already included in avoided costs.
- The denominator must be greater than zero; otherwise, report net benefit rather than an ROI percentage.
- Do not double-count savings or adoption expenses.
- Attribute savings cautiously: differences may reflect factors other than PRFS-MTOD.

### Illustrative Example (Not Observed Results)

If avoided lifecycle costs are **$50,000** and incremental adoption costs are **$20,000**:

$$
\text{Quality ROI} = \frac{50{,}000 - 20{,}000}{20{,}000} \times 100\% = \boxed{150\%}
$$

This is a **hypothetical calculation**, not an actual measured result of PRFS-MTOD.

## 6. Interpreting Quality Economics

Do not assume the PRFS-MTOD project automatically performs better. Adoption can increase early review effort and may or may not reduce later maintenance costs. Compare **net lifecycle cost**, not merely the number of findings or passing tests. Technical debt is not one directly observable number: triangulate code-quality indicators, rework, incident history, and maintenance effort.

---

# Governing Factor II: Continuous Quality Learning

## 7. Production Feedback Must Improve Future Development

A production defect should trigger more than a code patch. It should prompt the question:

> **What did we fail to specify, design, implement, or verify, and how do we prevent this class of defect in future work?**

### Proposed Closed-Loop Workflow

1. Define requirements and architecture.
2. Create versioned implementation prompts or developer specifications.
3. Generate or implement code.
4. Evaluate the result against the eight PRFS-MTOD dimensions.
5. Deploy and observe production behavior.
6. Capture incidents, defects, maintenance effort, and outcomes.
7. Perform root-cause analysis and identify the stage where prevention was possible.
8. Update the relevant requirements, design guidance, prompt, review criteria, or test cases.
9. Revalidate the revised instructions with regression scenarios.
10. Apply the approved revision to future work and measure whether the defect class recurs.

**Principle:** Production learning should improve the *development inputs*, not just the deployed implementation.

### 7.1 Example: Duplicate Order Submission

Suppose an order service passes its initial tests but later mishandles repeated submissions. After fixing the code:

- Record the incident and its impact.
- Determine whether duplicate-handling requirements were absent, the architecture lacked a defined approach, or implementation/tests were incomplete.
- Update the relevant specification and PRFS-MTOD checks.
- Add a regression scenario and independently defined expected behavior.
- Track whether the same class of defect returns.

Do not assume every repeated request must be rejected: the expected behavior depends on the business contract.

## 8. Versioned Prompts and Developer Specifications

### 8.1 Identifier Convention

Proposed format:

```text
PRFS-[PROJECT]-[FEATURE]-[TYPE]-[VERSION]
```

Example:

```text
PRFS-ORD-001-IMP-v1.0
```

- `PRFS`: PRFS-MTOD
- `ORD`: Project identifier
- `001`: Feature identifier
- `IMP`: Implementation instructions
- `v1.0`: Revision number

Suggested types:

| Type | Meaning |
|---|---|
| `REQ` | Requirements |
| `DES` | Design guidance |
| `IMP` | Implementation instructions or AI prompt |
| `REV` | Review instructions |

Keep the feature identity stable and increment the revision when approved content changes. A Git commit reference can capture the exact file state.

### 8.2 Illustrative Revision History

| Version | Change | Reason |
|---|---|---|
| v1.0 | Initial implementation instructions | Original requirements |
| v1.1 | Add duplicate order behavior | Production incident |
| v1.2 | Clarify transaction consistency | Reliability review |
| v1.3 | Add retry and timeout expectations | Production feedback |
| v1.4 | Add structured diagnostic logging | Observability improvement |

These versions are **examples**, not actual project records.

### 8.3 Revision Record Template

| Field | Description |
|---|---|
| Prompt/specification ID | Stable identifier |
| Version | Current approved revision |
| Requirement ID | Linked requirement |
| Architecture reference | Related design |
| Change reason | Why the instruction changed |
| Incident ID | Related production incident, if applicable |
| PRFS-MTOD dimension | Functionality, Performance, Reliability, etc. |
| Updated instructions | Precise new or corrected guidance |
| Validation evidence | Tests, review results, or operational evidence |
| Approval | Responsible reviewer |
| Date | Revision date |
| Git reference | Commit or pull request containing the revision |

Store these records in Git alongside the application or framework documentation so changes are reviewable and traceable.

## 9. Feed Learning Back Into All Three Development Inputs

Software development can be viewed through three questions:

1. **What to build?** Requirements, typically led by Product Management and stakeholders.
2. **How to build?** Architecture and design, typically led by architects and engineering teams.
3. **How well is it built?** Implementation quality, evaluated using PRFS-MTOD.

PRFS-MTOD primarily evaluates implementation quality, but its **Continuous Quality Learning** governing factor must route findings to whichever input needs correction.

| Production Finding | Likely Improvement Target |
|---|---|
| Missing business rule | Requirements |
| Incorrect transaction boundary | Architecture/design |
| Missing null handling | Implementation guidance |
| Slow database queries | Design and/or implementation |
| Missing diagnostic logs | Implementation and observability guidance |
| Incorrect expected test result | Requirements and acceptance criteria |

A prompt revision must not conceal a missing business decision or compensate for an unsound architecture. Route the issue to the accountable owner.

## 10. Measuring Whether Learning Works

| Metric | Question |
|---|---|
| Defect recurrence by category | Did the same class of defect return? |
| Prompt revision effectiveness | Did updated guidance prevent recurrence without regressions? |
| Escaped defects | Which issues reached production? |
| Review finding trends | Are repeated weaknesses decreasing? |
| Maintenance effort trends | Is support effort improving over time? |
| Enhancement lead time | Is future work becoming easier? |
| Regression outcomes | Did a new instruction cause other failures? |

**Suggested evaluation:** Link an incident ID to its corrective prompt/specification version, related regression test, release, and later outcomes. Compare exposure and workload before and after the change. A reduced recurrence rate supports, but does not by itself prove, the revision's effectiveness.

---

# 11. How the Governing Factors Work Together

| Governing Factor | Core Question | Main Evidence |
|---|---|---|
| **Quality Economics** | What does software quality cost or save over time? | Maintenance hours, incidents, rework, lifecycle cost, ROI |
| **Continuous Quality Learning** | What did production teach us, and how did we improve future work? | Incident links, root-cause records, prompt versions, regression results |

Together they form a learning and measurement cycle:

1. **Evaluate quality** against the eight dimensions.
2. **Measure downstream cost and operational outcomes.**
3. **Learn from failures and unexpected results.**
4. **Revise requirements, designs, prompts, and verification guidance.**
5. **Re-evaluate quality and economics in subsequent iterations.**

This is a proposed extension to PRFS-MTOD, not an externally validated industry standard.

## 12. Proposed PRFS-MTOD Positioning Statement

> **PRFS-MTOD: From Code Quality Evaluation to Continuous Quality Improvement**
>
> My hypothesis is that systematically evaluating code quality across the eight PRFS-MTOD dimensions can reduce downstream maintenance costs, recurring defects, production incidents, and technical debt.
>
> This hypothesis can be evaluated by comparing similar projects that adopt PRFS-MTOD with those that do not, measuring development costs, maintenance effort, production defects, rework, and long-term enhancement costs.
>
> Two governing factors operate across all eight dimensions: **Quality Economics**, which measures financial outcomes, and **Continuous Quality Learning**, which turns production experience into improved requirements, architectural guidance, AI prompts, and developer specifications.
>
> By assigning unique identifiers and versions to these development inputs, teams can preserve lessons learned, trace changes to incidents and tests, and assess whether subsequent implementations avoid recurring problems.
>
> The objective is not simply to generate code faster, but to improve software quality continuously and demonstrate its long-term financial value through measurable outcomes.

## 13. Adoption Checklist

### Quality Economics

- [ ] Identify comparable projects or a before/after baseline.
- [ ] Agree on a common observation period and measurement definitions.
- [ ] Record initial development and PRFS-MTOD adoption costs.
- [ ] Track maintenance hours, incidents, rework, and enhancement effort.
- [ ] Calculate total maintenance and lifecycle costs without double-counting.
- [ ] Report ROI with assumptions, uncertainty, and attribution limits.

### Continuous Quality Learning

- [ ] Assign unique IDs and versions to requirements, designs, prompts, and review instructions.
- [ ] Link defects and incidents to root-cause findings.
- [ ] Route findings to the appropriate development input.
- [ ] Add or update acceptance and regression tests.
- [ ] Review and approve instruction revisions.
- [ ] Trace revisions through Git and subsequent releases.
- [ ] Measure recurrence and new regressions after changes.

## References and Context

- [DORA: Software Delivery Performance Metrics](https://dora.dev/guides/dora-metrics/) — delivery throughput and instability measurement.
- [NIST AI Risk Management Framework Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) — iterative governance, measurement, and risk management context.

The PRFS-MTOD governing factors, formulas, workflow, and versioning convention above are **proposals for evaluation and validation**; they are not claims of measured PRFS-MTOD savings or formal endorsement by these sources.

---

> **PRFS-MTOD Principle:** Did we build quality software, what did it cost to maintain, and what did we learn to make the next implementation better?
