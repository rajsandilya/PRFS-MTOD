# Maintainability (M) | PRFS-MTOD

> **Key question:** Can another engineer understand this six months later?

Maintainability evaluates how safely, confidently, and economically an engineer can understand, diagnose, modify, and extend software without unintentionally changing its behavior.

**Principle:** Maintainability is not about maximizing abstraction or minimizing lines of code. It is about making intent clear and future changes predictable.

---
![Functionality](./images/Maintainability-dim.png)
---

## 1. Context before review

Before judging a design, understand:

- The business rules and likely future changes.
- The size and lifecycle of the application: prototype, service, library, or long-lived enterprise system.
- The team's language/framework conventions and expected skill level.
- External interfaces, deployment constraints, and backward-compatibility requirements.
- Ownership, documentation, test coverage, and known technical debt.

A short-lived script may need fewer abstractions than a long-lived order-processing service. Judge complexity against actual change needs, not personal style preferences.

## 2. Inspect areas and Java examples

The following examples are illustrative. They intentionally omit surrounding infrastructure so each maintainability concern is easy to see.

### 2.1 Readability

**Review question:** Can a reader understand intent without mentally decoding the implementation?

**Harder to read:**

```java
if (o.getTotal() > 100 && o.getStatus() == 1 && !o.isBlocked()) {
    apply(o);
}
```

**Clearer intent:**

```java
if (isEligibleForDiscount(order)) {
    applyDiscount(order);
}

private boolean isEligibleForDiscount(Order order) {
    return order.total().compareTo(DISCOUNT_THRESHOLD) > 0
            && order.status() == OrderStatus.APPROVED
            && !order.isBlocked();
}
```

**Inspect:** Clear control flow, meaningful domain terms, manageable methods, explicit edge cases, comments explaining *why* rather than narrating *what*.

**Trade-off:** A helper method is useful when it names a real business concept; extracting every one-line expression can make navigation worse.

### 2.2 Naming consistency

**Review question:** Do names consistently communicate the same domain concepts?

**Inconsistent:**

```java
Customer cust = repository.getClient(id);
boolean valid = check(cust);
```

**Consistent:**

```java
Customer customer = customerRepository.findById(customerId);
boolean eligible = eligibilityPolicy.isEligible(customer);
```

**Inspect:** Vocabulary across API, service, persistence, tests, and documentation; consistent method verbs; absence of misleading abbreviations.

**Trade-off:** Do not rename stable public interfaces casually; weigh migration and compatibility costs.

### 2.3 SOLID principles

SOLID is a design aid, not a requirement to introduce five layers for every feature.

- **Single Responsibility:** A component has a coherent reason to change.
- **Open/Closed:** New behavior can be added without repeatedly editing fragile branching logic when variation is expected.
- **Liskov Substitution:** Implementations honor the contracts clients rely on.
- **Interface Segregation:** Clients depend only on operations they need.
- **Dependency Inversion:** Business logic depends on appropriate abstractions rather than incidental infrastructure details.

**Tightly bound to infrastructure:**

```java
class OrderService {
    private final JdbcOrderRepository repository = new JdbcOrderRepository();

    void place(Order order) {
        repository.save(order);
    }
}
```

**Dependency supplied externally:**

```java
interface OrderRepository {
    void save(Order order);
}

class OrderService {
    private final OrderRepository repository;

    OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    void place(Order order) {
        repository.save(order);
    }
}
```

**Benefit:** The service can be tested with a controlled repository implementation and can evolve independently of a specific persistence technology.

**Trade-off:** Interfaces are most useful at meaningful boundaries or where variation/testing warrants them. Avoid speculative interfaces without a clear purpose.

### 2.4 Separation of concerns

**Review question:** Are business rules, transport handling, persistence, and infrastructure concerns placed at appropriate boundaries?

**Mixed responsibilities:**

