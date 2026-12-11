# PRFS-MTOD: AI-Assisted Software Engineering Framework

## Overview

PRFS-MTOD is a practical framework for guiding and reviewing AI-generated software solutions.

The framework can be applied at two distinct stages:

1. **Before Code Generation**
   - Influence AI-generated architecture and implementation decisions.
   - Improve quality before code is produced.

2. **After Code Generation**
   - Review generated code systematically.
   - Identify gaps and improvement opportunities.

This approach transforms an AI coding assistant from a simple code generator into an AI Architect, Reviewer, and Quality Engineer.

---

# Framework Dimensions

## F - Functionality

Evaluate whether the solution fulfills business requirements.

### Checklist

- Does the solution satisfy all requirements?
- Are edge cases handled?
- Are business rules correctly implemented?
- Is the output accurate?
- Are failure scenarios addressed?

---

## P - Performance

Evaluate efficiency and scalability.

### Checklist

- Time complexity
- Memory usage
- Database performance
- Network efficiency
- Concurrency considerations
- Scalability requirements

### Questions

- Can this support large datasets?
- Are unnecessary computations present?
- Are there potential bottlenecks?

---

## R - Reliability

Evaluate fault tolerance and resiliency.

### Checklist

- Exception handling
- Retry mechanisms
- Null safety
- Resource cleanup
- Resilience patterns
- Graceful degradation

### Questions

- What happens when dependencies fail?
- Does the system recover correctly?

---

## S - Security

Evaluate security posture and compliance.

### Checklist

- Input validation
- Authentication
- Authorization
- Data protection
- Secret management
- OWASP compliance

### Questions

- Are injection attacks possible?
- Are secrets securely handled?
- Is least-privilege respected?

---

## M - Maintainability

Evaluate long-term sustainability.

### Checklist

- Readability
- SOLID principles
- Separation of concerns
- Reusability
- Naming conventions
- Documentation

### Questions

- Would another engineer understand this quickly?
- Can new features be added easily?

---

## T - Testability

Evaluate ability to verify solution quality.

### Checklist

- Unit test support
- Dependency injection
- Mocking capability
- Integration testing strategy
- Deterministic behavior

### Questions

- Is the code easy to test?
- Can dependencies be mocked?

---

## O - Observability

Evaluate operational visibility.

### Checklist

- Structured logging
- Metrics
- Distributed tracing
- Error reporting
- Health checks

### Questions

- Can production issues be diagnosed quickly?
- Are key business metrics measurable?

---

## D - Deployability

Evaluate release readiness.

### Checklist

- Configuration externalization
- Container readiness
- Cloud readiness
- CI/CD compatibility
- Environment portability

### Questions

- Can this be deployed repeatedly?
- Can configuration vary by environment?

---

# IntelliJ + Junie Workflow

## Step 1: Create PRFS-MTOD.md

Place the file in the project root.

```text
project-root/
│
├── src/
├── pom.xml
├── README.md
└── PRFS-MTOD.md
```

---

## Step 2: Load the Framework

Before generating code, instruct Junie:

```text
Read PRFS-MTOD.md and use it as the governing framework for all code generation.

Before writing code:

1. Analyze requirements.
2. Evaluate architectural tradeoffs.
3. Generate code that satisfies PRFS-MTOD.
4. Identify any dimensions that cannot be fully satisfied.
```

---

## Step 3: Influence Code Before Generation

Most prompts focus only on functionality.

Example:

```text
Create a REST endpoint for customer search.
```

A PRFS-MTOD-driven prompt is significantly stronger.

Example:

```text
Create a Spring Boot REST endpoint for customer search.

Review requirements through PRFS-MTOD before implementation.

Functionality:
- Search by name and email

Performance:
- Support 1 million customers
- Avoid full table scans

Reliability:
- Graceful error handling

Security:
- Input validation
- OWASP compliant

Maintainability:
- Follow SOLID principles

Testability:
- Unit test friendly

Observability:
- Structured logging
- Metrics

Deployability:
- Kubernetes ready

Generate production-ready code.
```

This shifts quality considerations to the design phase rather than the review phase.

---

# PRFS-MTOD Review Agent

After code generation, run a structured review.

Prompt:

```text
Review all generated code using PRFS-MTOD.

For each dimension:

- Score from 1-10
- List findings
- Recommend improvements

Produce findings in table format.
```

Example Output:

| Dimension | Score | Findings |
|------------|--------|----------|
| Functionality | 9 | Meets requirements |
| Performance | 6 | Missing indexing strategy |
| Reliability | 7 | Retry pattern absent |
| Security | 8 | Validation present |
| Maintainability | 9 | Clean structure |
| Testability | 7 | Missing integration tests |
| Observability | 4 | Metrics absent |
| Deployability | 8 | Environment configuration externalized |

---

# Iterative AI Development Process

Use PRFS-MTOD in multiple passes.

## Pass 1

Generate code.

```text
Implement the requested feature.
```

## Pass 2

Review generated code.

```text
Review implementation using PRFS-MTOD.
```

## Pass 3

Remediate findings.

```text
Address all PRFS-MTOD findings and regenerate affected code.
```

## Pass 4

Final audit.

```text
Perform final PRFS-MTOD assessment.
```

This creates a continuous AI-driven quality loop.

---

# Specialized Review Modes

## Architecture Review

```text
Review architecture using PRFS-MTOD.
Focus on design risks and tradeoffs.
```

---

## Pull Request Review

```text
Review changed files using PRFS-MTOD.
Focus only on modified code.
```

---

## Security Deep Dive

```text
Apply PRFS-MTOD with emphasis on Security and Reliability.

Identify:

- Security vulnerabilities
- Authentication issues
- Authorization gaps
- Secret handling problems
- Data exposure risks
```

---

## Performance Deep Dive

```text
Apply PRFS-MTOD with emphasis on Performance.

Identify:

- N+1 queries
- O(n²) algorithms
- Memory inefficiencies
- Thread contention
- Resource bottlenecks
```

---

## Cloud Readiness Review

```text
Apply PRFS-MTOD with emphasis on Deployability and Observability.

Evaluate:

- Kubernetes readiness
- Configuration management
- Logging strategy
- Monitoring strategy
- Operational readiness
```

---

# Architect Mode Prompt

The following prompt can be reused for every feature request.

```text
Act as a Principal Software Architect.

Use PRFS-MTOD as the governing framework.

Before generating any code:

1. Analyze requirements.
2. Identify architectural risks.
3. Evaluate implementation tradeoffs.
4. Produce a PRFS-MTOD assessment.
5. Generate implementation.
6. Self-review implementation against PRFS-MTOD.
7. Improve identified weaknesses.
8. Present final code.

Prefer production-grade enterprise solutions over prototype solutions.
```

---

# Recommended Daily Workflow

For each feature:

1. Open PRFS-MTOD.md
2. Request feature implementation
3. Require PRFS-MTOD evaluation before coding
4. Generate code
5. Run PRFS-MTOD review
6. Address findings
7. Perform final audit
8. Commit reviewed code

This process improves consistency, reduces defects, and encourages architectural thinking while leveraging AI-assisted development.

---

# Author

**Raj Sandilya**

Creator of the PRFS-MTOD framework for AI-assisted software engineering, code generation governance, and systematic quality reviews.
