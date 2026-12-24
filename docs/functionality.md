# PRFS-MTOD: Functionality Evaluation Framework

> **First priority:** Does the implementation actually solve the intended problem?

Functionality is the first evaluation dimension of PRFS-MTOD. Before examining performance, reliability, security, or maintainability, establish that the code performs the intended business operation correctly. A technically impressive implementation is defective if it produces incorrect business results.

## The Four Fundamental Questions

1. Does the code actually solve the requirement?
2. Are all business rules implemented?
3. Are edge cases handled?
4. Does the output match expectations?

Each question requires evidence, not assumptions.

---
![Functionality](./images/Functionality.png)

---

## 1. Does the Code Actually Solve the Requirement?

### 1.1 Requirements Definition Framework

Before coding or reviewing, use this structured specification:

| Attribute | Description |
|---|---|
| Requirement ID | Unique identifier |
| Business Objective | What problem are we solving? |
| Functional Requirement | What must the application do? |
| Inputs | What information does the application receive? |
| Preconditions | What must be true before execution? |
| Processing Rules | What logic must be applied? |
| Expected Output | What should the application return? |
| Error Conditions | What happens when processing cannot succeed? |
| Acceptance Criteria | How is satisfaction demonstrated? |

**Requirements quality checklist:**

- **Clear:** Can developers understand the meaning?
- **Complete:** Are important scenarios captured?
- **Unambiguous:** Would two developers interpret it the same way?
- **Testable:** Can correctness be demonstrated?
- **Traceable:** Are implementation and tests linked to the requirement?
- **Consistent:** Does it avoid conflicting with other requirements?

An AI agent must flag missing business decisions rather than silently invent them.

### 1.2 Worked Example: Order Discount Calculation

**Requirement ID:** `FUNC-001`

**Business objective:** Calculate the final payment amount after applying an eligible customer discount.

**Inputs:** Original order amount; customer membership status.

**Business rules:**

1. Premium members receive a 10% discount.
2. Standard members receive no discount.
3. Discounts cannot exceed the original order value.
4. Negative order amounts are invalid.
5. Zero-value orders are permitted.

**Expected output:** Final amount after discount, displayed to two decimal places.

| Order Amount | Membership | Expected Output |
|---:|---|---|
| 100.00 | Premium | 90.00 |
| 100.00 | Standard | 100.00 |
| 0.00 | Premium | 0.00 |
| -100.00 | Premium | Validation error |
| 50.00 | Premium | 45.00 |

**Review questions:**

- Is the discount logic correct?
- Are invalid amounts rejected?
- Is membership interpreted correctly?
- Does every acceptance criterion have evidence?
- Were expected results derived independently of the implementation?

**Evaluation rule:** A requirement is satisfied only when behavior is demonstrated against defined acceptance criteria.

---

## 2. Are All Business Rules Implemented?

Business rules govern decisions, restrictions, and policies. The happy path alone does not demonstrate that every business rule has been honored.

### 2.1 Business Rule Verification Framework

For each rule, record its identifier, description, triggering condition, expected behavior, exceptions or conflicts, test reference, and implementation reference.

| Rule ID | Condition | Expected Behavior |
|---|---|---|
| BR-001 | Premium customer | Apply 10% discount |
| BR-002 | Standard customer | No discount |
| BR-003 | Negative amount | Reject transaction |
| BR-004 | Zero amount | Return 0.00 |
| BR-005 | Discount exceeds amount | Prevent negative final total |

**Review questions:**

- Are any rules missing?
- Is the evaluation order correct?
- Are rules mutually exclusive when needed?
- Can rules conflict, and what is the precedence?
- Are constraints enforced and defaults documented?
- Are exceptions handled consistently?

### 2.2 Decision Table

| Premium Member | Valid Amount | Expected Behavior |
|---|---|---|
| Yes | Yes | Apply discount |
| No | Yes | No discount |
| Yes | No | Validation error |
| No | No | Validation error |

**Evaluation rule:** Each applicable rule must be traceable to code and verification evidence.

---

## 3. Are Edge Cases Handled?

Edge cases expose assumptions that may not show up during ordinary execution. The following checklist is a **default candidate catalog**: actual expected behavior must come from the requirements, not from a universal assumption.

### 3.1 Default Edge-Case Catalog

