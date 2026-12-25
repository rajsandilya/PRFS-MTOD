# HOW-TO: Use PRFS-MTOD with IntelliJ IDEA and Junie

*A beginner-friendly, hands-on guide for evaluating human-written or AI-generated Java code using the PRFS-MTOD engineering quality framework.*

## Goal

By the end of this tutorial, you will be able to:

1. Open a Java project in IntelliJ IDEA.
2. Add an existing PRFS-MTOD Markdown prompt file to the project.
3. Ask JetBrains Junie to review code against the eight PRFS-MTOD dimensions.
4. Interpret the findings, verify them, and make controlled improvements.
5. Record Quality Economics and Continuous Quality Learning observations.

> **Important:** PRFS-MTOD is a review framework, not a security scanner or a guarantee of production readiness. An AI review is a starting point; developers remain responsible for correctness, testing, security, and release decisions.

## 1. Prerequisites

- IntelliJ IDEA with Java project support and a configured JDK.
- A Java repository you can safely experiment with (prefer a sample project or a separate Git branch).
- Git, and a working build/test command such as `./mvnw test` or `./gradlew test` if provided by the project.
- Access to JetBrains AI/Junie through an eligible authentication or subscription method.
- Your **existing PRFS-MTOD prompt `.md` file**. This guide calls it `PRFS-MTOD.md`; keep your actual filename if different.