```java
@PostMapping("/orders")
public ResponseEntity<?> create(@RequestBody OrderRequest request) {
    if (request.quantity() <= 0) return ResponseEntity.badRequest().build();
    jdbcTemplate.update("INSERT INTO orders ...", /* values */);
    emailClient.sendConfirmation(request.customerId());
    return ResponseEntity.ok().build();
}
```

**Clearer responsibility boundaries (conceptual):**

```java
@RestController
class OrderController {
    private final OrderApplicationService orders;

    OrderController(OrderApplicationService orders) {
        this.orders = orders;
    }

    @PostMapping("/orders")
    ResponseEntity<OrderReceipt> create(@Valid @RequestBody OrderRequest request) {
        return ResponseEntity.ok(orders.placeOrder(request));
    }
}

class OrderApplicationService {
    private final OrderRepository repository;
    private final OrderPolicy policy;

    OrderReceipt placeOrder(OrderRequest request) {
        policy.validate(request);
        return repository.create(request);
    }
}
```

*Illustrative sketch: constructors for some dependencies and production concerns such as transaction handling, notification delivery, and error mapping are omitted.*

**Inspect:** Controllers handle transport; domain components express rules; persistence adapters handle storage; infrastructure integration is explicit.

**Trade-off:** Splitting a simple feature into many nearly empty layers can reduce maintainability.

### 2.5 Duplication

**Review question:** Is the same business knowledge encoded in multiple places?

**Duplicated policy:**

```java
// Checkout flow
if (customer.isActive() && total.compareTo(MINIMUM) >= 0) { ... }

// Renewal flow
if (customer.isActive() && total.compareTo(MINIMUM) >= 0) { ... }
```

**Centralized policy:**

```java
class PurchaseEligibilityPolicy {
    boolean canPurchase(Customer customer, BigDecimal total) {
        return customer.isActive() && total.compareTo(MINIMUM) >= 0;
    }
}
```

**Inspect:** Repeated business rules, repeated error mapping, duplicated constants, copy-pasted workflows, and inconsistent fixes.

**Trade-off:** Similar-looking code is not necessarily the same responsibility. Prefer some duplication over a shared abstraction that wrongly couples independent business rules.

### 2.6 Coupling

**Review question:** Does changing one component force unrelated components to change?

**Tight coupling:**

```java
class OrderService {
    private final SmtpEmailClient smtp;

    void confirm(Order order) {
        smtp.send(order.customerEmail(), "Confirmed");
    }
}
```

**Boundary-based coupling:**

```java
interface OrderNotifier {
    void orderConfirmed(Order order);
}

class OrderService {
    private final OrderNotifier notifier;

    OrderService(OrderNotifier notifier) {
        this.notifier = notifier;
    }

    void confirm(Order order) {
        notifier.orderConfirmed(order);
    }
}
```

**Inspect:** Cyclic dependencies, broad shared data models, reliance on concrete infrastructure, cross-module change frequency, hidden global state.

**Trade-off:** Some coupling is necessary. Reduce *unnecessary* coupling at meaningful change boundaries.

### 2.7 Cohesion

**Review question:** Does each component have a focused, understandable purpose?

**Low cohesion:**

```java
class UtilityManager {
    void calculateTax() { ... }
    void sendEmail() { ... }
    void parseCsv() { ... }
    void expireSessions() { ... }
}
```

**Higher cohesion:**

```java
class TaxCalculator { /* tax calculation */ }
class NotificationService { /* notifications */ }
class CsvImporter { /* CSV parsing */ }
class SessionExpirationService { /* session lifecycle */ }
```

**Inspect:** Class responsibilities, unrelated method groups, frequent reasons to change, vague “Manager/Helper/Utils” buckets.

**Trade-off:** Cohesion is about responsibilities, not a rule that every class must have only one method.

## 3. Additional maintainability signals