| Category | Example | Expected Behavior to Verify |
|---|---|---|
| Null input | Required object is null | Specified validation response |
| Empty input | Empty collection | Defined empty result or rejection |
| Zero value | Amount = 0 | Per specification |
| Negative value | Amount = -100 | Reject if prohibited |
| Minimum boundary | Lowest permitted value | Accept |
| Below boundary | Just below minimum | Reject |
| Maximum boundary | Highest permitted value | Accept |
| Above boundary | Just above maximum | Reject |
| Duplicate data | Repeated order ID | Defined duplicate-handling policy |
| Invalid format | Malformed value | Specified validation error |
| Missing field | Required field absent | Reject or use documented default |
| Large input | Large collection | Correct results within supported limits |
| Numeric precision | Fractional currency amount | Specified precision and rounding |
| Unexpected state | Invalid workflow transition | Reject transition |
| Conflicting conditions | Two rules apply | Documented precedence |
| Repeated request | Same request submitted twice | Defined repeated-operation behavior |

### 3.2 Boundary Testing Example

For an allowed range of **1 through 100**, test:

| Value | Expected |
|---:|---|
| 0 | Reject |
| 1 | Accept |
| 2 | Accept |
| 99 | Accept |
| 100 | Accept |
| 101 | Reject |

### 3.3 AI-Generated Code: Additional Checks

- Hardcoded inputs or outputs
- Special-case patches that do not generalize
- Wrong assumptions about input structure
- Missed conditional branches
- Inconsistent handling of equivalent inputs
- Workarounds that mask the original defect
- Newly introduced regressions

**Example: modular root-finding defect.** If a function omits `0` even when zero is mathematically a valid root, adding a hardcoded result for one example is not a general fix. Investigate the missing mathematical condition, fix the implementation, and test the reported example alongside related cases. Check both that returned roots are valid and that the returned set is complete under its documented contract.

**Evaluation rule:** Fix the root cause rather than merely passing a known example.

---

## 4. Does the Output Match Expectations?

Code may run without throwing exceptions and yet return an incorrect business result. Compare actual behavior with independently established expectations.

### 4.1 Output Verification Framework

For every acceptance case, capture:

| Attribute | Description |
|---|---|
| Test ID | Unique test identifier |
| Requirement ID | Requirement being verified |
| Input | Data used |
| Expected Output | Independently established correct result |
| Actual Output | Observed result |
| Status | Pass / Fail |
| Evidence | Execution output or review reference |

**Illustrative results:**

| Test ID | Input | Expected | Actual | Result |
|---|---|---|---|---|
| TC-001 | Premium, 100 | 90.00 | 90.00 | Pass |
| TC-002 | Standard, 100 | 100.00 | 100.00 | Pass |
| TC-003 | Premium, 0 | 0.00 | 0.00 | Pass |
| TC-004 | Premium, -100 | Validation error | -90.00 | Fail |

The last case shows why mathematical consistency does not equal business correctness.

### 4.2 Output Validation Dimensions

- **Correctness:** Is the value right?
- **Completeness:** Are all required results returned?
- **Data integrity:** Are values preserved properly?
- **Format:** Is the required response contract respected?
- **Ordering:** Is required ordering maintained?
- **Error behavior:** Is the specified failure response produced?
- **Consistency:** Do equivalent inputs behave consistently?
- **Side effects:** Are database updates, events, and state changes correct?

**Evaluation rule:** Passing tests is evidence, not proof of complete correctness. Expected results must not be inferred solely from the code being assessed.

---

## 5. Functionality Evidence Matrix

| Dimension | Required Evidence | Example Failure |
|---|---|---|
| Requirement correctness | Requirement-to-implementation mapping | Wrong algorithm |
| Business-rule coverage | Rule-to-test mapping | Missing discount restriction |
| Edge-case coverage | Boundary and negative tests | Null crash |
| Output correctness | Expected-vs-actual comparison | Incorrect final amount |

**Evaluation statuses:**

- **PASS:** Required behavior has sufficient supporting evidence.
- **FAIL:** A requirement violation has been demonstrated.
- **INCOMPLETE:** Required verification is missing.
- **BLOCKED:** Requirements or evidence are insufficient to decide.

A missing test does not, by itself, prove that implementation logic is wrong; it means correctness is unverified.

## 6. Severity Guidance

**Critical**
- Core business logic produces materially incorrect results
- Data corruption or loss
- Materially incorrect financial results
- Essential workflow is blocked

**Major**
- Important rule is missing
- Incorrect supported boundary behavior
- Important scenario is unhandled
- Supported workflow is incomplete

**Minor**
- Low-impact functional inconsistency
- Noncritical output formatting issue
- Nonessential behavior deviates from specification

Adjust severity to real business impact, affected scope, and likelihood.

## 7. Standard Functionality Review Report

For every review, report:

