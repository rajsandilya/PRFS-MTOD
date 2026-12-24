# Testability (T) | PRFS-MTOD

> **Key question:** Can we confidently verify the solution?

Testability evaluates whether software behavior can be observed, controlled, and verified reliably, at an appropriate cost, across relevant business scenarios and integration boundaries.

**Core principle:** Passing tests and high code coverage do not, by themselves, establish correctness. Tests must detect meaningful deviations from independently defined expectations.

---
![Functionality](./images/Testability-dim.png)
---

## 1. Establish context before scoring

Reviewers should understand:

- **Business criticality:** What outcomes must never be wrong (e.g., order totals, payments, allocation, authorization)?
- **System boundaries:** Which behavior is local, and which depends on databases, queues, APIs, or cloud services?
- **Failure scenarios:** What happens with invalid inputs, timeouts, duplicate requests, and partial failures?
- **Environment:** What can be reproduced locally or in CI, and what requires a controlled integration environment?
- **Contracts:** Which APIs, events, schemas, and backward-compatibility promises must be preserved?
- **Evidence:** Which tests have actually run, what they assert, and which critical risks remain unverified?

A high testability score should reflect the ability to verify important behavior, not simply the presence of a test folder.

## 2. Evaluation areas

### 2.1 Unit testing

**Question:** Can individual rules be checked quickly and precisely?

Inspect:
- Tests specify expected results for normal, boundary, invalid, and exceptional cases.
- Assertions verify outcomes rather than merely checking that no exception occurred.
- Tests are focused, readable, independent, and fast.
- Expected values come from requirements or independently calculated examples, not the implementation being tested.

**Illustrative Java/JUnit 5 example:**

```java
class DiscountPolicy {
    BigDecimal apply(BigDecimal subtotal) {
        if (subtotal.compareTo(new BigDecimal("100.00")) >= 0) {
            return subtotal.multiply(new BigDecimal("0.90"));
        }
        return subtotal;
    }
}

class DiscountPolicyTest {
    private final DiscountPolicy policy = new DiscountPolicy();

    @Test
    void appliesTenPercentDiscountAtThreshold() {
        assertEquals(new BigDecimal("90.0000"),
                policy.apply(new BigDecimal("100.00")));
    }

    @Test
    void doesNotDiscountBelowThreshold() {
        assertEquals(new BigDecimal("99.99"),
                policy.apply(new BigDecimal("99.99")));
    }
}
```

*The discount rule is hypothetical. Real financial calculations should define rounding, currency, and scale expectations explicitly.*

**Review concern:** A test that repeats the production algorithm may reproduce the same defect and provide false confidence.

### 2.2 Integration testing

**Question:** Do components work correctly when real boundaries interact?

Inspect:
- Database mappings, constraints, transactions, and rollback behavior.
- API request/response mapping and authentication/authorization integration where applicable.
- Messaging serialization, delivery handling, and persistence boundaries.
- Environment configuration and repeatable setup/teardown.
- Test doubles are not used where the real integration behavior is the subject of the test.

**Illustrative Spring Boot integration test sketch:**

```java
@SpringBootTest
@Transactional
class OrderRepositoryIntegrationTest {
    @Autowired OrderRepository repository;

    @Test
    void persistsAndRetrievesOrder() {
        Order saved = repository.save(new Order("ORD-100", "NEW"));
        Order loaded = repository.findById(saved.getId()).orElseThrow();
        assertEquals("NEW", loaded.getStatus());
    }
}
```

*Adapt entity constructors and repository types to the actual project. For a stronger persistence test, flush and clear the persistence context before re-reading, when applicable.*

**Review concern:** In-memory databases or mocks may not reproduce production-specific constraints, transaction semantics, or SQL behavior.

### 2.3 Contract testing

**Question:** Can producers and consumers evolve without silently breaking one another?

Inspect:
- API status codes, required/optional fields, types, validation, and error contracts.
- Event names, payload schemas, versions, and compatibility rules.
- Consumer expectations are represented in tests and verified against the provider.
- Breaking changes have an explicit migration/versioning strategy.

**Illustrative contract expectation:**

```json
{
  "orderId": "ORD-100",
  "status": "CONFIRMED",
  "total": 125.50
}
```