- **Change safety:** Are automated tests and stable contracts available for refactoring? (Also assessed under Testability.)
- **Documentation:** Are architectural decisions and non-obvious business constraints recorded?
- **Dependency health:** Are dependencies supported, necessary, and reasonably upgradeable?
- **Error clarity:** Are failures understandable to maintainers without hiding root causes?
- **Module boundaries:** Can changes remain localized?
- **Operational ownership:** Can the team diagnose and support the code? (Also assessed under Observability.)

Avoid double-scoring the same defect across dimensions without explaining its distinct impacts.

## 4. Maintainability review checklist

- [ ] Can another engineer explain the business intent and control flow?
- [ ] Are names consistent with the domain vocabulary?
- [ ] Are methods and classes focused on coherent responsibilities?
- [ ] Are SOLID principles applied where they reduce real change risk?
- [ ] Are business rules separated from transport and infrastructure code?
- [ ] Is duplicated business knowledge centralized appropriately?
- [ ] Are dependencies explicit and unnecessary coupling minimized?
- [ ] Do modules exhibit high cohesion and clear ownership?
- [ ] Are abstractions justified by actual variation or complexity?
- [ ] Are contracts, edge cases, and architectural decisions documented?
- [ ] Can changes be tested without elaborate setup or fragile mocks?
- [ ] Are backward compatibility and migration implications understood?
- [ ] Are important trade-offs and technical debt recorded with owners?

## 5. Rubric (1–5)

| Score | Assessment | Evidence-oriented interpretation |
| --- | --- | --- |
| **1** | **Difficult to maintain** | Intent is obscure, responsibilities tangled, and routine changes are highly risky. |
| **2** | **Technical debt concerns** | Significant duplication, coupling, inconsistent conventions, or difficult change paths. |
| **3** | **Understandable** | Core behavior is understandable, but localized design or documentation gaps remain. |
| **4** | **Well-structured** | Clear boundaries, consistent naming, focused responsibilities, and generally safe modification paths. |
| **5** | **Highly maintainable** | Domain intent is explicit, change impact is localized, abstractions are justified, and future extension is well supported by evidence. |

### Scoring notes

1. Explain the rating using specific code locations and change scenarios.
2. Evaluate the likely maintenance burden rather than counting classes or interfaces.
3. A high score requires evidence of understandable behavior and safe evolution, not simply adherence to style rules.
4. If architecture or business context is missing, mark the score provisional.
5. Do not assume code is maintainable merely because an AI assistant generated it or static analysis reports no warnings.

## 6. Governing Factor I: Quality Economics

> **Question:** What does maintainability cost today, and what effort could it save over the software lifecycle?

Maintainability creates trade-offs: better names, tests, boundaries, and documentation can require more upfront effort, while overengineering can create ongoing cost of its own.

### Suggested measurements

| Measure | Meaning |
| --- | --- |
| Initial implementation and review hours | Upfront engineering effort, including PRFS-MTOD overhead |
| Change lead time | Time from approved change to delivery |
| Change surface area | Number of components affected by a representative change |
| Rework hours | Effort correcting prior implementation decisions |
| Defect and regression effort | Time spent diagnosing and fixing change-related defects |
| Onboarding time | Time for a new engineer to complete a representative task |
| Dependency upgrade effort | Work required to keep libraries/frameworks current |
| Maintenance support hours | Ongoing diagnosis, fixes, and technical debt reduction |

**Illustrative comparison, not measured results:**

- Project A adds a new discount rule by editing multiple controllers and services because rules are duplicated.
- Project B changes one policy component and its tests because the business rule has a clear home.
- Measure actual hours, regressions, review overhead, and future change effort before concluding which approach is more economical.

**Basic accounting:**

`Maintenance labor cost = Maintenance engineering hours × Loaded hourly engineering cost`

`Lifecycle cost = Initial development + Maintenance + Enhancements + Incident costs + Framework adoption overhead`