**Official setup reference:** [Junie in JetBrains AI Chat](https://www.jetbrains.com/help/ai-assistant/junie-agent.html).

## 2. Get the PRFS-MTOD prompt file

If you already have the file, skip the download and copy it into your working project.

The PRFS-MTOD repository includes a reusable agent prompt:

- [PRFS-MTOD framework repository](https://github.com/rajsandilya/PRFS-MTOD)
- [PRFS-MTOD agent prompt](https://github.com/rajsandilya/PRFS-MTOD/blob/main/claude/PRFS-MTOD.md)

You can download the Markdown file from GitHub or copy its content into a local file named `PRFS-MTOD.md`.

**Suggested project layout:**

```text
my-java-project/
├── .junie/
│   └── AGENTS.md                 # Short reusable instructions for Junie
├── docs/
│   └── PRFS-MTOD.md              # Your existing detailed review prompt
├── src/
│   ├── main/java/...
│   └── test/java/...
├── pom.xml                       # Or build.gradle / build.gradle.kts
└── README.md
```

This layout is a recommendation, not a required JetBrains directory structure. You can keep the prompt in another location and explicitly reference that path.

## 3. Open the project in IntelliJ IDEA

1. Launch IntelliJ IDEA.
2. Select **Open** and choose the root folder of your Java project.
3. Wait for indexing and dependency import to finish.
4. Check that the correct Project SDK/JDK is configured.
5. Run the project's existing tests before making changes. Record whether they pass.
6. Create a separate Git branch for the exercise:

```bash
git switch -c experiment/prfs-mtod-review
```

If the repository has uncommitted work, save or commit it appropriately before proceeding. Do not allow an agent to overwrite unrelated changes.

## 4. Enable Junie

**Recommended current workflow: AI Chat**

1. Open **Settings > Plugins** in IntelliJ IDEA.
2. Install/enable **AI Assistant** if it is not already available.
3. Open the **AI Chat** tool window.
4. Choose **Junie by JetBrains** from the available coding agents.
5. Follow the sign-in or activation prompts for your supported account/API-key setup.

The standalone Junie plugin/tool window is an alternative. JetBrains recommends selecting Junie from AI Chat; installing the separate Junie plugin is needed only if you want its separate tool window. Interface labels can vary by IDE version.

See [JetBrains Junie IDE plugin documentation](https://junie.jetbrains.com/docs/junie-ide-plugin.html) and [Junie in AI Chat](https://www.jetbrains.com/help/ai-assistant/junie-agent.html).

## 5. Make the existing `.md` prompt available to Junie

There are **two useful approaches**. Start with **Option A** for a one-time trial; use **Option B** when the team wants repeatable project-level guidance.

### Option A: Attach or reference the prompt for one task

1. Open `docs/PRFS-MTOD.md` in IntelliJ IDEA.
2. In Junie's AI Chat, use `@` to attach the Markdown file when available, or include the explicit relative path in your request.
3. Check the chat's context indicator. The currently active file may be included automatically when IDE context is enabled, but other project files are not automatically attached merely because they are open.
4. Tell Junie to read the prompt before reviewing code.

**Starter prompt:**

```text
Read @docs/PRFS-MTOD.md and use it as the review rubric.
Review the OrderService implementation and its tests.
Do not edit any files yet.
First summarize the requirements and architecture context you can verify.
Then identify missing context and select a risk tier. Review affected dimensions; assess all eight for a Full review.
For every finding, cite file/line evidence, impact, and a proposed verification test.
Assign evidence-based 1-5 scores to assessed dimensions; mark others Not assessed and explain uncertainty.
Do not claim that tests were executed unless you actually run them.
```

If the `@` reference does not resolve, select the file using the chat's attachment UI or paste the relative path and explicitly ask Junie to open it. Confirm in its response that it used the intended file.

### Option B: Add persistent Junie instructions

JetBrains documents `AGENTS.md` as an instruction format for coding agents. For Junie, a project-level `.junie/AGENTS.md` is a supported location. Legacy `.junie/guidelines.md` is also supported, but prefer the current instructions format for a new setup.

Create `.junie/AGENTS.md` with this concise wrapper:

```markdown
# Project agent instructions

## Engineering quality review
- Before reviewing or modifying code, read `docs/PRFS-MTOD.md`.
- Use its eight PRFS-MTOD dimensions and scoring rubric.
- Treat Quality Economics and Continuous Quality Learning as governing factors, not extra scores.
- Ask for missing business, deployment, and operational context instead of inventing it.
- Cite exact files and lines for findings. Distinguish confirmed defects from hypotheses.
- Do not edit code until the developer explicitly approves the change.
- Never assume passing tests prove correctness or that code is production-ready.
- Do not log, disclose, or paste secrets or sensitive customer data.
- If tests are run, report the exact command, result, and limitations.

## Project commands
- Discover the actual build and test commands from this repository.
- Do not invent commands or change deployment configuration without approval.
```

**Why a wrapper instead of blindly copying the whole prompt?** It keeps the agent's persistent instructions short and makes the detailed PRFS-MTOD document the single source of truth. Verify that Junie reads both files. Alternatively, adapt the full prompt into the supported instruction file if your team prefers that approach.

Official references: [Junie guidelines and memory](https://junie.jetbrains.com/docs/guidelines-and-memory.html) and [JetBrains agent instructions](https://www.jetbrains.com/help/ai-assistant/configure-agent-behavior.html).

## 5A. Risk-adaptive two-pass workflow

This workflow extends the setup above. Choose review depth based on business and technical risk, then separate requirements-first implementation from the PRFS-MTOD audit.

### 5A.1 Select a review tier

Use `docs/Risk-Classification-and-Escalation.md` before generating or reviewing code.

- **Lightweight:** Focus on affected dimensions for low-risk changes.
- **Standard:** Review relevant dimensions and integration/operational impacts.
- **Full:** Review all eight dimensions for high-risk changes, including critical business rules, security, schema, and architecture.

**A small diff is not necessarily low risk.** Escalate when risk triggers or missing critical context demand it.

### 5A.2 Pass 1, requirements-first implementation

In Junie AI Chat, provide the feature requirements, expected outcomes, existing architecture, and essential security/deployment constraints. Attach relevant files using `@` or the file attachment UI.

```text
Implement [feature] using the current project's conventions.
First identify missing business requirements and acceptance criteria.
Preserve API, event, and data contracts. Include essential security,
reliability, and deployment constraints from the start.
Create meaningful tests with expected outcomes derived from requirements.
Do not perform the full PRFS-MTOD scoring exercise during generation.
Report changed files, assumptions, and actual test results if run.
```

### 5A.3 Pass 2, read-only PRFS-MTOD audit

```text
Read docs/PRFS-MTOD.md and docs/Risk-Classification-and-Escalation.md.
Select and justify the review tier. Use docs/Scoring-Calibration-Guide.md
for evidence anchors. Audit the relevant PRFS-MTOD dimensions; for a
Full review, assess all eight. Cite exact file/line evidence and
verification results. Separate confirmed defects from hypotheses.
Do not edit files yet. Mark unassessed dimensions Not assessed.
Include Quality Economics and Continuous Quality Learning.
```

### 5A.4 Optional Pass 3, approved remediation

```text
Fix only [approved finding ID]. Preserve unrelated behavior and files.
Add an independent regression test, run approved project tests, and
report actual commands and results. Reassess affected dimensions and
propose updates to the PRFS-MTOD prompt or review checklist.
```

Review the diff yourself before accepting. Do not allow the agent to make unapproved production or infrastructure changes.

### 5A.5 Record adoption evidence

Use `docs/Adoption-Evidence-Tracker.md` to capture:

- Review tier, rationale, and dimensions assessed.
- Human and AI review effort.
- Confirmed findings and false positives.
- Tests executed and results.
- Rework and later escaped defects.
- Prompt/rubric improvements and accountable owners.

**Quality Economics:** Compare actual costs and outcomes using comparable changes, without claiming unobserved savings.

**Continuous Quality Learning:** Turn verified review gaps and incidents into versioned changes to requirements, architecture, prompts, tests, and checklists.


---

## 6. First exercise: review code without changing it

Choose a small, familiar Java class, such as `OrderService`, and its tests.

**Prompt 1: Read-only PRFS-MTOD assessment**

```text
Review the selected Java service and related tests using docs/PRFS-MTOD.md.
This is a READ-ONLY review: do not change files or execute destructive commands.

1. Summarize the feature's purpose and assumptions from available evidence.
2. Identify missing business rules, dependencies, and deployment context.
3. Screen all eight dimensions for impact. Evaluate relevant dimensions for Lightweight/Standard reviews, or all eight for Full reviews.
4. Score assessed dimensions from 1 to 5 with evidence; mark others Not assessed.
5. List findings with severity, exact file/line, supporting evidence,
   impact, and a recommended improvement.
6. Separate confirmed findings from concerns needing verification.
7. Prioritize the three most important improvements.
8. Discuss Quality Economics and Continuous Quality Learning.
9. Do not claim tests or scans were run unless you actually ran them.
```

**Expected output:** A structured review with scores for assessed dimensions (all eight for a Full review), evidence-based findings, missing context, and prioritized next steps. If Junie provides vague findings, ask it to point to exact lines and explain a concrete failure scenario.

## 7. Validate the review yourself

For each important finding:

1. Open the cited source file and inspect the lines.
2. Compare the claim with actual requirements and tests.
3. Decide whether the finding is a defect, design trade-off, or unsupported speculation.
4. Ask Junie to propose a test that would distinguish correct from incorrect behavior.
5. Run existing tests and any approved new tests.
6. Record the result; do not treat an AI explanation as execution evidence.

**Prompt 2: Verify one finding**

```text
Focus only on the highest-priority confirmed PRFS-MTOD finding.
Explain the failure scenario and the expected behavior independently
of the current implementation. Propose a minimal regression test.
Do not change production code yet. Tell me what evidence would
confirm or refute the finding.
```

## 8. Approve a minimal improvement

After reviewing the finding, ask for a scoped change.

**Prompt 3: Implement and verify**

```text
Implement only the approved fix for [finding ID].
Preserve existing public APIs and business behavior except for the
specified correction. Add or update focused regression tests.
Do not change unrelated files or infrastructure configuration.
Run the relevant existing test command if the environment allows it.
Report changed files, test command, actual results, remaining risks,
and any PRFS-MTOD score changes supported by evidence.
```

Review the diff in IntelliJ IDEA before accepting changes. If the agent requests terminal, file, or other permissions, inspect the action and approve only what is appropriate. Do not enable unrestricted execution for an unfamiliar repository.

## 9. Example review output template

Ask Junie to use this structure:

| Dimension | Score (1-5) | Evidence | Main risk | Next action |
| --- | --- | --- | --- | --- |
| Functionality | TBD | File/line or test | TBD | TBD |
| Performance | TBD | File/line or metric | TBD | TBD |
| Reliability | TBD | Failure scenario | TBD | TBD |
| Security | TBD | Code/config evidence | TBD | TBD |
| Maintainability | TBD | Code structure | TBD | TBD |
| Testability | TBD | Test evidence | TBD | TBD |
| Observability | TBD | Logs/metrics/traces | TBD | TBD |
| Deployability | TBD | Release/migration evidence | TBD | TBD |

`TBD` means **not yet evaluated**, not a score. Missing evidence should never be silently converted to a passing score.

### Example finding record

```text
Finding ID: PRFS-T-001
Dimension: Testability
Location: src/main/java/.../OrderService.java:line-number
Observation: [Specific behavior and evidence]
Risk: [What could go wrong]
Suggested test: [Independent expected result]
Status: Proposed / Confirmed / Fixed / Accepted risk
Verification: [Command and actual result, if executed]
Owner: [Assigned reviewer/developer]
```

## 10. Apply the two governing factors

### Quality Economics

Record *actual* effort and outcomes, rather than assuming the framework automatically saves money:

- Time spent on initial review and setup.
- Time spent reproducing and fixing findings.
- Test and CI execution effort.
- Rework, regression, and support effort over a comparable observation period.
- Cost of tools, training, and additional review.

**Simple measure:**

```text
Maintenance labor cost = Maintenance hours x Loaded hourly engineering cost
```

Compare similar work before and after adoption, and avoid double-counting incident labor or speculative savings. PRFS-MTOD's long-term cost-benefit hypothesis still needs empirical validation.

### Continuous Quality Learning

When a defect or review gap is confirmed:

1. Record the defect and its business/technical impact.
2. Determine whether requirements, design, implementation guidance, or tests were incomplete.
3. Update the relevant versioned Markdown prompt/specification.
4. Add a regression test or review scenario.
5. Link the change to its Git commit or issue.
6. Observe whether the same class of defect recurs.

**Prompt 4: Close the learning loop**

```text
Based on this verified finding, propose a small revision to
our PRFS-MTOD development instructions and review checklist.
Explain which requirement, architecture assumption, prompt, or test
was missing. Do not edit the prompt file until I approve the revision.
Provide a suggested version note and a regression scenario.
```

## 11. Troubleshooting

| Problem | What to check |
| --- | --- |
| Junie does not appear | IDE/AI Assistant compatibility, plugin activation, account access, available agents |
| Prompt file ignored | Correct relative path, `@` attachment, context indicator, and supported instruction-file location |
| Scores look generic | Require file/line evidence, explicit business context, and uncertainty |
| Junie edits too much | Use read-only review first; constrain files and changes; inspect diff |
| Tests fail unexpectedly | Confirm baseline, JDK, dependency import, environment variables, test fixtures |
| Agent claims success without proof | Request actual commands, exit results, and test output |
| Security/privacy concern | Remove secrets/PII from prompts and review organizational AI data-handling policy |
| Too much guidance | Keep `AGENTS.md` concise and link to the detailed framework document |

## 12. Definition of done for this exercise

- [ ] IntelliJ IDEA opens and builds the selected project.
- [ ] Junie can access the correct PRFS-MTOD `.md` prompt.
- [ ] The initial review is read-only, screens all eight dimensions, and assesses the dimensions required by the selected tier.
- [ ] Findings include evidence and distinguish facts from assumptions.
- [ ] At least one important finding is independently validated.
- [ ] Any approved change has a reviewed diff and appropriate test evidence.
- [ ] Quality Economics observations are recorded without invented savings.
- [ ] Continuous Quality Learning produces a proposed specification or test improvement.
- [ ] No secrets or sensitive data were unnecessarily exposed.

## 13. Next steps for a team

- Commit the reviewed `docs/PRFS-MTOD.md` and `.junie/AGENTS.md` to your repository.
- Agree on ownership and review standards for the prompt.
- Pilot the workflow on a small, noncritical change before wider adoption.
- Keep PRFS-MTOD findings and verified improvements in pull requests.
- Track recurring issues and whether review effort improves outcomes over time.

## References

- [Review Tiers](../../docs/Review-Tiers.md)
- [Risk Classification and Escalation](../../docs/Risk-Classification-and-Escalation.md)
- [Scoring Calibration Guide](../../docs/Scoring-Calibration-Guide.md)
- [Adoption Evidence Tracker](../../docs/Adoption-Evidence-Tracker.md)
- [PRFS-MTOD repository](https://github.com/rajsandilya/PRFS-MTOD)
- [PRFS-MTOD agent prompt](https://github.com/rajsandilya/PRFS-MTOD/blob/main/claude/PRFS-MTOD.md)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)
- [JetBrains: Junie by JetBrains](https://www.jetbrains.com/help/ai-assistant/junie-agent.html)
- [JetBrains: Junie IDE plugin](https://junie.jetbrains.com/docs/junie-ide-plugin.html)
- [JetBrains: Guidelines and memory](https://junie.jetbrains.com/docs/guidelines-and-memory.html)
- [JetBrains: Agent instructions](https://www.jetbrains.com/help/ai-assistant/configure-agent-behavior.html)

---

*This tutorial is a suggested workflow for new developers. IDE menus, account options, and agent behavior may vary by installed version. Review all AI-generated recommendations and changes before use in production.*