1. **Requirement:** Intended behavior.
2. **Implementation assessment:** Whether the root requirement is addressed.
3. **Business rule coverage:** Satisfied, missing, and unverified rules.
4. **Edge case assessment:** Relevant scenarios and observed results.
5. **Output verification:** Expected-versus-actual comparison.
6. **Findings:** Defects with evidence.
7. **Severity:** Critical, Major, or Minor as appropriate.
8. **Recommendation:** Specific corrective action.
9. **Final status:** PASS / FAIL / INCOMPLETE / BLOCKED.

## 8. Instructions for AI Coding Agents

### Before Code Generation

1. Identify the intended requirement.
2. Extract applicable business rules.
3. Flag ambiguous or missing decisions.
4. Define acceptance criteria.
5. Identify relevant edge cases.
6. Establish expected outputs independently of the code.
7. Ask for confirmation where business assumptions are unresolved.

### During Code Generation

1. Map generated logic to requirements.
2. Implement all confirmed applicable business rules.
3. Handle input and boundary conditions.
4. Preserve output contracts.
5. Avoid special-case fixes that fail to address the underlying requirement.

### During Code Review

1. Compare implementation with requirement.
2. Verify business rule coverage.
3. Run representative edge-case tests.
4. Compare actual and expected outputs.
5. Evaluate regression tests.
6. Report supported findings and severity.

> **Agent guardrail:** Never declare success merely because code compiles or existing tests pass.

## 9. Functionality Exit Criteria

- [ ] Requirements are understood and documented.
- [ ] Important ambiguities are resolved.
- [ ] Applicable business rules are implemented.
- [ ] Relevant edge cases are evaluated.
- [ ] Expected outputs are independently established.
- [ ] Actual outputs are compared with expectations.
- [ ] Regression tests are reviewed.
- [ ] No unresolved critical functionality defects remain.
- [ ] Remaining risks or verification gaps are documented.

---

## 10. PRFS-MTOD Functional Contract

To use Functionality **before generation** and **after generation**, maintain five artifacts:

| Artifact | Purpose |
|---|---|
| Requirement Contract | Defines intended behavior, inputs, constraints, and outputs |
| Business Rule Matrix | Captures all applicable conditions and actions |
| Edge Case Catalog | Captures default and domain-specific scenarios |
| Expected Output Matrix | Records correct outcomes independently |
| Traceability Matrix | Links requirements, code, tests, and evidence |

**Before generation:** Is the functional contract complete enough to implement without guessing?

**After generation:** Does the implementation satisfy the contract with evidence?

Keep Functionality focused on **what the software must do**. The later Testability section evaluates **how effectively that behavior can be tested**.

## 11. Functionality Scoring Rubric (1–5)

Use this score **alongside** the PASS / FAIL / INCOMPLETE / BLOCKED status. Score only when sufficient evidence exists; otherwise mark the score **Not assessed**.

| Score | Assessment | Evidence / Interpretation |
|---|---|---|
| **1** | Severely incorrect | Core requirement not met; wrong business outcomes, data loss or major functional defects. |
| **2** | Significant functionality gaps | Important business rules or common use cases fail; major edge cases unresolved. |
| **3** | Acceptable | Main requirements and business rules work; some noncritical gaps or unverified edge cases remain. |
| **4** | Functionally complete | All documented requirements and applicable business rules pass; relevant edge cases and expected outputs verified. |
| **5** | Thoroughly validated | Level 4 plus strong independent output verification, regression coverage, traceability, and evidence demonstrating correctness beyond only known examples. |

**Scoring guidance:**
- Score against the approved Functional Contract, not against test pass rates alone.
- Do not award 4 or 5 with unverified material requirements or unresolved significant defects.
- A critical functionality defect normally warrants a score of 1 regardless of other successes.
- Document the supporting tests, observed behavior, and remaining uncertainty.

> **Note:** The performance-oriented rubric ("Severe performance issues" through "Optimized and scalable") belongs in the separate **Performance** page. The scale above applies the same 1–5 format to **Functionality**.

## 12. Governing Factors

**Quality Economics:** Compare the costs of implementing and validating business requirements against the costs of functional defects, rework, customer impact, and production incidents. Evaluate whether upfront investment in functional correctness reduces long-term maintenance costs.

**Continuous Quality Learning:** Link production functional defects to versioned business requirements, acceptance criteria, AI prompts, and regression tests. Use root-cause analysis to identify missing or misunderstood business rules and improve future implementations.

---

## References

- [ISO/IEC/IEEE 29148:2018, Requirements Engineering](https://standards.ieee.org/content/ieee-standards/en/standard/29148-2018.html)
- [ISTQB Foundation Level: Black-Box Test Techniques](https://astqb.org/4-2-black-box-test-techniques/)

---

> **PRFS-MTOD Principle:** Correctness comes before optimization. A fast, secure, maintainable implementation that solves the wrong problem is still the wrong implementation.