A consumer contract might require `orderId` and `status`, while allowing additive optional fields. Whether field removal, null values, or new enum values are compatible must be decided by the actual contract, not assumed.

**Review concern:** A unit test of a controller alone does not prove that an external consumer can process its response.

### 2.4 Dependency isolation

**Question:** Can business behavior be tested without uncontrolled external systems?

**Hard to isolate:**

```java
class OrderService {
    private final PaymentGateway gateway = new LivePaymentGateway();

    boolean checkout(Order order) {
        return gateway.charge(order.total());
    }
}
```

**Testable boundary:**

```java
interface PaymentGateway {
    boolean charge(BigDecimal amount);
}

class OrderService {
    private final PaymentGateway gateway;

    OrderService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    boolean checkout(Order order) {
        return gateway.charge(order.total());
    }
}

class OrderServiceTest {
    @Test
    void reportsDeclinedPayment() {
        PaymentGateway declined = amount -> false;
        OrderService service = new OrderService(declined);
        assertFalse(service.checkout(new Order(new BigDecimal("25.00"))));
    }
}
```

*Illustrative types are simplified; the gateway must be a functional interface for the lambda example.*

**Review concern:** Mocks can isolate a dependency, but excessive mocking of internal implementation details creates brittle tests. Prefer fakes or real integrations when they better verify the behavior at risk.

### 2.5 Deterministic behavior

**Question:** Does the same test setup reliably produce the same expected outcome?

Common sources of nondeterminism:
- Current time and time zones.
- Randomness and generated identifiers.
- Thread scheduling, races, and asynchronous completion.
- Shared database state and test execution order.
- External network responses and unstable fixtures.

**Hard to reproduce:**

```java
boolean isExpired(Instant expiry) {
    return Instant.now().isAfter(expiry);
}
```

**Controlled time:**

```java
class ExpirationPolicy {
    private final Clock clock;

    ExpirationPolicy(Clock clock) {
        this.clock = clock;
    }

    boolean isExpired(Instant expiry) {
        return Instant.now(clock).isAfter(expiry);
    }
}

@Test
void expiryIsDeterministic() {
    Clock fixed = Clock.fixed(
            Instant.parse("2026-01-01T12:00:00Z"), ZoneOffset.UTC);
    ExpirationPolicy policy = new ExpirationPolicy(fixed);
    assertTrue(policy.isExpired(Instant.parse("2026-01-01T11:59:59Z")));
}
```

**Review concern:** Avoid arbitrary sleeps in asynchronous tests; use bounded waits and observable completion conditions. Some concurrency tests require repeated or specialized stress testing beyond ordinary unit tests.

## 3. Test quality versus coverage

Coverage helps identify unexecuted code, but does not prove that assertions are correct or business rules are complete.

Evaluate:

1. **Requirements coverage:** Are critical business rules and negative cases represented?
2. **Assertion strength:** Would the test fail if the behavior changed incorrectly?
3. **Boundary coverage:** Are limits, null/empty inputs, invalid transitions, and failure modes considered?
4. **Mutation sensitivity:** Would deliberate behavioral mutations be detected? Mutation testing can provide supporting evidence.
5. **Test reliability:** Are failures reproducible and attributable to meaningful causes?
6. **Feedback speed:** Can engineers run the relevant tests promptly?
7. **Independence:** Can tests run without hidden order dependencies?

### Example: A test that passes but proves little

```java
@Test
void createsOrder() {
    Order result = service.create(request);
    assertNotNull(result);
}
```

A stronger test also verifies independently specified values, state changes, emitted events, and forbidden side effects as relevant to the requirement.

**Important:** A 100% coverage report with weak assertions can be less valuable than targeted tests that expose critical defects.

## 4. Suggested test strategy by risk

| Test layer | Main purpose | Typical examples |
| --- | --- | --- |
| Unit | Verify local rules quickly | Calculations, eligibility, state transitions |
| Component | Verify a service boundary with controlled dependencies | Request validation, service orchestration |
| Integration | Verify real technology interactions | Database transactions, queue consumers |
| Contract | Verify compatibility across independently deployed parties | REST API and event schema contracts |
| End-to-end | Verify selected business journeys | Submit order through confirmation |
| Nonfunctional | Verify specific quality risks | Load, resilience, security scenarios |