Use non-overlapping cost categories. For a fair comparison, match project complexity, team capability, feature scope, and observation period. PRFS-MTOD's cost-saving hypothesis requires validation with actual project data; it is not an established outcome.

### Economic decision rule

Prefer the **simplest design that supports known requirements and credible future change scenarios**. Do not spend heavily on speculative extensibility without a business rationale.

## 7. Governing Factor II: Continuous Quality Learning

> **Question:** What did a difficult change or maintenance incident teach us, and how do we improve future development inputs?

### Closed-loop workflow

1. Record the difficult change, regression, excessive review time, or recurring refactor.
2. Identify its cause: unclear requirement, weak architecture boundary, naming inconsistency, duplication, missing test, or inappropriate abstraction.
3. Improve the affected implementation and verify behavior remains correct.
4. Update versioned requirements, design guidance, developer specifications, AI prompts, and review criteria.
5. Add regression tests or change-scenario examples where appropriate.
6. Track whether similar maintenance issues recur and whether change effort improves.

### Example: Duplicated discount rules

**Observation:** A discount-policy change requires edits in three services and produces inconsistent results.

**Correction:** Consolidate the genuinely shared rule in a named policy component and test all consuming workflows.

**Learning update:** Add to the development specification: *“Identify the authoritative owner of each shared business rule. Avoid duplicating policy decisions across controllers and services. Preserve intentional differences between distinct business policies.”*

**Validation:** In a later change, measure affected components, rework hours, and regression findings.

The goal is not merely to fix the current code. It is to improve the instructions and architectural decisions that shape future code.

## 8. Applying Maintainability to AI-generated code

### Before generation

Provide the assistant with:

- Business vocabulary and functional requirements.
- Existing module boundaries and coding conventions.
- Known change scenarios and extension points.
- Approved dependencies and architectural constraints.
- Expectations for naming, documentation, tests, and compatibility.

### After generation

- Check for invented abstractions, needless layers, duplicated policies, and hidden coupling.
- Confirm the generated code follows the repository's conventions rather than imposing an unrelated architecture.
- Walk through a realistic change request: how many components must change, and why?
- Validate behavior and tests independently; readability is not proof of correctness.

### Copy-ready review prompt

> Review this code using PRFS-MTOD Maintainability (M). Ask whether another engineer can understand and safely extend it six months later. Evaluate readability, naming consistency, SOLID principles, separation of concerns, duplication, coupling, and cohesion. Consider the application's business context, current architecture, team conventions, and realistic future changes. For each finding, cite the relevant code, explain the maintenance risk, propose the smallest justified improvement, and note trade-offs. Provide a 1–5 score using the PRFS-MTOD rubric and state missing evidence. Also suggest measurable Quality Economics indicators and updates to requirements, design guidance, AI prompts, or tests for Continuous Quality Learning. Do not invent repository details or claim tests were run without evidence.

## 9. Review record template

| Field | Record |
| --- | --- |
| Change / PR | Identifier and revision |
| Business context | Feature, rules, likely changes |
| Components reviewed | Modules, classes, interfaces |
| Findings | Location, issue, impact, suggested change |
| Design trade-offs | Simplicity versus extensibility, migration cost |
| Evidence | Tests, change scenarios, review observations |
| Maintainability score | 1–5, provisional/final, rationale |
| Quality Economics | Review effort, change effort, rework, support cost |
| Continuous Quality Learning | Updated specification/prompt/test and version |
| Decision | Accept, refactor, or track debt with owner |

## 10. References

- [PRFS-MTOD Claude review guidance: Maintainability](https://github.com/rajsandilya/PRFS-MTOD/blob/main/claude/PRFS-MTOD.md#maintainability-review)
- [PRFS-MTOD Governing Factors](https://github.com/rajsandilya/PRFS-MTOD/blob/main/docs/Governing-Factors.md)

*This document expands the PRFS-MTOD Maintainability dimension with proposed review guidance and illustrative Java examples. The examples are not complete production implementations.*