Choose the mix based on risk, cost, and architecture. Do not require every business rule to be retested exhaustively at every layer.

## 5. Review checklist

### Design for testing
- [ ] Is the code easy to test without starting the entire system?
- [ ] Can dependencies be replaced with mocks, fakes, or controlled test instances when appropriate?
- [ ] Are time, randomness, and external side effects controllable?
- [ ] Are responsibilities and boundaries explicit?
- [ ] Can failures and outputs be observed through stable interfaces?

### Meaningful verification
- [ ] Are tests derived from requirements and business rules?
- [ ] Do assertions check the actual outcome rather than implementation details?
- [ ] Does coverage exist for critical paths, boundaries, and failure cases?
- [ ] Are negative and authorization-related cases included where relevant?
- [ ] Do integration tests verify real persistence and external interaction risks?
- [ ] Are API/event compatibility expectations verified?

### Reliability and operation
- [ ] Can tests run repeatedly with consistent results?
- [ ] Are fixtures isolated and cleaned up?
- [ ] Are flaky tests investigated rather than ignored?
- [ ] Are CI test failures actionable and visible?
- [ ] Are untested risks documented with owners and planned mitigation?

## 6. Rubric (1–5)

| Score | Assessment | Evidence-oriented interpretation |
| --- | --- | --- |
| **1** | **Untestable** | Critical behavior cannot be verified reliably; tightly bound side effects or absent seams prevent useful tests. |
| **2** | **Difficult to test** | Tests require fragile setup, uncontrolled dependencies, or manual effort; important scenarios are unverified. |
| **3** | **Basic testing possible** | Core behavior can be tested, but critical-path depth, integration confidence, or determinism has gaps. |
| **4** | **Well-tested** | Meaningful automated unit/integration/contract checks cover important risks, with reliable execution and clear evidence. |
| **5** | **Highly testable design** | Architecture makes behavior controllable and observable; risk-based tests are strong, repeatable, maintainable, and continuously improved. |

### Scoring guidance

- Score both **design testability** and **verification evidence**; distinguish “easy to test” from “actually tested.”
- Document which tests ran, their environment, and unresolved gaps.
- High coverage alone cannot justify a 4 or 5.
- If production-critical scenarios are unverified, do not award a high score solely because unit tests pass.
- Mark the score **provisional** if requirements, environment, or test results are unavailable.
- Critical failures in Functionality, Security, or Reliability should remain visible in their own dimensions, even if Testability scores well.

## 7. Governing Factor I: Quality Economics

> **Question:** What does confidence in verification cost, and what rework or operational risk might it reduce?

Testing requires upfront design, tooling, execution time, and maintenance. Insufficient or fragile tests can increase debugging, regressions, and incident costs. Overly redundant tests can also slow delivery.

### Suggested measurements

| Metric | What to measure |
| --- | --- |
| Test development hours | Effort to write and review tests |
| CI execution cost and duration | Compute cost and feedback delay |
| Flaky-test rate | Unreliable failures relative to test runs, using a consistent definition |
| Escaped defects | Defects first detected after release |
| Regression rework hours | Effort correcting behavior broken by changes |
| Mean defect diagnosis effort | Time spent reproducing and locating failures |
| Critical-path verification | Evidence that identified business risks are tested |
| Test maintenance hours | Effort updating brittle or obsolete tests |
| PRFS-MTOD adoption overhead | Additional review, training, and governance effort |

### Hypothetical comparison, not measured results

- **Project A:** Tests only common success paths. A duplicate-order regression escapes to production and requires incident response.
- **Project B:** Tests independently specified duplicate-submission behavior and database consistency. The same regression is caught before release.
- Record the actual cost of tests, review, execution, diagnosis, remediation, and incidents before claiming net savings.

**Suggested cost model:**

`Test-related lifecycle cost = Test creation + Test maintenance + Test execution + Defect diagnosis + Regression rework + Non-overlapping incident costs`

Avoid counting the same labor twice. Compare similar projects and periods, accounting for complexity and team differences. PRFS-MTOD's hypothesis of lower lifecycle cost remains to be validated with empirical data.

**Economic principle:** Invest testing effort where the expected consequence of incorrect behavior and the likelihood of change justify it; avoid equating more tests with more value.

## 8. Governing Factor II: Continuous Quality Learning

> **Question:** What did missed defects, flaky tests, and production behavior teach us about how to verify the next implementation?

### Closed-loop learning process

1. Capture the escaped defect, unreliable test, or costly verification gap.
2. Trace the root cause to requirements, architecture, test design, implementation, environment, or AI prompt.
3. Add a regression test with an independently established expected result.
4. Fix the implementation and confirm the new test detects the original defect.
5. Update versioned requirements, design guidance, developer specifications, AI prompts, and review criteria.
6. Monitor recurrence, verification time, and downstream maintenance effort.

### Example: Duplicate order submission

**Observation:** Repeated submissions create duplicate orders, although existing happy-path tests pass.

**Learning questions:**
- Was duplicate-submission behavior specified?
- Was idempotency designed and tested at the right boundary?
- Did tests cover concurrent or repeated requests and persistence effects?
- Were test doubles hiding database constraints or transaction behavior?

**Suggested updates:**
- Define the expected duplicate-request contract with product stakeholders.
- Add unit tests for decision logic and integration tests for the actual persistence boundary.
- Include repeated and concurrent requests where the architecture requires them.
- Revise AI prompts and code-review checklists to require explicit idempotency acceptance criteria.
- Link the regression tests and revised specifications to the incident record.

**Principle:** The outcome is not just a new test. It is better requirements and design inputs that prevent the same verification blind spot.

## 9. Testability of AI-generated code

AI assistants can generate tests that compile and pass while asserting the same incorrect assumption as the implementation.

### Before code generation

Supply:
- Business acceptance criteria and independently defined expected outcomes.
- Critical scenarios, edge cases, failure modes, and negative cases.
- Integration boundaries and contract expectations.
- Approved test frameworks and environment constraints.
- Expectations for deterministic tests and controlled dependencies.

### During review

Ask:
- Does the test actually detect a plausible incorrect implementation?
- Are expected values derived independently from the generated algorithm?
- Did the assistant mock away the behavior it was supposed to verify?
- Are database/API/event contracts tested at suitable boundaries?
- Are generated tests runnable and deterministic?
- Is there evidence they ran, rather than a claim from the assistant?

### Copy-ready PRFS-MTOD review prompt

> Review this implementation using PRFS-MTOD Testability (T). Determine whether important business behavior can be verified confidently. Evaluate unit testing, integration testing, contract testing, dependency isolation, and deterministic behavior. Identify critical paths, boundary cases, failure scenarios, and missing negative tests. Distinguish test design from actual test execution. Examine assertion quality and whether expected results are independent of the implementation. For each finding, provide code/test evidence, risk, a specific improvement, and a suggested verification scenario. Assign a provisional 1–5 score with rationale. Include Quality Economics measures (test effort, feedback cost, regressions, escaped defects) and Continuous Quality Learning updates to requirements, architecture, AI prompts, and regression suites. Do not claim tests ran unless execution evidence is available.

## 10. Review record template

| Field | Record |
| --- | --- |
| Change / PR | Identifier and revision |
| Critical business scenarios | Requirement IDs and expected outcomes |
| Test layers | Unit, integration, contract, end-to-end as applicable |
| Dependency controls | Mocks, fakes, test environments, real integrations |
| Determinism risks | Time, concurrency, randomness, shared state |
| Evidence | Test commands/results, assertions, CI run, coverage context |
| Gaps | Missing cases, severity, mitigation owner |
| Testability score | 1–5, provisional/final, rationale |
| Quality Economics | Test creation/maintenance/CI cost, rework and escaped defects |
| Continuous Quality Learning | Incident links, updated specs/prompts/tests, versions |
| Decision | Accept, improve tests, or block release based on risk |

## 11. References

- [PRFS-MTOD README: Testability (T)](https://github.com/rajsandilya/PRFS-MTOD/blob/main/README.md#testability-t)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)

*This document expands the PRFS-MTOD Testability dimension. Java examples are illustrative and may require project-specific classes, dependencies, and configuration.*
